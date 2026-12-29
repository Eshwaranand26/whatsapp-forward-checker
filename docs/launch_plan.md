# Launch plan

Goal for January 2027: 100 people checking at least one forward in a single week, 0 wrong-source answers, and an honest answer to "do people come back?"

Budget: ₹0. Every channel below is free, and they're all places where I'm a real member, not cold spam.

## Before launch (by 3 Jan)

- [x] Re-run the 30-forward test with the new backup models. Launch only if wrong-source answers = 0 (28 Dec: 28 / 30, 0 wrong-source)
- [ ] Deploy on Streamlit Community Cloud, check it on my phone and on a slow connection (29 Dec: live at forward-checker.streamlit.app and checked on desktop. Phone and slow connection still to check)
- [ ] 8 user interviews (`docs/user_interviews.md`). Change the reply text or layout if 3+ people stumble on the same thing
- [ ] First weekly read of logged answers works (`notebooks/05_usage_numbers.ipynb`)

## Week 1 (4-10 Jan): people who know me

| Channel | Message | Expected |
|---|---|---|
| Family WhatsApp groups (mine and 3-4 friends' families, through them) | Short note + link + one real example from that group | 20-30 visitors |
| IIT Hyderabad batch and hostel groups | "Built this for our family groups, try it on the next fake forward you get" | 30-50 |
| My LinkedIn post | What I built, the 30-forward test, why the AI never decides true/false | 20-40 |

## Week 2-3 (11-24 Jan): people who don't

| Channel | Why it fits | Watch out |
|---|---|---|
| Reddit r/india, r/IndiaSpeaks, r/developersIndia (one post each, following each sub's self-promo rules) | Fake forwards are a regular topic | Read the rules first. One post, answer every comment |
| College groups at 2-3 other colleges (through friends there) | Same user as me | Ask the group admin first |
| Fact-checkers (BOOM, FACTLY, Vishvas News) on X or email | The app sends them traffic; they might share it | One polite note each, no follow-up spam |

## Week 4 (25-31 Jan): read the numbers

- Weekly visitors, answer rate, thumbs-up rate, 7-day return (`docs/metrics_and_tracking.md`)
- Reply-link experiment decision (`docs/experiment_reply_link.md`)
- 5 follow-up interviews with people who used it more than once, and 2-3 who used it once and never came back
- Write `docs/results.md`: what happened, what I'd do next, numbers as they are (including bad ones)

## What would make me stop or change course

- Any wrong-source answer → take the link down from public posts until fixed
- "Busy" on more than 5% of checks → cut the Google fallback for long forwards, or ask Groq / Google about student credits
- Under 20 visitors after week 2 → the problem is distribution, not the product. Go back to interviews and ask where people would expect to find something like this
