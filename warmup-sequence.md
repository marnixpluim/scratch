# The 14-day manufactured warm-up — $0

Goal: look like a human who has been emailing for two weeks. No warm-up tool, no seed network, no vendor.

## The rules that actually move placement

1. **Plain text only.** No HTML, no images, no tracking pixel, no link until day 5.
2. **Open + click tracking OFF** on every domain (Resend per-domain setting).
3. **3 inboxes per domain max.** 1 domain = 1 workspace. Never share.
4. **Rotate 5 message variants.** Never send the same body twice in a row to the same inbox.
5. **Never re-seed the same panel inside 24h.** Our own test: 92.9% to 0% from re-seeding alone.
6. **20–30% reply rate.** Warm-up that nobody answers is just noise.
7. **No links until day 5**, then one plain URL max, no UTM, no redirect.
8. **Kill rule:** bounce >2% or complaint >0.08% -> pause that inbox the same day.

## Daily volume ramp (per inbox)

| Day | Sends/inbox | Domains live | Total/day | What to send |
|---|---|---|---|---|
| 1–2 | 3 | 1 | 9 | 3 variants, plain text, no links |
| 3–4 | 6 | 1 | 18 | 5 variants, replies |
| 5–7 | 10 | 2 | 60 | + 1 plain URL, replies |
| 8–10 | 15 | 2 | 90 | replies, 2 threads |
| 11–13 | 20 | 3 | 180 | replies, occasional question |
| 14 | 25 | 3 | 225 | full ramp |
| 15+ | 30–40 | 3 | 270–360 | live campaign |

## The 5 variants (rotate, never repeat consecutively)

1. "Hi — quick question. Is this still your area?"
2. "Hi — following up on my note. Worth a look?"
3. "Hi — checking in. Nothing needed, just keeping the thread alive."
4. "Hi — one idea for your outbound. 15 minutes?"
5. "Hi — is [company] still handling this in-house?"

## Where the replies come from (free)

- Your own 3 inboxes replying to each other across domains (3 inboxes x 3 domains = 9 real threads).
- Any real prospect who answers — that is the highest-value signal you can get.
- A 15-address seed panel is **not** warm-up; it is measurement. Do not confuse the two.

## Day-15 steady state

- 30–40 cold sends/inbox/day x 3 inboxes x 3 domains = **270–360/day** on Resend alone.
- Overflow to Brevo (300/day) + Mailtrap (150/day) + SMTP2GO (200/day) = **950/day, 17,000/month at $0**.
- Above that: Amazon SES Essentials at $0.16/1,000, no fixed fee.
- Re-seed-test every 7 days. If inbox % drops below 95%, rotate to the next domain in the 42-subdomain pool.
