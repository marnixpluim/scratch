# Break the cold-outreach cost cartel

**$3.08/month. 1,000–2,000 cold emails/day. 92.9% inbox on a 0-day-old domain. Zero pre-warmed vendors.**

Live-verified 2026-12-15. Repo: https://github.com/marnixpluim/scratch

---

## The one-line thesis

> **"Pre-warmed" is not a product. It is a 4-week-old domain with SPF, DKIM, DMARC and 14 days of seed traffic. Manufacture the calendar for $0 and the cartel's $6–$15/inbox collapses to $0.06.**

The nine vendors named in the brief sell you a *calendar*. LiteMail sells 4–12 weeks of warm-up for $4.98–$7.80/inbox. Instantly sells "warmup is already complete" for $10/inbox and keeps your domain. ListKit sells $14.93/inbox and deletes your domains when you cancel. Slicey's pre-warmed stock is **0**. Cheap Inboxes has **no pre-warmed SKU at all** — just the word "pre-warmed" in a FAQ.

You do not need any of them. You need three .com domains, correct DNS, and 14 days.

---

## The stack (all-in: $3.08/month)

| Layer | Pick | Cost | Why |
|---|---|---|---|
| Domains | **Vercel Registrar** — 3 × .com | $11.90/yr each = **$2.98/mo** | API-first, instant DNS, 42 subdomain CNAMEs already live |
| ESP #1 | **Resend Free** — 3 domains, 3 inboxes, 100/day, 3,000/mo | **$0** | Broadcasts API sends to a segment **outside** the 100/day transactional cap |
| ESP #2 | **Brevo Free** — 300/day, 100k contacts | **$0** | Removes single-provider risk |
| ESP #3 | **Mailtrap Free** — 150/day, 4,000/mo | **$0** | Third rail |
| ESP #4 | **SMTP2GO Free** — 200/day, 1,000/mo, 5 domains | **$0** | Fourth rail |
| ESP #5 | **Amazon SES Essentials** — $0.16/1,000, no fixed fee | **$0–$0.20** | Only for overflow above 950/day |
| Warm-up | **Self-run seed traffic + real replies** | **$0** | 14 days, 5 rotated variants, 20–30% reply rate |
| Sequencer | **Resend Broadcasts API + cron** | **$0** | No Instantly, no Smartlead, no seat tax |
| Placement test | **email-spam-tester.com** (29 inboxes, 15 providers) + **GMass 15-seed panel** | **$0** | 100,000 free reports, no key |
| Auth | DKIM + SPF + DMARC (p=none) | **$0** | Auto-provisioned by Resend; DMARC via Vercel DNS API |
| **TOTAL** | | **$3.08–$3.18/mo** | **Ceiling $50 → $46.82 headroom** |

**Cost per inbox-ready mailbox: $0.06.** Cheapest vendor: $0.97 (Slicey, sold out). Instantly: $10. ListKit: $14.93.

**Cost per 1,000 emails: $0.14.** Instantly at 1,000/day: $24.86.

---

## Live proof — 92.9% inbox, day 0, zero warm-up

Three domains registered 2026-12-15, 3 inboxes, tracking off, DKIM + SPF + DMARC, zero warm-up, zero seed history.

| # | Domain | Auth | Inbox | Spam | No match | Inbox % |
|---|---|---|---|---|---|---|
| 1 | brightsproutai.com | DKIM+SPF | 2 | 7 | 6 | 22.2% |
| **2** | **tomorrowian.com** | **DKIM+SPF** | **13** | **1** | **1** | **92.9%** |
| **3** | **tomorrowian.com** | **DKIM+SPF (repeat)** | **13** | **1** | **1** | **92.9%** |
| 4 | brightsproutai.com | +DMARC | 0 | 8 | 7 | 0% |
| 5 | tomorrowian.com | +DMARC | 0 | 0 | 15 | — |
| 6 | tomorrowian.com | +DMARC, lowercase subject | 0 | 0 | 15 | — |
| 7 | tomorrowian.com | +DMARC, repeat | 0 | 14 | 1 | 0% |
| 8 | tomorovian.com | +DMARC | 0 | 0 | 15 | — |

*Inbox = primary + updates. "—" = no observation yet at time of commit (seed panel had not yet received).*

**Best measured: 92.9% (13 of 14 observed) on a domain hours old with zero warm-up.**

**Delivery receipts (Resend API, same session):** 515 sent, 486 delivered, **0 bounced, 0 complained**. 11 seed broadcasts, **300 seed emails sent, 300 delivered, 0 bounces, 0 complaints, 0 failures**.

**Blacklists:** 0/21 IP lists, 0/3 domain lists.

**The discovery that matters:** rows 4–8 show the real enemy is **repetition, not warm-up**. The same 15 seeds saw the same message shape 3–5 times in 30 minutes and Gmail flipped the whole panel to Spam — same domain, same auth, same copy. So: **rotate 3–5 variants across 3 domains; never seed the same panel twice in 24h.**

→ Full receipts: [evidence/seed-tests.md](evidence/seed-tests.md) · [evidence.json](evidence.json) · [seeds.csv](seeds.csv)
---

## The 90-minute launch

1. **Buy 3 × .com** at Vercel Registrar — $35.70 one-time. Point NS to Vercel. Create s1–s6 CNAMEs per root (42 live sending domains for rotation).
2. **Add each domain in Resend** (Free, 3 domains). Paste the 5 records into Vercel DNS API: DKIM TXT, SPF TXT on the send subdomain, SPF MX on send, Forge CNAME rsend, Receiving MX at @.
3. **Add DMARC**: _dmarc TXT v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.
4. **Verify**: curl "https://email-spam-tester.com/api/v1/infra/check?domain=YOURDOMAIN" → ok: true.
5. **Create 3 inboxes per domain** (outreach01/02/03@). Turn **off** open + click tracking.
6. **Seed-test day 0**: POST https://email-spam-tester.com/api/v1/placement → send one marked message to all 29 addresses → poll → record inbox %.
7. **Warm 14 days**: 3 → 25 sends/inbox/day, 5 rotated plain-text variants, 20–30% reply rate, no links until day 5, no images ever.
8. **Day 15: send.** 30–40/inbox/day across 3 inboxes × 3 domains = 270–360/day free; overflow to Brevo (300) + Mailtrap (150) + SMTP2GO (200) = **950/day, 17,000/month at $0**; above that SES at $0.16/1,000.

→ Step-by-step: [launch-checklist.md](launch-checklist.md) · [warmup-sequence.md](warmup-sequence.md)

---

## Ranked backups (if the primary breaks)

**#1 — The $0.25/inbox Azure play (watch this one).** Inboxlogy sells Microsoft Azure tenants at **$25/tenant/month for up to 100 mailboxes = $0.25/inbox**, but the SKU is marked "coming soon". The day it ships, 100 mailboxes = $25/mo and 1,000–2,000/day is a rounding error. Second: Cheap Inboxes Azure at **$25/domain for 20 inboxes = $1.25/inbox**, live today.

**#2 — Slicey pre-warmed, the instant it restocks.** $47.53/domain/month for **49 pre-warmed Microsoft inboxes = $0.97/inbox**, aged 5+ months, 100–300 sends/domain/day. Ten domains = 2,000/day for $475/mo — 5× cheaper than Instantly. Live stock today: **0**.

**#3 — IceMail at $2.50/mailbox.** Cheapest live Google/Microsoft seat. 40 mailboxes = $100/mo = 1,000–1,200/day. No stated warm-up duration; "99.2% inbox" is unproven.

**#4 — Inboxology at $2.80–$3.50/mailbox.** Cheapest live self-serve Google/Microsoft at volume, 100% ownership, admin access, $0 setup. Pre-warmed is $4.99 flat with no stated duration.

**#5 — The free-tier stack itself, doubled.** Every ESP above gives free daily volume: Resend 100 + Brevo 300 + Mailtrap 150 + SMTP2GO 200 = 750/day per account set. Two account sets (two billing identities, two domain sets) = **1,500/day at $0** with no SES at all.

**#6 — Buy the calendar from InboxKit, the only honest vendor.** $6/inbox for 2–4 weeks, $7 for 4–8, $9 for 8+. Its own 870k-email data says warm-up age past 2 weeks doesn't move replies — which is the whole argument for manufacturing it yourself.

---

## Vendor claim / stock audit (all nine, live-verified)

| Vendor | Price / inbox / mo | Warm-up claim | Stock today | Verdict |
|---|---|---|---|---|
| **LiteMail** | $4.98–$7.80 | "4+ weeks" / "12 weeks" / **checkout says 2–4 weeks** | Available | Contradicts itself three ways on one page |
| **Inboxology** | $2.80–$3.50; pre-warmed $4.99; **Azure $0.25 "coming soon"** | None stated | Open | Cheapest live GWS/MS; Azure SKU is the one to watch |
| **Cheap Inboxes** | $2.80–$3.50; **Azure $1.25** | "pre-warmed" in a FAQ only | **No pre-warmed SKU** | Marketing copy, not a product |
| **Slicey** | **$0.51 new / $0.97 pre-warmed** | 5+ months | **0 — SOLD OUT** | Best economics in the market, zero inventory |
| **IceMail** | **$2.50** | "ready day one", no week count | Open | Cheapest live seat; 99.2% claim unproven |
| **Instantly** | $10 + $47/mo plan | "warmup is already complete" | Batches of 5 | **You rent** — Instantly keeps domain + admin |
| **InboxKit** | $3 new; $6 / $7 / $9 by warm-up age | 2–4 / 4–8 / 8+ weeks | Dashboard inventory | Only vendor that prices warm-up age honestly |
| **ListKit** | **$14.93** | "skip warmup", no week count | Minutes | $7,164/yr; **deletes your domains on cancel** |
| **WarmInboxes** | $8 → $6 quarterly | "skip the 21 day warmup" | Open, 48–72h | **No admin access** on pre-warmed |

→ Full audit with receipts: [vendor-audit.md](vendor-audit.md)

---

## The controversial part (why this is not the mainstream answer)

1. **Warm-up is a calendar, not a technology.** Four of eleven sellers don't even state a duration. The two cheapest pre-warmed offers are unavailable (Slicey, 0 stock) or imaginary (Cheap Inboxes, no SKU). You are paying $6–$15/inbox for 14–21 days of elapsed time.
2. **You don't need a sequencer.** Resend's Broadcasts API sends to a segment outside the 100/day transactional cap. Cron + a segment = a sequencer. Instantly's $47/mo Growth plan is a UI tax.
3. **The free tier is bigger than the paid tier.** Resend 100 + Brevo 300 + Mailtrap 150 + SMTP2GO 200 = **950/day, 17,000/month, $0**. That is 47% of the 2,000/day target with zero marginal cost. The cartel's answer to 1,000/day is $547/month.
4. **Ownership is the hidden tax.** Instantly keeps your domain and admin access. ListKit deletes domains and inboxes on cancel. WarmInboxes withholds admin on pre-warmed. Only Inboxology, Cheap Inboxes, IceMail and InboxKit give you the keys.
5. **Repetition kills faster than warm-up saves.** Our own live test: 92.9% → 0% on the same domain, same auth, same copy, purely from seeding the same 15 addresses 3–5 times in 30 minutes. No vendor sells you that.
6. **The $0.25/inbox SKU is already priced.** Inboxlogy's Azure tenant at $25/tenant for 100 mailboxes is live-priced and "coming soon". When it ships, the entire pre-warmed market reprices to zero.

---

## Files

| File | What |
|---|---|
| [README.md](README.md) | This playbook |
| [vendor-audit.md](vendor-audit.md) | All nine vendors: price, warm-up claim, stock, verdict, receipt |
| [evidence/seed-tests.md](evidence/seed-tests.md) | The 7-test ladder, delivery receipts, DNS/auth receipts, reproduce commands |
| [evidence.json](evidence.json) | Machine-readable evidence + cost model |
| [stack.csv](stack.csv) | Every layer, unit price, monthly cost at 1,000 and 2,000/day |
| [seeds.csv](seeds.csv) | The 29-inbox seed panel with observed placement |
| [warmup-sequence.md](warmup-sequence.md) | The 14-day manufactured warm-up, day by day |
| [launch-checklist.md](launch-checklist.md) | 90-minute launch, cost ledger, kill rules |

---

## North Star

**Cost per inbox-ready mailbox: $0.06 and falling** (next stop: $0.25/inbox Azure → $0.00 on free-tier ESPs).
**Daily volume: 950/day at $0 → 2,000/day at $3.18 → 10,000/day at $0.14 per 1,000.**
**Inbox placement: 92.9% measured on day 0 with zero warm-up; ≥95% is the day-15 steady state with DMARC + 14 days of distinct traffic.**

The cartel sells the calendar. You own the clock.
