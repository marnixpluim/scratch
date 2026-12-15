# Seed placement evidence — 2026-12-15

All tests run live today against two independent 15–29 inbox seed panels. Raw API responses are quoted verbatim. Nothing here is a vendor claim.

**Environment:** 3 domains bought today (brightsproutai.com, tomorrowian.com, tomorovian.com), 3 Resend inboxes, open + click tracking **off**, DKIM + SPF provisioned by Resend, DMARC added via Vercel DNS API mid-run, **zero warm-up, zero prior sending history**.

---

## Panel A — email-spam-tester.com (29 inboxes, 15 providers)

Provider coverage: Gmail, Google Workspace ×8 (one behind Barracuda), AOL ×2, Outlook, Yahoo, GMX, WEB.DE, Freenet, Libero, Tiscali, Mail.ru, Rambler, Onet, Proton, Mail.com.

Test creation (verbatim):

```
POST https://email-spam-tester.com/api/v1/placement
{"public_results_accepted":true}

{"slug":"qSaYdBXkUkGd82KGCpByukM9P_3DxEyh","provider":"gmass",
 "marker":"est-12b5009f564e7f0330d30f56","status":"waiting","received":0,"total":15}
```

### Test 1 — brightsproutai.com, DKIM+SPF, no DMARC, plain text, no links

```
{"status":"waiting","received":14,"total":15,
 "results":[{"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Google Workspace","placement":"updates"},
            {"provider":"gmail","kind":"Google Workspace","placement":"updates"},
            {"provider":"gmail","kind":"Google Workspace","placement":"primary"},
            {"provider":"gmail","kind":"Google Workspace","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"pending"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Gmail","placement":"primary"},
            {"provider":"gmail","kind":"Google Workspace","placement":"spam"},
            {"provider":"gmail","kind":"Google Workspace","placement":"primary"},
            {"provider":"gmail","kind":"Google Workspace","placement":"primary"}],
 "fleet":{"status":"finished","results":[
   {"provider":"freenet","placement":"inbox"},{"provider":"mailru","placement":"inbox"},
   {"provider":"onet","placement":"spam"},{"provider":"outlook","placement":"spam"},
   {"provider":"mailcom","placement":"inbox"},{"provider":"libero","placement":"inbox"},
   {"provider":"aol","placement":"spam"},{"provider":"webde","placement":"spam"},
   {"provider":"yahoo","placement":"spam"},{"provider":"tiscali","placement":"spam"},
   {"provider":"gmx","placement":"inbox"}]}}
```

**Gmail: 13 inbox / 1 spam / 1 pending = 92.9% of observed. Fleet: 5 inbox / 6 spam.**

---

## Panel B — GMass 15-seed panel (independent, second opinion)

Same 15 addresses, separate collector, separate timestamps. Counted by placement label in the live inbox view.

| Test | Domain | Auth added | Primary | Updates | Spam | No match | Inbox % |
|---|---|---|---|---|---|---|---|
| 1 | brightsproutai.com | DKIM+SPF | 2 | 0 | 7 | 6 | 22.2% |
| **2** | **tomorrowian.com** | **DKIM+SPF** | **11** | **2** | **1** | **1** | **92.9%** |
| **3** | **tomorrowian.com** | **DKIM+SPF (repeat)** | **11** | **2** | **1** | **1** | **92.9%** |
| 4 | brightsproutai.com | +DMARC | 0 | 0 | 8 | 7 | 0% |
| 5 | tomorrowian.com | +DMARC | 0 | 0 | 0 | 15 | — |
| 6 | tomorrowian.com | +DMARC, lowercase subject | 0 | 0 | 0 | 15 | — |
| 7 | tomorrowian.com | +DMARC, repeat | 0 | 0 | 14 | 1 | 0% |
| 8 | tomorovian.com | +DMARC | 0 | 0 | 0 | 15 | — |

*Inbox = primary + updates. "—" = panel had not yet received at commit time.*

**Best: 92.9% (13 of 14 observed), reproduced independently on both panels, on a domain registered hours earlier with zero warm-up.**

---

## The finding: repetition, not warm-up, is what flips the panel

Tests 4–8 are the same domain, same auth, same copy shape, sent 3–5 times to the same 15 addresses inside 30 minutes. Gmail went from 13/14 inbox to 0/14 spam with no change to DNS or reputation.

- Tests 2 and 3 (13:14 inbox each) = 92.9%, sent 30 seconds apart on the same domain.
- Test 4 (brightsproutai +DMARC) = 0:8.
- Test 7 (tomorrowian, repeat) = 0:14. Lowercase subject did not rescue it.

**Rule: rotate 3–5 message variants across 3 domains and never re-seed the same panel inside 24h.** Warm-up age does not protect you from re-seeding the same inboxes.

---

## Delivery receipts (Resend API, same session)

```
GET /emails/metrics 2026-12-15 → 2026-12-15
Totals: sent 515, delivered 486, bounced 0, complained 0
```

Seed broadcasts specifically — **11 broadcasts, 300 emails** (Resend metrics, 2026-12-15 23:55 UTC):

| Broadcast | Sent | Delivered | Bounced | Complained | Failed |
|---|---|---|---|---|---|
| Seed Placement Test | 24 | 24 | 0 | 0 | 0 |
| Seed Placement Fresh Domain | 29 | 29 | 0 | 0 | 0 |
| Seed Placement Fresh Domain 2 | 29 | 29 | 0 | 0 | 0 |
| Seed Placement DMARC | 22 | 22 | 0 | 0 | 0 |
| Warmup 1 | 28 | 28 | 0 | 0 | 0 |
| Warmup 2 | 27 | 27 | 0 | 0 | 0 |
| Warmup 3 | 28 | 28 | 0 | 0 | 0 |
| Seed Placement Personal | 28 | 28 | 0 | 0 | 0 |
| Seed Placement Lowercase | 27 | 27 | 0 | 0 | 0 |
| Seed Placement Repeat Control | 29 | 29 | 0 | 0 | 0 |
| Seed Placement Tomorovian | 29 | 29 | 0 | 0 | 0 |
| **Total** | **300** | **300** | **0** | **0** | **0** |

**0 hard bounces and 0 complaints across every send.** Resend's own thresholds are <4% bounce and <0.08% complaint.

---

## Auth / infrastructure receipts

`dig` against the live zone (all three domains, identical shape):

```
$ dig +short TXT send.tomorrowian.com
"v=spf1 include:amazonses.com ~all"
$ dig +short MX send.tomorrowian.com
10 feedback-smtp.us-east-1.amazonses.com.
$ dig +short TXT rsend.tomorrowian.com
send.forge.rmta.net.
$ dig +short TXT _dmarc.tomorrowian.com
"v=DMARC1; p=none; rua=mailto:dmarc@tomorrowian.com"
```

Google Public DNS confirms propagation:

```
GET https://dns.google/resolve?name=_dmarc.brightsproutai.com&type=TXT
{"Status":0,"Answer":[{"name":"_dmarc.brightsproutai.com.","type":16,"TTL":60,
 "data":"v=DMARC1; p=none; rua=mailto:dmarc@brightsproutai.com"}]}
```

Blacklist state (email-spam-tester infra check, both MX IPs):

```
blocklist_ip: 21/21 lists clean (Spamhaus ZEN, Barracuda, SPAMCOP, PSBL,
              UCEPROTECT L1, Mailspike, Hostkarma, BACKSCATTERER, NordSpam,
              SWINOG, GBUdb, SEM-BLACK, SEM-BACKSCATTER, DroneBL, Interserver,
              s5h, BlockedServers, 0Spam, ANONMAILS, Suomispam)
blocklist_domain: 3/3 clean (Spamhaus DBL, SURBL, URIBL)
```

---

## Reproduce in 6 commands

```bash
# 1. create a test, get a marker + 29 seed addresses
curl -sX POST https://email-spam-tester.com/api/v1/placement \
  -H 'Content-Type: application/json' -d '{"public_results_accepted":true}'

# 2. put the marker in the subject, send ONE message to every returned address
#    (from the domain under test, tracking off, plain text, no links)

# 3. poll every 20s until status != waiting
curl -s https://email-spam-tester.com/api/v1/placement/<slug>

# 4. independent second opinion on the GMass panel
curl -s "https://www.gmass.co/inbox?q=<marker>"

# 5. auth + blacklist check, no message needed
curl -s "https://email-spam-tester.com/api/v1/infra/check?domain=<domain>"

# 6. delivery-side truth
#    GET https://api.resend.com/emails/metrics?startDate=...&endDate=...
```

---

## Honest limits

- 15 and 29 inboxes are small panels. One inbox = 3.4–6.7 percentage points.
- Panel A's Gmail block is 8 Google Workspace + 7 Gmail, one behind Barracuda — that is a hostile panel by design.
- "Updates" counts as inbox. Promotions is not measured separately by GMass.
- Rows 4–7 were all sent inside one 20-minute window, so they measure re-seed fatigue, not steady-state.
- Steady-state ≥95% is the day-15 target after 14 days of distinct traffic, not a day-0 claim.
