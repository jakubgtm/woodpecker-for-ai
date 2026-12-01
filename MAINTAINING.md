# Maintaining this repo (for the Woodpecker team)

The goal: prospects' AI assistants answer the repetitive pre-sales questions (≈10 a month, usually long AI-written lists), so support only gets the 2–3 questions that truly need a human.

## Rules
1. **Public facts only.** Everything in `WOODPECKER-FOR-AI.md` must be on a public Woodpecker page, with the link next to it. No internal notes, no customer data, no "the team told me".
2. **Unknown stays unknown.** If something is not public, write "not stated publicly". The AI turns those into the "Still to confirm with Woodpecker" list.
3. **Update the date** at the top of `WOODPECKER-FOR-AI.md` every time you re-check.

## When to update
- Price change on woodpecker.co/pricing → Part 3.
- New Terms of Service or Sending Policy → Part 6.
- New API endpoints → Part 7 table.
- A question keeps reaching support that this file could answer → add the answer to Part 8 (and publish it on a help article first if it isn't public yet).

## Open gaps worth publishing (each one would remove a support question)
Today these are "not stated publicly", so every AI tells the prospect to ask:
- Time from payment until bought mailboxes are live.
- Whether SMTP/IMAP logins of bought mailboxes may be used in other software / outside warm-up tools (the infra help article contradicts itself).
- Who owns domains bought through Woodpecker and how to transfer them out; what happens to them on cancellation.
- Pausing a single mailbox via API.
- Whether every mailbox bought through Woodpecker needs its own paid warm-up slot.
- Whether the HubSpot/Pipedrive sync needs the $20 integrations add-on (the pricing label suggests yes), and whether Salesforce is supported (not on the pricing page).
- Warm-up partners: the warm-up page says Mailivery or Warmy, the pricing page also lists Mailreef.
- Domain price: pricing page says ~$12/year, the infra help article says $13–20/year.
- Days of notice before a suspension.
- Trial limit: pricing page says 500 emails, Billing FAQ says 100.
- Whether contacts the sender collects from public sources count as a "list" under the Sending Policy's consent wording.
- Policy on emailing public-sector bodies.

## Testing a change
Paste one of the requests from `examples/` into ChatGPT and Claude with the Option 1 prompt from the README and check the answer matches the example.
