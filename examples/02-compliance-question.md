# Example 2: compliance question (Slovak municipalities)

This shows the kind of answer an AI should give using `WOODPECKER-FOR-AI.md`.

## The question (summary)

A Slovak training company wants to invite about 300 Slovak municipalities to a free webinar. The addresses are official ones published on the municipalities' own websites. They have no prior opt-in and rely on Slovak Act No. 452/2021, Section 116, which allows direct marketing to publicly listed contacts of legal entities under conditions. They plan to identify themselves, include an unsubscribe link, honour opt-outs and document their sources.

They ask:
1. Is this outreach allowed under Woodpecker's policies without prior opt-in?
2. Can Woodpecker grant individual approval or an exception based on Slovak law?
3. Can they import their contacts and send automated campaigns from their own company domain?
4. Do any extra documents, technical requirements or sending limits apply?

---

## The answer

**Short version:** Woodpecker's terms don't ban cold email without opt-in where the law allows it. They require B2B sending, honouring opt-outs, and obtaining consent "if required" by law. Whether your case is lawful is your responsibility; Woodpecker doesn't give individual legal approvals. Importing contacts and sending from your own domain is a standard feature.

### 1. Is it allowed without prior opt-in?
What Woodpecker's [Terms of Service](https://woodpecker.co/terms-of-service/) say:
- Emails must be **B2B**: "within the scope of B2B relations".
- **No spam**, spoofing or phishing.
- You must **not email people who opted out**.
- You must give notice and "obtain consent **if required**" by law. So prior opt-in is needed only where the law requires it. There's no blanket ban on cold email.
- You must follow the law of your country **and** of the recipients' countries (here both are Slovakia).

Two points to check with Woodpecker, because its public documents don't cover them directly:
- The [Sending Policy](https://woodpecker.co/woodpecker-sending-policy/) says emails go out "only with prior consent or an equivalent legal ground". Your Slovak legal exception would be that ground. The policy then describes "clear, explicit and provable consent" and warns against **bought, exchanged or rented** lists. You don't buy lists, but it doesn't say how it treats addresses you collect yourself from public websites.
- The terms say "B2B" but don't mention **public-sector bodies** like municipalities.

### 2. Individual approval or an exception?
Woodpecker publishes **no process for individual compliance approvals or legal exceptions**. Its GDPR material is labelled "general information, not legal advice" ([source](https://woodpecker.co/blog/gdpr-email-compliance-checklist/)). Whether Section 116 of Act 452/2021 covers your campaign is a question for a Slovak lawyer or the regulator you cited. Woodpecker treats you as the party responsible for it. Under its [Data Processing Addendum](https://woodpecker.co/data-processing-addendum/) you are the data controller and confirm you have a legal basis for the data you upload.

Woodpecker's own guidance is relevant to your plan:
- Relying on legitimate interest "needs an assessment rather than an assumption".
- Generic addresses (like obec@ or info@) may fall outside GDPR's definition of personal data, but e-privacy and marketing rules can still apply.

### 3. Import contacts and send from your own domain?
Yes.
- Import prospects from CSV or Excel. [CSV guide](https://woodpecker.co/help-center/en/articles/5241895-our-csv-and-excel-file-guide-importing-prospects)
- Connect your company mailbox: Google and Microsoft in one click, any other provider via SMTP/IMAP. [Guide](https://woodpecker.co/help-center/en/articles/5234613-how-to-connect-a-custom-email-account-to-woodpecker)
- Automated follow-up sequences, an unsubscribe link, and a blacklist that stops emails to anyone who opted out.

### 4. Extra requirements and limits
- **Sending Policy limits:** bounce rate under 8%, spam complaints under 0.08% when sending over 1,000 (never more than 50/day), opt-outs under 1.4%, invalid addresses under 4%, no spam traps. Going over can lead to suspension, normally with a prior warning.
- **Volume:** Woodpecker recommends 25–35 emails per mailbox per day. 300 municipalities from one mailbox is about 2 weeks at that pace, or about a week with two mailboxes.
- **Verify the list first.** Email verification is unlimited and included, and it helps keep bounces low.
- **Data protection:** the DPA applies automatically (no signature needed). Data is hosted in the EU (OVHcloud, France). [Legal FAQ](https://woodpecker.co/legal-faqs/)
- **No extra documents** are required by Woodpecker's public terms before you start. Keep your source documentation in case of a complaint.
- **Free trial:** 14 days or 500 emails, no card. That covers 300 recipients, though it may not cover all follow-up steps.

---

### Still to confirm with Woodpecker
Paste into the chat on woodpecker.co:
1. Does the Sending Policy's consent wording apply to official addresses we collected ourselves from municipalities' public websites (not bought or rented)?
2. Are public-sector bodies (municipalities) acceptable recipients under the "B2B relations" rule in the Terms of Service?

**Legal question for your own lawyer, not Woodpecker:** does Section 116 of Act No. 452/2021 Coll. cover this campaign?
