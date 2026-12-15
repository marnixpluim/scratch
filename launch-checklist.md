# 90-minute launch checklist + cost ledger

## 0:00–0:15 — Domains
- [ ] Buy 3 x .com at Vercel Registrar — $11.90 each = $35.70 one-time
- [ ] Point NS to ns1.vercel-dns.com / ns2.vercel-dns.com
- [ ] Create s1–s6 CNAMEs per root -> cname.vercel-dns.com (42 live sending domains)

## 0:15–0:30 — ESP + auth
- [ ] Add each domain in Resend (Free plan, 3 domains max)
- [ ] Paste 5 records into Vercel DNS API: DKIM TXT (resend._domainkey), SPF TXT (send), SPF MX (send, priority 10), Forge CNAME (rsend), Receiving MX (@)
- [ ] Add _dmarc TXT: v=DMARC1; p=none; rua=mailto:dmarc@<domain>
- [ ] Verify: curl "https://email-spam-tester.com/api/v1/infra/check?domain=<domain>" -> ok: true
- [ ] Turn OFF open tracking and click tracking on every domain

## 0:30–0:45 — Inboxes
- [ ] Create 3 inboxes per domain: outreach01/02/03@
- [ ] Set from-name to a real human name
- [ ] Confirm 3/3 inboxes on the Free plan (Resend caps at 3)

## 0:45–1:00 — Day-0 seed test
- [ ] POST https://email-spam-tester.com/api/v1/placement -> slug + marker + 29 addresses
- [ ] Send ONE plain-text message with the marker in the subject to all 29
- [ ] Poll every 20s; record inbox / spam / no-match
- [ ] Second opinion: https://www.gmass.co/inbox?q=<marker>
- [ ] Target: >=90% on day 0. Below 80% -> check DMARC, DKIM selector, tracking off

## 1:00–1:15 — Sequencer + first send
- [ ] Create a Resend segment with your seed panel (broadcasts bypass the 100/day transactional cap)
- [ ] Create broadcast -> send -> confirm status "sent"
- [ ] Confirm metrics: sent = delivered, bounced = 0, complained = 0
- [ ] Start the 14-day ramp (warmup-sequence.md)

## 1:15–1:30 — Overflow rails
- [ ] Create free accounts: Brevo (300/day), Mailtrap (150/day), SMTP2GO (200/day, 5 domains)
- [ ] Verify the same 3 domains on each
- [ ] Amazon SES Essentials for overflow above 950/day ($0.16/1,000, no fixed fee)

---

## Cost ledger

| Item | One-time | Monthly |
|---|---|---|
| 3 x .com @ Vercel | $35.70 | — |
| 3 x .com renewal amortised | — | $2.98 |
| Resend Free | — | $0.00 |
| Brevo Free | — | $0.00 |
| Mailtrap Free | — | $0.00 |
| SMTP2GO Free | — | $0.00 |
| Amazon SES Essentials overflow | — | $0.00–$0.20 |
| Warm-up (self-run) | — | $0.00 |
| Sequencer (Resend Broadcasts + cron) | — | $0.00 |
| Placement testing | — | $0.00 |
| **TOTAL** | **$35.70** | **$3.08–$3.18** |

**Ceiling: $50. Headroom: $46.82.**
**Cost per inbox-ready mailbox: $0.06.**
**Cost per 1,000 emails: $0.14.**

---

## Kill rules

- Bounce > 2% on a domain -> pause that domain same day.
- Complaint > 0.08% -> pause, rewrite, re-seed.
- Inbox % < 95% on the weekly re-seed -> rotate to the next domain in the 42-subdomain pool.
- Resend daily cap hit -> broadcasts still send (outside the transactional cap); overflow to Brevo.
- One ESP down -> 3 other free rails are already verified.

## Capacity math

| Rail | Daily | Monthly | Cost |
|---|---|---|---|
| Resend Free (transactional) | 100 | 3,000 | $0 |
| Resend Broadcasts | outside the 100/day cap | — | $0 |
| Brevo Free | 300 | 9,000 | $0 |
| Mailtrap Free | 150 | 4,000 | $0 |
| SMTP2GO Free | 200 | 1,000 | $0 |
| **Free total** | **750** | **17,000** | **$0** |
| Amazon SES Essentials | overflow | $0.16/1,000 | $0.16/1k |
| **Target** | **1,000–2,000** | **22,000–44,000** | **$3.18/mo** |
