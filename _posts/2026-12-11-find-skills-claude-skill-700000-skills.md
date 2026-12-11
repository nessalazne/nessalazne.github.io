---
layout: post
title: "Find Skills: The Claude Skill That Finds Other Skills"
description: "Find Skills is a free Claude skill from Vercel Labs that searches a skills directory for your task and installs the best match. Setup takes one command."
author: ness
categories: [Claude Code, AI Automation]
tags: [find skills, claude skills, skills cli, vercel labs, claude code]
image: assets/images/find-skills-claude-skill-700000-skills-header.jpg
featured: false
---

Find Skills is a free Claude skill that finds other skills for you. You tell Claude Code what you are trying to do, and the skill searches the open skills directory at skills.sh, checks which results are worth trusting, and installs the best one into your setup. It comes from Vercel Labs, it installs with one command, and as of 11 December 2026 its skills.sh page shows 4.8 million installs.

---

## Get the Free Guide

The guide has the install command, the full Find Skills instructions file, the search commands I run and a fix table for when an install goes wrong.

**[Get the free Find Skills Install Guide →](https://hub.digicuratoragency.com/freebie?kw=finder)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/dHZhBlLoZgs"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## What Is the Find Skills Claude Skill?

Find Skills is an instruction file that turns Claude into a search engine for Claude skills. A skill, if you are new to this, is a premade set of instructions that teaches Claude how to do one specific job. Find Skills does one job too: it finds the right skill for whatever you are working on.

An engineer at Vercel built it, and it lives in the `vercel-labs/skills` repo on GitHub, which had about 43,300 stars when I checked in December 2026. That repo also holds the Skills CLI (`npx skills`), the small command line tool that does the actual searching and installing. Find Skills is the part that teaches Claude when and how to use it.

The directory behind it is big. In the video I called it around 700,000 skills, covering everything from writing content to building apps to research. Nobody is scrolling through that by hand.

## How Does Find Skills Work?

Find Skills works in four moves, and the third one is where most people's manual searching falls short.

1. **It reads what you need.** When you ask "how do I do X" or "is there a skill for X", it works out the domain and the specific task.
2. **It checks the leaderboard first.** The skills.sh leaderboard ranks skills by total installs, so popular options come up before a raw search.
3. **It vets the results.** The instructions tell Claude to prefer skills with 1,000+ installs, trust official sources like `vercel-labs`, `anthropics` and `microsoft`, and treat anything from a repo with fewer than 100 GitHub stars with suspicion.
4. **It offers to install.** If you say yes, it runs `npx skills add <owner/repo@skill> -g -y`, which installs the skill for your user account and skips the prompts.

That vetting step is the bit I like most. Search results alone will happily hand you a skill with nine installs from a stranger.

## How Do You Install Find Skills in Claude Code?

You install Find Skills with one command in your terminal, and you need Node.js 22.20 or later. This is the command from its skills.sh page:

```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

Add `-g` to install it for every project instead of just the current folder. For Claude Code, a global install lands in `~/.claude/skills/`, and a project install lands in `.claude/skills/`. The CLI also supports Codex, Cursor, OpenCode, Gemini CLI and dozens of other agents, and it asks which ones you want if it cannot detect them.

Then open a new Claude Code session and ask something like "find a skill for writing YouTube descriptions". If it replies with a skill name, an install count and an install command, it is working.

If you want a starting point before you search, I have written up the [free Claude skill packs for every department](https://blog.digicuratoragency.com/claude-skill-packs-every-department/) and the [four master skills behind my content system](https://blog.digicuratoragency.com/claude-master-skills-1m-views/).

## Which Skills CLI Commands Should You Know?

The Skills CLI has a short list of commands, and these five cover almost everything I do with it.

| Command | What it does |
|---------|--------------|
| `npx skills find [query]` | Search for skills by keyword |
| `npx skills add <source>` | Install a skill from GitHub or another source |
| `npx skills list` | Show what you have installed |
| `npx skills update` | Update installed skills |
| `npx skills remove [skills...]` | Remove a skill |

You rarely need to type these yourself once Find Skills is in. Claude runs them for you. They are still worth knowing for the day you want to see what is installed or clean house.

Vercel Labs also makes the browser tool I covered in [Vercel Agent Browser](https://blog.digicuratoragency.com/vercel-agent-browser-coding-agent-control-browser/), and you can install it as a skill the same way.

## FAQ

### Is Find Skills free?

Yes. Find Skills and the Skills CLI are free and open source under the MIT license, published by Vercel Labs on GitHub.

### Does Find Skills only work with Claude Code?

No. The Skills CLI installs into Claude Code, Codex, Cursor, OpenCode, Gemini CLI and many other coding agents, because skills follow a shared Agent Skills specification.

### How does Find Skills decide which skill to recommend?

It checks the skills.sh leaderboard, then searches, then prefers skills with 1,000+ installs from well-known sources. It treats skills from repos with fewer than 100 GitHub stars with caution.

### Where do installed skills go?

For Claude Code, a global install goes to `~/.claude/skills/` and a project install goes to `.claude/skills/` in the current folder.

### What if Find Skills finds nothing?

It tells you no match was found, offers to help with the task directly, and suggests making your own skill with `npx skills init`.

## Start Searching Instead of Hunting

If you use Claude a lot, Find Skills saves you the hunt: describe the task, let it search the directory, and install the match it vets. One command gets it running, and from then on every "is there a skill for this" question has an answer.

Once your skills are sorted, the next bottleneck is usually making the videos about what you built. Content Engine handles that part: paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads.

**[Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Find Skills free?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. Find Skills and the Skills CLI are free and open source under the MIT license, published by Vercel Labs on GitHub." }
    },
    {
      "@type": "Question",
      "name": "Does Find Skills only work with Claude Code?",
      "acceptedAnswer": { "@type": "Answer", "text": "No. The Skills CLI installs into Claude Code, Codex, Cursor, OpenCode, Gemini CLI and many other coding agents, because skills follow a shared Agent Skills specification." }
    },
    {
      "@type": "Question",
      "name": "How does Find Skills decide which skill to recommend?",
      "acceptedAnswer": { "@type": "Answer", "text": "It checks the skills.sh leaderboard, then searches, then prefers skills with 1,000+ installs from well-known sources. It treats skills from repos with fewer than 100 GitHub stars with caution." }
    },
    {
      "@type": "Question",
      "name": "Where do installed skills go?",
      "acceptedAnswer": { "@type": "Answer", "text": "For Claude Code, a global install goes to ~/.claude/skills/ and a project install goes to .claude/skills/ in the current folder." }
    },
    {
      "@type": "Question",
      "name": "What if Find Skills finds nothing?",
      "acceptedAnswer": { "@type": "Answer", "text": "It tells you no match was found, offers to help with the task directly, and suggests making your own skill with npx skills init." }
    }
  ]
}
</script>
