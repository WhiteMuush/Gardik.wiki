# Notifications

Gardik pushes new breach exposures out through configurable notification
channels. A channel is a `Webhook` row with a `channel` type; delivery logic
lives in `src/lib/webhooks.ts` and the per-channel payload builders in
`src/lib/notify/payloads.ts`.

## In the app

The **Notifications** page has two tabs. **Real-time alerts** lists the
channels with what each one sends ("High and above", "All alerts"...), its
status, and **Test**, **Pause** and **Delete** (with a confirmation); **Add
channel** opens a labelled form. **Scheduled reports** does the same for report
schedules (see [[Reports]]).

## Channels

A single model (`Webhook`) backs every channel. The `channel` field selects how
the encrypted target is interpreted and how the payload is formatted:

| Channel | Target (`encryptedUrl`) | Payload |
| --- | --- | --- |
| `WEBHOOK` | HTTPS endpoint | Generic JSON event |
| `SLACK` | Incoming-webhook URL | Slack message (`text`) |
| `TEAMS` | Incoming-webhook connector URL | Legacy MessageCard with severity color |
| `EMAIL` | Recipient address | Email via the configured mail provider |

The target is encrypted at rest (AES-256-GCM); only `urlHint` (host or address
fragment) is kept readable for display. See [[Security]].

## When notifications fire

During a scan, each new exposure dispatches to every enabled channel whose
`minSeverity` (default `MEDIUM`) is at or below the alert severity. Dispatch is
best-effort: network errors are swallowed so a dead endpoint never aborts a
scan (`dispatchWebhooks` in `src/lib/webhooks.ts`). See [[Breach Scanning]].

The event shape (`WebhookEvent`) carries the severity, employee name, breach
name, and exposed data types. Slack and Teams payloads render a summary line
plus the exposed-data list; Teams additionally themes the card by severity.

Breach names and data types come from external sources, so they are treated as
untrusted: the email escapes them as HTML, and Slack and Teams show them as
inline code with `&`, `<` and `>` escaped, so they never render as a link or a
mention such as `<!channel>`. The generic `WEBHOOK` channel sends the raw values
as JSON; a consumer that renders them must escape them itself.

## Managing channels

| Endpoint | Method | Auth | Description |
| --- | --- | --- | --- |
| `/api/webhooks` | GET | `notifications:read` | List channels |
| `/api/webhooks` | POST | `notifications:manage` | Create a channel |
| `/api/webhooks/[id]` | PATCH/DELETE | `notifications:manage` | Update / delete a channel |
| `/api/webhooks/[id]/test` | POST | `notifications:manage` | Send a test event through the channel |

The test endpoint sends a fixed sample `WebhookEvent` so an operator can confirm
a channel is wired correctly before relying on it. See [[API Reference]].

## Email alerts vs email channel

There are two distinct email paths:

- **Admin alert emails**: sent to company admins on new exposures, gated by
  `RESEND_API_KEY` + `EMAIL_FROM` (see [[Configuration]]).
- **Email notification channel**: an `EMAIL` webhook delivering the same event
  to an arbitrary recipient address, managed alongside the other channels.
