# PRD: Public launch of the Forward Checker (web app)

Eshwar Anand, 28 Dec 2026. Status: building. Launch target: first week of Jan 2027.

## 1. Problem

The checker works, but only on my laptop. Around 15 family members and friends have used it, always through me. That tells me the matching works, but nothing about whether strangers would use it on their own, come back, or actually send the reply in their group.

So the goal of this launch is not "deploy it". It's to find out, with real users, whether a source-backed reply is something people want enough to come back for.

## 2. Who it's for

| User | When they open it | What they need |
|---|---|---|
| Younger family member (student, 18-30) | A forward lands in the family group and looks off | A source and a polite reply they can send without starting a fight |
| The person who forwards a lot (often 45+) | Usually doesn't open it themselves. Sees the reply in the group | A reply that is short, respectful and has a link they can trust |

I'm building for the first one. The second one is reached through the reply, which is why the shared reply matters so much (see the experiment).

## 3. What I want to learn (and the numbers that answer it)

| Question | Metric | Target by 31 Jan 2027 |
|---|---|---|
| Do strangers use it at all? | Weekly visitors who check at least 1 forward | 100 in one week |
| Does it give an answer, not just "Unverified"? | Checks that end with a fact-check | 40% or more (my test set says ~60%, real forwards will be harder) |
| Is the answer useful? | Thumbs up / (thumbs up + thumbs down) | 70% or more |
| Do people come back? | Visitors who check again on a different day within 7 days | 20% |
| Does the reply bring new people? | Visits from a link inside a shared reply, per 100 found answers | 5 or more |
| Is it ever wrong? | Answers that cite the wrong fact-check (I read a sample of 50 every week) | 0 |

Full definitions and how each one is tracked: `docs/metrics_and_tracking.md`.

## 4. Scope

**In (v1, this launch)**
- Public link, works on phone and laptop, Hindi / English / Hinglish text
- Same checking logic as the tested version (database, same-claim check, Google fallback). The verdict never comes from the AI
- "Send on WhatsApp" button: opens WhatsApp with the reply already typed
- Thumbs up / down after every answer
- Anonymous usage log (no login, no names, no phone numbers) so the numbers above can be measured
- Shareable link that opens with a forward already pasted (`?q=...`)

**Out (and why)**
- Images and screenshots. Most fakes are images, I know. But I want to see how many people even try before building it. I count every "can I upload an image" request in interviews and feedback
- WhatsApp bot. The PRD is written (`docs/PRD_whatsapp_bot.md`), but a public WhatsApp number needs Meta business setup, and the free test number allows only 5 people. If the web app gets repeat use, the bot is the next step
- Login or accounts. Adds friction and gives me personal data I don't need

## 5. Constraints

Everything has to be free, because I'm a student and can't pay for hosting. This drove most of the technical decisions (see `docs/decision_log.md`):
- Hosting: Streamlit Community Cloud (free, sleeps after 12 hours without visitors, ~1-2 GB memory)
- AI: Groq's free plan is 100 requests a day per model, so three Groq models take turns (~300 a day), and repeat forwards are answered from a 6-hour cache.
- Usage log: a private Hugging Face dataset (free)

## 6. Requirements (MoSCoW)

| Priority | Requirement |
|---|---|
| Must | Re-run the 30-forward test after the embedding change. Ship only if wrong-source answers stay at 0 |
| Must | "Busy, try again" instead of a wrong answer when every AI model is over its limit |
| Must | Privacy note on the page saying exactly what is saved |
| Should | Answer in under 15 seconds for a forward that is already in the database |
| Should | Reply link A/B test (half of the visitors get the app link at the end of the reply) |
| Could | Weekly usage summary notebook (`notebooks/05_usage_numbers.ipynb`) |
| Won't (v1) | Images, voice notes, WhatsApp bot, accounts |

## 7. Risks

| Risk | What I'll do |
|---|---|
| Free AI limits run out on a busy day | Cache + two backup models. If "busy" shows on more than 5% of checks in a week, I cut the Google fallback for long forwards first |
| A wrong fact-check is shown to a stranger | Keep the strict same-claim check. Read 50 logged answers every week. One wrong source = I stop sharing the link until it's fixed |
| App sleeps and the first visitor waits ~30 seconds | Tell people in the launch message. Not worth fixing for free |
| People paste personal details | Privacy note on the page, only the first 500 characters are saved, the log is private |
| Nobody comes back | That's a real answer too. I'll write it up honestly in `docs/results.md` |

## 8. Open questions

- Do people send the reply, or only read the verdict? I can't see WhatsApp sends, so I'll ask in interviews and use reply-link visits as a rough signal
- Hindi or English reply first? Right now the Hindi tab opens first. I'll look at which tab people use in interviews before testing it
- How many forwards are images? (decides v2)
