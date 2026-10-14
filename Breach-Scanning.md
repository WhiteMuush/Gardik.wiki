# Breach Scanning

The scan engine checks every employee email against every configured
breach-intelligence provider, persists matches, and fires notifications. It
lives in `src/lib/scan/`.

## Providers

A provider implements one contract (`src/lib/scan/types.ts`):

```ts
interface BreachProvider {
  id: ApiProvider          // HIBP | HIBP_STEALER | DEHASHED | LEAKCHECK | INTELX | SNUSBASE
  source: BreachSource     // HIBP | MANUAL | DARK_WEB | STEALER_LOG
  defaultRatePerMinute: number // lowest paid plan that grants API access
  lookup(email: string, apiKey: string): Promise<Finding[]>
}
```

A `Finding` is the normalized result shared across providers:

```ts
interface Finding {
  name: string             // breach identifier, used as the Breach unique key
  breachDate: Date         // epoch (1970) when the provider does not expose it
  dataTypes: string[]      // exposed data types, normalized to snake_case
  artifacts?: ArtifactKind[] // stolen artifact kinds (stealer logs); empty for dumps
  machineId?: string       // infected machine id, when the feed exposes it
  malwareFamily?: string   // stealer family (RedLine, Lumma, ...), when known
  capturedAt?: Date        // when the log was captured off the endpoint, when known
}
```

Wired providers are registered in `src/lib/scan/registry.ts`:

| Provider | `ApiProvider` id | Source |
| --- | --- | --- |
| Have I Been Pwned | `HIBP` | `HIBP` |
| HIBP Stealer Logs | `HIBP_STEALER` | stealer log |
| LeakCheck | `LEAKCHECK` | dark web |
| DeHashed | `DEHASHED` | dark web |
| Intelligence X | `INTELX` | dark web |
| Snusbase | `SNUSBASE` | dark web |

> **Adding a source** = implement `BreachProvider`, add it to the `PROVIDERS`
> array in the registry, and add a value to the `ApiProvider` enum. A failed
> HTTP call must throw `errorFromResponse(...)` (`src/lib/scan/errors.ts`) so
> the runner can tell a rate limit from a rejected key.

## Choosing sources

The **Data API** page groups the sources by recommendation level, taken from
each provider's reliability tier:

| Level | Sources | Why |
| --- | --- | --- |
| Recommended | Have I Been Pwned, HIBP Stealer Logs | curated data, rare false positives; stealer logs are the earliest warning |
| Additional | LeakCheck, DeHashed, Snusbase | wider coverage, more noise |
| Free or limited | Intelligence X | free tier of 50 searches per day, noisy results |

The page is a catalog: a summary (connected sources, last scan, sources that
need action), search and filters, and one tile per source with its logo, level,
starting price and health from the last scan. Clicking a tile opens a panel with
what the source brings, its health and the steps to fix it, the key and rate
settings, and its pricing (with the date it was checked and a **See pricing**
link to the provider's live page). Prices change, so always confirm on that
page. The level is advice only: any source can be enabled.

## Rate limits

Each source is paced on its own clock, so a slow plan never slows the others
down. The default comes from the provider's public documentation:

| Provider | Default (requests per minute) | Basis |
| --- | --- | --- |
| Have I Been Pwned | 10 | Core 1 plan |
| HIBP Stealer Logs | 10 | same key family as HIBP |
| LeakCheck | 180 | Pro API, 3 per second |
| DeHashed | 60 | no published limit |
| Intelligence X | 10 | no published per-minute limit |
| Snusbase | 2 | 2,048 searches per 12 hours |

A plan above the entry level allows more. An admin sets the real figure per
key on the **Data API** page ("Set rate"), or goes back to the default ("Use
default"). It is stored in `ApiCredential.rateLimitPerMinute`.

## Stealer-log monitoring

Beyond breach dumps, Gardik queries Have I Been Pwned's stealer-log feed
(`HIBP_STEALER`), which reports the website domains for which an address had
credentials captured by an infostealer. Findings carry an `artifacts` list
(`ArtifactKind`: `PASSWORD`, `COOKIE`, `TOKEN`, `AUTOFILL`) and, when the feed
exposes it, infection metadata (`machineId`, `malwareFamily`, `capturedAt`).

Captured session artifacts (`COOKIE`, `TOKEN`) are the most dangerous: they hand
an attacker a ready-to-replay session that bypasses MFA, which is why they carry
the heaviest weight in [[Risk Scoring]].

## How a scan runs

`runScan(companyId, providers, { onlyIncomplete })` in `src/lib/scan/runner.ts`:

1. Loads all employees for the company with their existing `breachRecords`
   and `scanChecks`.
2. Resolves alert recipients (company admins, only if email is enabled) and
   active webhooks once, up front.
3. For each employee, for each active provider, waits for that provider's
   pace, then calls `lookup()`. With `onlyIncomplete`, pairs already checked
   are skipped.
4. A rate limit (`429`), an outage (`5xx`) or a network error is retried up to
   4 attempts, waiting for `Retry-After` when the source sends it, otherwise
   2, 4 then 8 seconds. A rejected key (`401`/`403`), a requested wait over one
   minute or an exhausted retry budget **blocks the provider for the rest of
   the scan**: the remaining employees are marked failed without calling it.
5. Each finding is persisted: upsert the `Breach`, then either create the
   `BreachRecord` + `Alert` (and send email and webhooks) or, when another
   provider already reported the same breach, corroborate the existing one.
6. Every employee and provider pair ends as a `ScanCheck` row: `CHECKED`, or
   `FAILED` with a reason. **A lookup that did not happen is never reported as
   "no breach".**

Returns `{ scanned, newRecords, newAlerts, failedChecks }`.

## Scan coverage

While a configured provider has employees it failed or never checked, the
**Employees** page and the dashboard show a **Scan incomplete** banner: how many
employees each provider did not check, the last error, and a **Scan unchecked**
button that reruns only those pairs. Each provider line has a **Learn more**
panel: what went wrong, why, and numbered steps to fix it, with links to the
**Data API** page and the provider's account page.

The banner can be closed. It stays hidden while the scan status is the same
(same providers, counts and last error) and comes back on its own when a scan
changes it. The choice is kept per browser.

The employee drawer lists every configured provider with its last check, for
example "Checked on Oct 12, 2026" or "Failed on Oct 12, 2026: API key rejected".

| Reason shown | Meaning |
| --- | --- |
| Rate limited by the source | the plan's quota was hit; raise the rate only if the plan allows it, or wait |
| API key rejected | the key is wrong, revoked or lacks access to that feed |
| Source unavailable (HTTP 5xx) | the provider is down; scan again later |
| Network error | Gardik could not reach the provider |
| Search did not finish in time | Intelligence X did not complete the search |

Active providers are loaded by `loadActiveProviders`, which decrypts each
stored API key server-side and stamps `lastUsedAt`.

## Severity scoring

Severity is derived from exposed data types (`severityFor` in the runner).
The critical set is:

```
password, hashed_password, credit_card, ssn, bank_account
```

HIBP reports plural labels (`Passwords`, `Credit cards`, `Bank account
numbers`, `Social security numbers`), so its provider maps them onto these keys.
Rows stored before that fix are rewritten by the migration
`20261014120000_canonical_hibp_data_classes`, which also raises the alerts the
plural labels had kept too low (never lowers one).

| Critical types in the finding | Severity |
| --- | --- |
| 2 or more | `CRITICAL` |
| exactly 1 | `HIGH` |
| 0 | `MEDIUM` |

## Triggering a scan

`POST /api/employees/scan` (requires `employees:scan`). Send
`{ "onlyIncomplete": true }` to rescan only the pairs not checked yet. The
route enforces three guards:

- **Rate limit:** 5 scans per company per minute, else `429`.
- **No provider configured:** `503` with a prompt to add a key in Data API.
- **Concurrency:** one running scan per company at a time, else `409`.

See [[API Reference]] for the full endpoint list and [[Configuration]] for
where keys come from.
