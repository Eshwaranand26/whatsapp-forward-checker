# Experiment: app link at the end of the shared reply

Written before launch (28 Dec 2026) so I can't change the rules after seeing the numbers.

## Why

The person who needs the checker most (the one who forwards a lot) is not the one who opens it. They only see the reply someone sends in the group. If the reply ends with a link, some of them, or others in the group, might try it themselves. That's the only growth channel that costs nothing.

But a link can also make the reply look like spam or self-promotion, and then people might stop using the reply at all.

## Setup

- Every new visit is randomly put in one of two groups (50/50), saved as `variant` in the log
- **link**: the Hindi and English replies end with "Check any forward here: <app link>?ref=reply"
- **no_link**: same reply, no link
- The verdict, card and everything else is the same

## Hypothesis

Adding the link brings at least 5 new visits per 100 found answers, without making the answer feel less useful.

## Metrics

| | Metric | How |
|---|---|---|
| Primary | Reply-link visits per 100 found answers (link group) | `visit` with `ref = reply` / `check` with `status = found` and `variant = link` |
| Guardrail | Thumbs-up rate, link vs no_link | `feedback`, by variant |
| Guardrail | 7-day return rate, link vs no_link | by variant |

## Decision rule

- Primary 5 or more, and thumbs-up rate in the link group not more than 10 points lower → **keep the link for everyone**
- Primary below 5 → the link doesn't spread it. Remove it (a cleaner reply is better) and try a different growth idea
- Thumbs-up rate drops more than 10 points → remove the link even if it brings visits

Run until 31 Jan 2027 or 150 found answers in each group, whichever comes first.

## Honest limits

- This is a small test. With ~150 answers per group, only a big difference in thumbs-up rate will show up clearly, so the guardrail result is directional, not proof
- I can't see if the reply was actually sent. If people copy the reply but delete the link, the primary metric will be low for that reason, and I'll only know from interviews
- Visitors are counted by phone + browser, so some people may be in both groups
