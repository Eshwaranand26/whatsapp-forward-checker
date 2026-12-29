# Metrics and tracking

What I measure, how each number is calculated from the log, and what I'm not tracking on purpose.

## North star

**Weekly forwards that got a source-backed answer.** A check that ends with a published fact-check (FALSE, MISLEADING, TRUE...) and a reply someone could send. "Unverified" doesn't count, and neither does "busy".

Why this one: it only goes up when people use it *and* the checker finds something real. More visitors with only "Unverified" answers wouldn't move it, which is right, because that isn't value for the user.

## Funnel

| Step | Event in the log | Metric |
|---|---|---|
| Visit | `visit` | visitors, sessions |
| Check | `check` | % of sessions with at least one check (activation) |
| Answer | `check` with `status = found` | % of checks that found a fact-check (answer rate) |
| Useful | `feedback` with `useful = 1` | thumbs up / all thumbs |
| Come back | `check` on a later day by the same visitor | 7-day return rate |
| Spread | `visit` with `ref = reply` | reply-link visits per 100 found answers |

## Guardrails

| Guardrail | Limit | Why |
|---|---|---|
| Wrong-source answers (weekly manual read of 50 checks) | 0 | One wrong source shared in a family group does more harm than 100 good ones help |
| "Busy" rate | under 5% of checks | Shows when the free AI limits are too small |
| Median answer time | under 15 s | Older users give up fast |

## What gets logged

One JSON line per event, saved in `logs/` on the server and pushed every 5 minutes to a private Hugging Face dataset (`events/*.jsonl`).

| Field | Example | Notes |
|---|---|---|
| `event` | `visit`, `check`, `feedback`, `writeback` | |
| `time` | `2027-01-04T09:12:03+00:00` | UTC |
| `session` | `a81f03c2d9e1` | one open tab |
| `visitor` | `5c0e9b1a77d2` | hash of IP + browser + a secret salt. The raw IP is never saved. Same phone and browser = same visitor, so a different browser counts as a new visitor (overcounts a little) |
| `variant` | `link` / `no_link` | reply-link A/B group |
| `ref` | `reply` / `direct` | `reply` = came from a link inside a shared reply |
| `forward` | first 500 characters | needed to read answers for the wrong-source check and to see what people check |
| `lang` | `hindi` / `english/hinglish` | |
| `status` | `found` / `unverified` / `busy` | |
| `verdict`, `source`, `similarity` | `FALSE`, `our database`, `0.71` | |
| `seconds` | `6.2` | time to answer |
| `useful` | `1` / `0` | thumbs up / down |

## Not tracked (on purpose)

- Names, phone numbers, logins. There aren't any
- Whether the reply was actually sent in WhatsApp. The app can't see that. Reply-link visits and interviews are the proxy
- Raw IP addresses

## Known gaps

- Visitor = phone + browser, so one person on two devices counts twice
- The 6-hour cache means a second check of the same forward is fast and free, but it still counts as a check (it was a real use)
- Streamlit sessions reset on refresh, so sessions are a bit inflated. I use visitors for anything about people
