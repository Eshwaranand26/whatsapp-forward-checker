# PRD: WhatsApp Bot for the Forward Checker

Eshwar Anand, Nov 2026. Draft, the bot isn't built yet.

## 1. Problem

Fake forwards spread inside WhatsApp family and college groups. The forward checker already finds the published fact-check for a forward (from ~17,000 Indian fact-checks plus Google's live index) and writes a polite reply. It has been used by about 15 family members, students and friends.

But to use it, people have to leave WhatsApp, open the tool, paste the forward, and come back. My guess is that most people won't do this for every forward, especially older family members. If the checker lived inside WhatsApp, checking a forward would be one tap: forward it to the bot.

## 2. Who it's for

| User | What they want |
|---|---|
| The family-group elder who receives and shares a lot of forwards | A quick "is this true?" without learning a new app |
| The student or younger member who wants to correct a forward without starting a fight | A short, polite reply with a source they can paste in the group |

## 3. Goals and how I'll measure them

| Goal | Metric | Target for v1 |
|---|---|---|
| Fast answers | Time from forward to reply | Under 15 seconds |
| Only trustworthy answers | Replies that cite the wrong fact-check | 0 (same as the current tool) |
| Useful answers | Forwards that get a real fact-check (not "Unverified") | Track it, no target yet |
| People come back | Testers who send a 2nd forward within 7 days | 3 of 5 testers |

## 4. Not in v1

- Images, screenshots and voice notes (most fakes are images, so this is the first thing for v2)
- Adding the bot to group chats (1-to-1 chat only)
- The bot deciding true or false by itself. The verdict always comes from a published fact-check, exactly like the current tool

## 5. How it works for the user

1. User saves the bot's number and sends "hi". The bot explains what it does in 3 lines.
2. User forwards a message to the bot.
3. Bot replies with: the rating (FALSE / MISLEADING / TRUE...), who checked it and when, the link, and a ready-to-send reply in Hindi or English (same language as the forward).
4. If nothing matches: "UNVERIFIED: no fact-check has been published yet, so check before sharing."
5. If the message starts with "fresh verify", the bot skips its own database and searches Google's live index.

## 6. Requirements (MoSCoW)

| Priority | Requirement |
|---|---|
| Must | Reply to text forwards in Hindi, English and Hinglish |
| Must | Reuse the current checking logic (database search, same-claim check, Google fallback), so accuracy stays the same |
| Must | Never show a verdict without a fact-check link |
| Should | "fresh verify" command for very new rumours |
| Should | A friendly "busy, try again" message when the AI service hits its limit |
| Could | Log anonymous counts (forwards checked, % unverified) to track the metrics above |
| Won't (v1) | Images, voice notes, group chats |

## 7. What I learned from a first try (Nov 2026)

I built a first version on Twilio's WhatsApp trial. The bot received forwards and found the right fact-check, but no reply reached the user. Twilio's error showed that the trial number only sends pre-approved template messages, not free text, so a fact-check reply can't go out.

Options I compared:

| Option | Free? | Who can use it | Effort |
|---|---|---|---|
| Twilio trial | Yes (98 messages) | Anyone who joins | Low, but can't send free-text replies |
| Meta WhatsApp test number | Yes | Only 5 numbers | Medium |
| Meta WhatsApp with my own number (spare SIM) | Replies to users who message first are free (check Meta's current pricing) | Everyone | Higher (business setup) |

So my plan: test with 5 people on Meta's free test number first. If 3 of 5 come back within a week, move to my own number for everyone.

## 8. Risks

| Risk | What I'll do |
|---|---|
| Wrong fact-check shown | Keep the strict same-claim check; "Unverified" is better than a wrong source |
| AI service limit (1,000 requests a day on the free plan) | Show a "busy" message; enough for a small test |
| Laptop has to stay on while hosting | Fine for a 5-person test; move to a free cloud host before opening to everyone |
| People send images, which v1 can't read | Reply clearly that only text works for now, and count how often it happens to decide on v2 |

## 9. Open questions

- Will older users really forward messages to a bot, or do they need a family member to set it up for them?
- Do people send the suggested reply in their group, or only read the verdict?
