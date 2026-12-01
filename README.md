# Ask your AI about Woodpecker

Evaluating [Woodpecker](https://woodpecker.co) for cold email? Get answers about **pricing, mailboxes, domains, warm-up, the API and sending rules** from your own AI assistant (ChatGPT, Claude, Gemini, Copilot…) in under a minute, without waiting for a sales or support reply.

This repository holds one file, [`WOODPECKER-FOR-AI.md`](WOODPECKER-FOR-AI.md), with Woodpecker's public facts, prices and policies, each linked to its source. Your AI reads it and answers your exact question, does the math for your volumes, and lists anything Woodpecker still needs to confirm.

No coding, no account, no installation.

---

## Option 1: paste one message (30 seconds)

Copy this into ChatGPT, Claude or any AI chat that can open links, then add your question at the end:

```
Read this file first and follow the instructions at the top of it:
https://raw.githubusercontent.com/jakubgtm/woodpecker-for-ai/main/WOODPECKER-FOR-AI.md

Then answer my question about Woodpecker:
[paste your question or requirements here]
```

## Option 2: attach the file (if your AI can't open links)

1. Open [`WOODPECKER-FOR-AI.md`](WOODPECKER-FOR-AI.md).
2. Click the **download icon** (top right of the file view) to save it.
3. Drag the file into your AI chat and ask your question.

## Option 3: set it up once, ask forever

- **ChatGPT:** create a custom GPT (or a Project), upload `WOODPECKER-FOR-AI.md` as knowledge, and paste the line *"Follow the instructions in WOODPECKER-FOR-AI.md"* into its instructions.
- **Claude:** create a Project, add `WOODPECKER-FOR-AI.md` to Project knowledge.
- **Developers / AI agents:** point your tool at [`llms.txt`](llms.txt).

---

## What you can ask

- "We need to send 1,500 emails a day, growing to 3,000. How many inboxes and domains, and what will it cost per month?"
- "Can we use mailboxes bought through Woodpecker in our own software via SMTP/IMAP?"
- "Can we reach public-sector organisations without prior opt-in? What do Woodpecker's rules say?"
- "What can the API do? Can it create domains or pause mailboxes?"
- "How long until new inboxes can send?"

See two full worked answers in [`examples/`](examples):
- [Infrastructure request: 130 → 260 inboxes, API, forwarding, warm-up](examples/01-infrastructure-request.md)
- [Compliance question: emailing Slovak municipalities about a free webinar](examples/02-compliance-question.md)

## Still need a human?

Your AI will end every answer with a short **"Still to confirm with Woodpecker"** list. Paste that list into the chat on [woodpecker.co](https://woodpecker.co) and you'll get a faster, more precise reply.

---

**Good to know**
- Facts were last checked on the date at the top of `WOODPECKER-FOR-AI.md`. The [pricing page](https://woodpecker.co/pricing/), [Terms of Service](https://woodpecker.co/terms-of-service/) and [Sending Policy](https://woodpecker.co/woodpecker-sending-policy/) are always the binding sources.
- Nothing here is legal advice.
- Maintainers: see [`MAINTAINING.md`](MAINTAINING.md).
