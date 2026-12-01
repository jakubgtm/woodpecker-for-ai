# Example 1: infrastructure request (130 → 260 inboxes)

This shows the kind of answer an AI should give using `WOODPECKER-FOR-AI.md`. Facts and prices as of the date at the top of that file.

## The question (as received)

> I need to set up the following to send 1,500 emails a day, growing to 3,000 a day:
> 1. Inboxes: 130 to start (1,500 a day at 15 per inbox, plus 30 spare), growing to 260.
> 2. Domains: 45 to start, 90 later, 3 inboxes per domain. You buy them, or we use our own.
> 3. DNS: SPF, DKIM and DMARC set up on every domain by you.
> 4. Logins: SMTP and IMAP for every inbox. We send and read replies from our own software.
> 5. API access (most important): list, create and pause domains and inboxes, get each inbox's login, health and reputation, forwarding settings.
> 6. Reply forwarding: 3 groups of domains, one per sender, never mixed.
> 7. Warmup: works with our outside warmup (Instantly) over SMTP/IMAP.
> 8. Plain text: link and open tracking off.
> 9. Two lanes: business inboxes on one set of domains, Gmail/Yahoo inboxes on another.
> 10. Ownership: we own the domains and can move them out.
> 11. Warning policy: notice and time to fix before any shutdown.
>
> Please send: price per month for 130/45 and 260/90; days from payment until live; days of warmup until 15/day; API docs; can we start with 50 inboxes this week?

---

## The answer

**Short version:** Woodpecker can buy the domains, set up DNS, forward replies per domain group and give you API access, at roughly **$660–$920/month** for 130 inboxes and **$1,270–$1,790/month** for 260. But Woodpecker is built for sending *from Woodpecker*. Your plan to send and read from your own software, and warm up in Instantly, depends on a point Woodpecker's docs leave unclear (outside use of bought inboxes), so confirm that first.

### Your requirements, one by one

| # | Requirement | Fit | Detail |
|---|---|---|---|
| 1 | 130 → 260 inboxes | ✅ | Bought per mailbox. 15/day is below Woodpecker's 25–35/day recommendation, so it's conservative. [Adaptive sending](https://woodpecker.co/features/adaptive-sending/) |
| 2 | 45 → 90 domains, 3 per domain | ✅ | Woodpecker buys the domains. It recommends 2–3 inboxes per domain. You can also bring your own domains ($12/year each). Their nameservers move to Woodpecker, and mailboxes come from Mailforge, Google, Microsoft or Azure. [Infra article](https://woodpecker.co/help-center/en/articles/10067377-buying-domains-email-accounts-and-dedicated-servers-in-woodpecker) |
| 3 | SPF, DKIM, DMARC by you | ✅ | Pre-configured. You don't get direct DNS access. [Pricing](https://woodpecker.co/pricing/) |
| 4 | SMTP/IMAP for every inbox, used in your own software | ⚠️ | Google, Microsoft and Azure inbox logins can be exported. Maildoso and Infraforge cannot. Another line in the same help article says bought inboxes "can be only used in Woodpecker". **Confirm.** |
| 5 | API: list / create / pause domains and inboxes, logins, health, reputation, forwarding | ⚠️ Partly | ✅ list inboxes, order domains and inboxes, delete them, get SMTP/IMAP logins, set forwarding. ❌ No documented "pause inbox" endpoint. ❌ No reputation score; health = sending stats, warm-up status, errors. [API docs](https://developers.woodpecker.co/docs/) |
| 6 | 3 forwarding groups, never mixed | ✅ | Forwarding address is set per domain (one by one or in bulk), so each group of domains can forward to its own inbox. |
| 7 | Outside warm-up (Instantly) | ❓ | Depends on #4. Woodpecker's own warm-up uses Mailivery or Warmy. **Confirm.** |
| 8 | Link and open tracking off | ✅ | Both can be off. Link tracking is off unless you tick it. |
| 9 | Two lanes (business vs Gmail/Yahoo) | ✅ / ❓ | You can buy Microsoft inboxes on one set of domains and Google inboxes on another. Woodpecker's "email service provider matching" can also send Google→Google and Microsoft→Microsoft. Woodpecker doesn't sell Yahoo inboxes. If you mean *recipient* lanes, segment them by domain set. |
| 10 | You own the domains and can move them out | ❓ | Not stated publicly. **Confirm.** |
| 11 | Notice before shutdown | ⚠️ | Sending Policy: "prior warning … in all cases unless the risk is deemed to be critical". No fixed number of days. [Sending Policy](https://woodpecker.co/woodpecker-sending-policy/) |

### Price per month (USD, monthly billing)

1,500/day × ~22 sending days ≈ 33,000/month → **50,000 plan**. 3,000/day ≈ 66,000/month → **100,000 plan**.

| Item | 130 inboxes / 45 domains | 260 inboxes / 90 domains |
|---|---|---|
| Plan | $79 (50k) | $119 (100k) |
| Inboxes at $4 (Maildoso/Mailforge) → $6 (Google/Microsoft) | $520 → $780 | $1,040 → $1,560 |
| Domains (~$1/mo each, billed yearly) | $45 | $90 |
| API add-on | $20 | $20 |
| **Total per month** | **≈ $664 – $924** | **≈ $1,269 – $1,789** |
| With annual billing (plan −33%, inboxes $3 / $4, paid upfront) | ≈ $508 – $638 | ≈ $969 – $1,229 |

Not included:
- **Woodpecker's own warm-up** beyond the 10 (50k) or 15 (100k) included slots costs $5/inbox/month. You'd only pay this if you warm up in Woodpecker instead of Instantly.
- If you only *send* from your own software, a smaller plan may be enough (a paid plan is required to buy domains). Confirm.

The final number is whatever checkout shows.

### Timing
- **Payment → inboxes live:** not stated publicly. Confirm.
- **Warm-up until 15/day:** Woodpecker says to wait 3–5 days after purchase, then warm up. Its calculator suggests about **2–3 weeks** for new domains before full cold volume. 15/day is a low target, so it's likely toward the shorter end, but there's no exact public number.

### API docs
[developers.woodpecker.co/docs](https://developers.woodpecker.co/docs/) (machine-readable: [llms.txt](https://developers.woodpecker.co/llms.txt)). $20/month, also available on the trial.

### Start with 50 inboxes this week?
No minimum is published. Buying domains needs a paid plan, not the free trial. The free trial (14 days / 500 emails) lets you test the software with inboxes you already own.

---

### Still to confirm with Woodpecker
Paste into the chat on woodpecker.co:
1. May we use the SMTP/IMAP logins of inboxes bought through Woodpecker in our own sending software and in Instantly warm-up, and for which providers? If yes, which plan do we need if we only send from our own software?
2. How many days from payment until bought inboxes are live? Could 50 be live this week?
3. Who owns domains bought through Woodpecker, and can we transfer them out (including if we cancel)?
4. Can a single inbox be paused via the API?
