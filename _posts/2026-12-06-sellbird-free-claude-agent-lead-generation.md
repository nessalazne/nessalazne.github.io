---
layout: post
title: "Sellbird: Free Claude Agent for Lead Generation"
description: "Sellbird is a free, open source Claude agent for lead generation. It finds businesses, writes personal cold email and drafts replies on your Claude plan."
author: ness
categories: [Claude Code, AI Automation]
tags: [lead generation, cold email, claude code, open source, sales automation]
image: assets/images/sellbird-free-claude-agent-lead-generation-header.jpg
featured: false
---

Sellbird is a free, open source Claude agent for lead generation. You tell it what you sell and who your ideal customer is, and it finds businesses that fit, reads their websites, writes each one a personal cold email, and drafts your answers to the replies. It runs on your existing Claude Pro or Max plan through the Claude Code CLI, so there is no API key and no extra bill.

If you have been putting off outreach because it eats your week, this is the tool I would try first. Below is how it works, what it costs, and how to get it running.

---

## Get the Free Guide

The guide walks you through installing Sellbird, training it on your own offer, and the commands I use to run a safe first campaign.

**[Get the free Sellbird Setup Guide →](https://hub.digicuratoragency.com/freebie?kw=leads)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/8NdynNhqHkI"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## What is Sellbird and who made it?

Sellbird is an open source outreach platform by the GitHub user ethanplusai, and it used to be called Harvey. I covered it under the old name in [my post on the Harvey open source sales agent](https://blog.digicuratoragency.com/harvey-open-source-sales-agent-claude-code/). As of December 2026 the repo has around 8,800 stars, it is licensed under AGPL-3.0, and it needs Python 3.11 or newer.

Same project, same history. Version 0.5 added the part I like most: Sellbird now lives inside Claude Code, Claude desktop and Codex, so you can ask your agent "What needs me?" and get a card back with what it did overnight and what is waiting for your OK.

## How does Sellbird find and email new customers?

Sellbird is a pipeline you can run end to end or stop at any step. Here is what each stage does, taken from the project's README:

1. **Find companies.** It searches for businesses that match your customer, free on OpenStreetMap or on a paid source you pick.
2. **Learn why they'd buy.** It reads each company's own website for buying signals you confirmed, like no online booking or a role they are hiring for. This step makes no model calls.
3. **Find who decides.** It looks for the owner or manager named on the company's pages, two people per company at most.
4. **Check the address.** Every email is marked verified, risky, guess or invalid, and only deliverable ones are ever sent to.
5. **Write and send.** Claude writes a short sequence for each person from what it found, then sends from your Gmail, Microsoft 365 or SMTP mailbox inside your daily limit.
6. **Handle replies.** It reads every reply, sorts out who is interested, drafts an answer, and honours opt-outs at once.

Everything is tracked in its own dashboard, from the first business it finds to the booked meeting. Every 15 minutes the loop checks your pipeline and picks the next move, as long as your computer is on.

## What does Sellbird cost to run?

Sellbird itself is free, and the thinking runs on the Claude subscription you already pay for. The README breaks the rest down like this:

| What | Cost |
|---|---|
| Claude Pro or Max (or a ChatGPT plan with Codex) | The subscription you already have |
| Finding businesses | $0 on OpenStreetMap, about $0.37 per 1,000 on DataForSEO |
| Reading their websites | $0, three HTTP requests each and no model call |
| Sending | A mailbox, about $7 a month for Google Workspace |
| Checking addresses | Reoon's free tier gives 600 checks a month |

There is no Apollo, ZoomInfo or Clay in the stack. If you already pull local leads another way, it pairs well with the [free Google Maps scraper Claude Code runs for you](https://blog.digicuratoragency.com/google-maps-scraper-kit-claude-code/).

## Will Sellbird send emails without asking me?

No. By default every outgoing email waits in the Outbox for your approval until you turn on autopilot yourself. Before anything leaves, a pre-send check with no model involved rejects unfilled merge tags, overlong emails, extra links and undeliverable addresses.

Your agent can read, draft, plan and explain. Approving, sending and buying are always your clicks in the app, and `sellbird sending pause` stops everything at once. That matters for cold email, where one bad batch can hurt your domain. If you want a softer opener for local businesses, I like [building the site first and sending that as the pitch](https://blog.digicuratoragency.com/local-business-outreach-claude-website/).

## How do I set up Sellbird with Claude Code?

The fastest route is to let Claude Code do the setup. Clone the repo, open Claude Code in the folder, and say "set up Sellbird for me". The repo's `CLAUDE.md` turns Claude into the setup guide.

```bash
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
claude
```

You need Claude Pro or Max with the CLI signed in, a mailbox to send from (ideally on a separate sending domain), and an address checker. Then `sellbird train https://your-company.com` teaches it your product, and `sellbird run` starts the loop.

## FAQ

### Is Sellbird really free?

Yes. Sellbird is open source under AGPL-3.0 and costs nothing to download. You pay for your Claude plan and a sending mailbox, and paid lead sources are optional.

### Do I need an Anthropic API key to use Sellbird?

No. Sellbird thinks through the Claude Code CLI on your Claude Pro or Max plan, so there is no API key and no per-token billing.

### Does Sellbird work with ChatGPT?

Yes, through the Codex CLI on a ChatGPT plan. ChatGPT in a browser cannot reach Sellbird on your machine, so use Codex.

### Is Sellbird the same as Harvey?

Yes. Harvey was renamed Sellbird in version 0.4.0, and an existing Harvey setup carries over with your config, data and dashboard sign-in.

## Start your first campaign

Sellbird gives a solo founder a Claude agent for lead generation that finds the businesses, writes the emails and handles the replies, while you keep the final say on what gets sent. Grab the free guide above for the full setup and the exact commands.

And if you want the videos made for you too, Content Engine lets you paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads. **[Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Sellbird really free?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. Sellbird is open source under AGPL-3.0 and costs nothing to download. You pay for your Claude plan and a sending mailbox, and paid lead sources are optional." }
    },
    {
      "@type": "Question",
      "name": "Do I need an Anthropic API key to use Sellbird?",
      "acceptedAnswer": { "@type": "Answer", "text": "No. Sellbird thinks through the Claude Code CLI on your Claude Pro or Max plan, so there is no API key and no per-token billing." }
    },
    {
      "@type": "Question",
      "name": "Does Sellbird work with ChatGPT?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes, through the Codex CLI on a ChatGPT plan. ChatGPT in a browser cannot reach Sellbird on your machine, so use Codex." }
    },
    {
      "@type": "Question",
      "name": "Is Sellbird the same as Harvey?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. Harvey was renamed Sellbird in version 0.4.0, and an existing Harvey setup carries over with your config, data and dashboard sign-in." }
    }
  ]
}
</script>
