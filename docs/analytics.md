# Analytics and error logging

How ActivityWiz records what people do and what breaks. Everything here runs on free tiers.

## Where each kind of data goes

| Data | Store | Why |
|---|---|---|
| Clicks, scrolling, rage clicks, session replays, visitor counts | **Microsoft Clarity** | Records every click with no code per button. We only add a few named events and tags. |
| Product events (generate, copy, share, edit, sign-in, guest trial, errors) | **Workers Analytics Engine**, dataset `activitywiz_events` | Writes are fire-and-forget (no `await`, no D1 load). Free plan: 100,000 writes and 10,000 read queries a day. Data is kept for 3 months. Queried with SQL. |
| Server error details and stack traces | **Workers Logs** (`observability.enabled` in `wrangler.jsonc`, already on) | Every `console.error` is already collected. We add context, and an `error` event so errors can be counted next to everything else. |
| Long-term per-user totals (activities saved per user) | **D1**, the existing `activity` table | Already there. No new table. |

We add **no new D1 table**. Event volume must not count against D1's free row-write quota, and logs must not grow the database we serve pages from.

## Event model

One Analytics Engine data point per event. Columns are positional, so this table is the contract. Queries and the admin page read by these positions.

| Column | Content |
|---|---|
| `index1` | Actor: `u:<userId>`, `g:<guestId>` or `anon`. Also the sampling key. |
| `blob1` | Event name (see the catalog). |
| `blob2` | Actor kind: `user`, `guest`, `anon`. |
| `blob3` | Outcome or variant (e.g. `success`, `refused`, `whatsapp`). |
| `blob4` | Surface: where it happened (`personal`, `draft`, `library`, a route like `/create/activity`). |
| `blob5` | Activity type (`GENERIC_TYPE_LABELS` key) when relevant. |
| `blob6` | Movement when relevant. |
| `blob7` | Place when relevant. |
| `blob8` | Duration option when relevant. |
| `blob9` | Detail: error reason or a truncated error message (max 200 chars), otherwise empty. |
| `double1` | Milliseconds (Gemini call time for `generate`), otherwise 0. |
| `double2` | Count or size (e.g. user's saved activity count after an add), otherwise 0. |

Rules:
- **Never** log activity titles, bodies, subjects, notes, contact messages, emails or names. IDs and fixed option values only. Error messages are truncated, and they must never include user input.
- An unused blob is `""`, and an unused double is `0`. Keep the positions fixed. Never reuse a column for something else, even for a new event.
- Counts are `SUM(_sample_interval)`, not `COUNT()`, because Analytics Engine samples at high volume.

## Event catalog

### Server events (written inside server actions)

| Event | Where | `blob3` outcome | Other fields |
|---|---|---|---|
| `generate` | `generateActivity` in `src/app/create/actions.ts`, once per call, at every return | `success`, `refused`, `busy`, `error`, `schema_mismatch`, `empty`, `rate_limited`, `ip_limited`, `trial_expired`, `list_full`, `invalid` | type, movement, place, duration; `double1` = Gemini ms; `blob9` = Gemini error reason |
| `guest_trial_start` | same, step 5 (first generation of a guest) | `""` | movement |
| `sign_in` | `jwt` callback in `src/lib/auth/config.ts` | `new` or `returning` | `blob4` = `with_guest_id` if an `aw_guest` cookie was present (a guest converting) |
| `draft_claim` | `claimDraft` in `src/app/activity/actions.ts` | `ok`, `full`, `limited`, `invalid` | type; `double2` = saved count |
| `library_copy` | `copyPublicActivity` in `src/app/library/actions.ts` | `ok`, `full`, `limited`, `missing` | `blob4` = public activity ID |
| `activity_delete` | `removeActivity` | `ok` or `not_found` | |
| `contact_send` | `sendContactMessage` | `ok` or `error` | |
| `message_feedback` | `sendMessageFeedback` in `src/lib/message/actions.ts` | `ok` or `error` | `blob4` = message ID |
| `email_error` | `src/lib/email.ts`, next to each existing `console.error` | `no_key`, `network`, `resend_<status>` | |
| `server_error` | `onRequestError` in `src/instrumentation.ts` | route type (`render`, `action`, `route`) | `blob4` = route path pattern; `blob9` = message / digest |

`saveActivity` (autosave) is **not** logged on the server: it fires every 2 seconds while typing. The client logs `edit` instead (below).

### Client events (sent through `/api/event`)

| Event | Where | `blob3` | `blob4` surface |
|---|---|---|---|
| `copy` | `onCopy` in `ActionBar.tsx` | `ok` or `failed` | `personal`, `draft`, `library` |
| `share` | `onShare` in `ActionBar.tsx` | `native`, `cancelled`, `whatsapp` | same |
| `edit` | edit mode in `src/components/EditableActivity/`, **once per edit session**, on leaving edit mode (or page hide) after at least one change | `personal` or `draft` | same |
| `client_error` | `error.tsx`, `global-error.tsx`, `window` `error` and `unhandledrejection` | `boundary`, `global`, `window`, `promise` | `blob4` = pathname; `blob9` = message (+ digest) |

`ActionBar` needs a `surface` prop for this, passed by its three pages (personal activity, draft, library activity).

### Clarity (no code per click)

- Install on every page except `/admin/*`.
- Tags, set once per page load: `role` = `user` / `guest`, `movement` when known.
- Named events mirroring the client events: `clarity("event", "copy")`, `"share"`, `"edit"`, `"generate_success"`, `"generate_fail"`, `"trial_expired"`. Clarity events carry only a name, so details stay in Analytics Engine.
- Do not call `clarity("identify")` with emails. If you want per-user replays later, identify with the opaque user ID only.

## Implementation

### 1. Binding

`wrangler.jsonc`:

```jsonc
"analytics_engine_datasets": [{ "binding": "EVENTS", "dataset": "activitywiz_events" }]
```

Run `npm run cf-typegen` so `CloudflareEnv` gets `EVENTS: AnalyticsEngineDataset`. The dataset is created on the first write. Local dev has no real dataset, so `track` must tolerate the binding being missing or a no-op.

### 2. Server helper: `src/lib/analytics/track.ts`

```ts
import "server-only";

export type EventFields = {
  outcome?: string; surface?: string; type?: string | null; movement?: string | null;
  place?: string | null; duration?: string | null; detail?: string; ms?: number; count?: number;
};

/** Writes one event to Analytics Engine. Never throws and never awaits; analytics must not break a request. */
export function track(event: EventName, actor: Actor, f: EventFields = {}): void {
  try {
    getEnv().EVENTS?.writeDataPoint({
      indexes: [actor.key],
      blobs: [event, actor.kind, f.outcome ?? "", f.surface ?? "", f.type ?? "", f.movement ?? "",
        f.place ?? "", f.duration ?? "", (f.detail ?? "").slice(0, 200)],
      doubles: [f.ms ?? 0, f.count ?? 0],
    });
  } catch (e) {
    console.error("track failed", event, e);
  }
}
```

- `EventName` is a string-literal union of the catalog. A typo becomes a type error.
- `currentActor(): Promise<Actor>` in the same folder uses `getUserId()` (already shared within a request), then `readGuest()`. It **never** calls `ensureGuest()`, because logging must not create cookies.

### 3. `generateActivity` refactor

Wrap the body so every path returns through one place:

```ts
export async function generateActivity(input) {
  const started = { ms: 0 };
  const result = await generate(input, started);   // today's body, renamed; it fills in started.ms around the Gemini call
  track("generate", actor, { outcome: outcomeOf(result), type, movement, place, duration, ms: started.ms, detail });
  return result;
}
```

This needs the actor, the cleaned inputs and the error reason, so `generate` returns those next to the `GenerateResult` (or receives a small context object it fills in). Keep the existing `console.error` lines; Workers Logs keeps the detail.

### 4. New vs returning sign-in

`upsertUserByGoogleSub` also returns `createdAt`. The row is new when `createdAt` equals the timestamp we just inserted. Pass it as `isNew` and track `sign_in` in the `jwt` callback. That callback runs only when `account` is set, so this is once per real sign-in.

### 5. Client endpoint: `src/app/api/event/route.ts`

- `POST`, body ≤ 1 KB JSON: `{ e, outcome, surface, detail }`.
- Accept only the client event names (`copy`, `share`, `edit`, `client_error`) and, per field, only values from a fixed list. `detail` is accepted only for `client_error`, truncated to 200 chars.
- Reject when the `Origin` header isn't `SITE_URL` (or localhost in dev).
- Actor from cookies via `currentActor()`, never from the body.
- No Durable Object rate limit: it would cost a DO request per event. The allowlist plus the daily free cap is the guard. Revisit only if the numbers show abuse.
- Return `204` right away.

Client helper `src/lib/analytics/client.ts`:

```ts
export function trackClient(e: ClientEvent, fields: ClientFields = {}): void {
  try {
    navigator.sendBeacon("/api/event", new Blob([JSON.stringify({ e, ...fields })], { type: "application/json" }));
    window.clarity?.("event", e);
  } catch {}
}
```

`sendBeacon` still delivers when the share flow opens WhatsApp and leaves the page.

### 6. Error capture

- `src/app/error.tsx` (segment boundary) and `src/app/global-error.tsx` (root layout failures). In this Next.js version the props are `{ error, retry }`. Read `node_modules/next/dist/docs/01-app/03-api-reference/03-file-conventions/error.md` before writing them. Both show a Hebrew "something went wrong" screen with a retry button in the app's design, and call `trackClient("client_error", …)` once in an effect.
- `src/instrumentation-client.ts`: `window` listeners for `error` and `unhandledrejection` → `client_error`. Dedupe identical messages within a page load, and send at most 5 per page load.
- `src/instrumentation.ts`: `onRequestError` → `track("server_error", …)`. **Check that OpenNext on Workers calls it** with a deliberate throw in preview. If it doesn't, rely on Workers Logs for server errors and drop this event.

### 7. Clarity

- Project ID as a constant in `src/lib/site.ts`. It's public, which avoids a build-time `NEXT_PUBLIC_` variable in Workers Builds.
- `<Script strategy="afterInteractive">` with the official snippet in `layout.tsx`, skipped on `/admin`.
- A small client component sets `clarity("set", "role", …)` and `movement` from the viewer the layout already has.
- Add `https://www.clarity.ms` and `https://*.clarity.ms` to the CSP if one is added later.

### 8. Admin stats page: `/admin/stats`

- Server-rendered, `requireAdmin()`, linked from `/admin`.
- Reads Analytics Engine through the SQL API: `POST https://api.cloudflare.com/client/v4/accounts/<account_id>/analytics_engine/sql` with a token that has **Account Analytics: Read**. New secret `CF_ANALYTICS_TOKEN` (type **Secret**) and var `CF_ACCOUNT_ID`. Helper `src/lib/analytics/query.ts`.
- A 7 / 30 day switch. Sections:
  1. **Generation:** totals by outcome, success rate, median and p95 Gemini ms, breakdown by type and by movement.
  2. **People:** active users, active guests, new sign-ins, guests who signed in (`sign_in` with `with_guest_id`), guests who hit `trial_expired`.
  3. **Use:** copies, shares (by `blob3`), edits, library copies, deletes.
  4. **Activities per user:** a D1 histogram of saved activities per user (`SELECT user_id, COUNT(*) … GROUP BY user_id`, bucketed 1, 2–5, 6–20, 21+), plus successful generations per actor from Analytics Engine, which includes guests and deleted activities.
  5. **Errors:** counts by event and outcome, top 10 `blob9` messages for `client_error` and `server_error`.
- One query per section, about 6 per page view, far below 10,000 a day.

Example queries:

```sql
-- Generation outcomes, last 7 days
SELECT blob3 AS outcome, SUM(_sample_interval) AS n
FROM activitywiz_events
WHERE blob1 = 'generate' AND timestamp > NOW() - INTERVAL '7' DAY
GROUP BY outcome ORDER BY n DESC

-- Daily active users vs guests
SELECT toStartOfDay(timestamp) AS day, blob2 AS kind, COUNT(DISTINCT index1) AS actors
FROM activitywiz_events
WHERE timestamp > NOW() - INTERVAL '30' DAY AND blob2 != 'anon'
GROUP BY day, kind ORDER BY day

-- Top client errors
SELECT blob9 AS message, SUM(_sample_interval) AS n
FROM activitywiz_events
WHERE blob1 = 'client_error' AND timestamp > NOW() - INTERVAL '7' DAY
GROUP BY message ORDER BY n DESC LIMIT 10
```

Check `COUNT(DISTINCT …)` support against the Analytics Engine SQL reference when you build the page. If it isn't supported, count distinct actors in a subquery grouped by `index1`.

### 9. Privacy

- Update `src/data/terms.ts`: the site uses Microsoft Clarity and anonymous usage statistics (no activity content, no personal details).
- Clarity is set to mask input fields (its default "Balanced" mode). Keep it.
- **Owner decision:** whether to show a consent notice before loading Clarity. Clarity needs explicit consent for visitors from the EEA, UK and Switzerland. Israeli visitors don't need it, but a short notice is cheap.

## Owner setup

1. Create a Clarity project for `activitywiz.porat-roy.workers.dev` (and `activitywiz.com` later) and send the project ID.
2. Create a Cloudflare API token with **Account → Account Analytics → Read** only. Save it as Secret `CF_ANALYTICS_TOKEN` in the Worker and in `.dev.vars`.

## Verification

- `npm run typecheck && npm run build`.
- Local: `track` is a no-op without the binding, and no request fails or slows down.
- In the browser (Playwright, phone width, as a guest and signed in): generate, copy, share (cancel, and the WhatsApp fallback), edit a draft and a saved activity, library copy, delete, and force an error to see the error screen. Each should send one beacon (`/api/event` returns 204) or call `track`.
- After the deploy: run the queries above with the token. Events show up within about a minute. Check that each catalog event appears with the expected columns, and that no row holds activity text.
- Check Clarity's dashboard for sessions, tags and the named events.
