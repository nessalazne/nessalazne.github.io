---
layout: post
title: "Free Claude Code Plugins on GitHub: The 5 I'd Install"
description: "Five free Claude Code plugins on GitHub: Ponytail, Unslop, Elephant Goldfish Model, Agent Reach and Claude Code Setup, with the install command for each."
author: ness
categories: [Claude Code, AI Automation]
tags: [free claude code plugins, claude code, ponytail, unslop, agent reach]
image: assets/images/free-claude-code-plugins-github-ponytail-unslop-header.jpg
featured: false
---

The best free Claude Code plugins on GitHub right now are Ponytail, Unslop, Google's Elephant Goldfish Model, Agent Reach and Anthropic's own Claude Code Setup. Ponytail cuts how much code and usage Claude Code burns through, Unslop makes vibe-coded apps look designed, and Elephant Goldfish reviews the plan before any code gets written. Agent Reach lets your agent read sites it normally can't, and Claude Code Setup scans your project and tells you which hooks, skills, subagents and MCP servers to add.

---

## Get the Free Guide

The guide has what each of the five plugins does, the exact install command for each one, and the first thing I'd try with it.

**[Get the free 5 Free Claude Code Plugins guide →](https://hub.digicuratoragency.com/freebie?kw=toolkit)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/-QZp6EZoqLw"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## Which Free Claude Code Plugins Are Worth Installing?

These five free Claude Code plugins each fix a different problem, so you can pick by what annoys you most today. All of them are free and open on GitHub, and each one installs with one or two commands.

| Plugin | Made by | What it fixes |
|---|---|---|
| Ponytail | Dietrich Gebert | Claude writing too much code and burning usage |
| Unslop | heydamir | Vibe-coded UI that looks AI-made |
| Elephant Goldfish Model | Google | Buggy, sloppy code from a plan nobody checked |
| Agent Reach | Panniantong | An agent that can't read gated sites |
| Claude Code Setup | Anthropic | Not knowing which hooks, skills and MCP servers to add |

I install one, test it on a real project, then add the next. Five new plugins at once makes it hard to tell which one changed what.

## How Does Ponytail Cut Claude Code Usage by Over 50%?

Ponytail cuts usage by making Claude Code write less code in the first place. The repo describes it as making your agent think like the laziest senior dev in the room, because the best code is the code you never wrote.

The author's own benchmark, run in Claude Code over 39 tasks with 5 runs each, reports 53% less code, 41% less time, 26% lower cost and 45% fewer tokens. It also reports that 98% of risky logic shipped with a test, against 68% without Ponytail. Treat those as the author's numbers, not a promise for your project.

Install it inside Claude Code with two separate prompts: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`. If token costs are your main worry, I also wrote about [how Jev cuts AI token costs by 70%](https://blog.digicuratoragency.com/jev-cut-ai-token-costs-70-percent/).

## How Do Unslop and Elephant Goldfish Fix Sloppy Output?

Unslop fixes how your app looks, and Elephant Goldfish fixes the plan behind the code. Together they cover the two places AI output most often goes wrong.

**Unslop** is a skill that turns vibe-coded, AI-looking UI into a designed interface. It first finds the slop (purple gradients, glows, emoji labels, shouty copy, uneven spacing), then sets a direction from your product and fixes the screen pass by pass. It works with Next.js, React, Vue, Svelte, Tailwind or plain HTML and CSS. I covered it next to four other design tools in [5 Claude Code frontend design skills that fix AI slop](https://blog.digicuratoragency.com/5-claude-code-frontend-design-skills/).

**Elephant Goldfish Model** is a Google open-source plugin for designing and reviewing software with agents. The Elephant holds your project context and drafts the spec. Goldfish reviewers then read that draft and the source files without the earlier conversation, which exposes assumptions you never wrote down. You approve the spec before anything gets built.

## What Do Agent Reach and Claude Code Setup Do?

Agent Reach gives your agent access to the web, and Claude Code Setup tells you what to add to your project. Both are good first installs on a new machine.

**Agent Reach** is a command line tool that lets your agent read and search sites it can't normally reach, with zero API fees. The repo lists Twitter, Reddit, YouTube, GitHub, Bilibili and XiaoHongShu, and the video also names LinkedIn and Instagram. One warning: the PyPI package called agent-reach is a different project, so install from the GitHub repo. My [Agent Reach walkthrough](https://blog.digicuratoragency.com/agent-reach-free-ai-web-scraping-claude/) has more on using it for research.

**Claude Code Setup** is an official Anthropic plugin. It scans your codebase and recommends the top one or two automations in each category: MCP servers, skills, hooks, subagents and slash commands. The plugin page says it is read only, so it recommends and never changes your files. Install it with `/plugin install claude-code-setup@claude-plugins-official`, then type "recommend automations for this project".

## How Do You Install a Claude Code Plugin?

Installing a Claude Code plugin takes three steps, and the last one is the one people skip.

1. **Open Claude Code in the project you want to improve.** Lines that start with a slash, like `/plugin`, are typed inside Claude Code. Lines that start with `claude` go in a normal terminal.
2. **Run the plugin's install command.** Some need a marketplace added first, then the install.
3. **Reload.** Start a new Claude Code session, or type `/reload-plugins` in the open one. The plugin isn't active until you do.

Read the repo before you install anything. As of December 2026, Anthropic's plugin directory warns that it does not control what files or servers a plugin includes.

## FAQ

### Are these Claude Code plugins really free?

Yes. All five are free and open on GitHub. Agent Reach also says it reads its supported sites with zero API fees.

### Does Ponytail make Claude Code less accurate?

The video says it cuts usage by over 50% without losing accuracy. The author's benchmark reports 98% of risky logic shipped with a test, against 68% without it, but that is the author's own result over 39 tasks.

### Why isn't my new plugin working?

Most of the time Claude Code hasn't reloaded. Start a new session or type /reload-plugins, then try again.

### Which plugin should a beginner install first?

Claude Code Setup, because it scans your project and recommends what else to add. It is read only, so it can't break anything.

## Start With One Plugin

Pick the plugin that matches your biggest problem, install it, and run it on a real project this week. If token costs hurt, start with Ponytail. If your app looks AI-made, start with Unslop. If you don't know where to start, run Claude Code Setup and let it tell you. My [first five Claude Code plugins post](https://blog.digicuratoragency.com/5-claude-code-plugins-install-right-now/) has more if you want a second round.

If you'd rather skip the manual work on the content side, Content Engine lets you paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads. **[Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Are these Claude Code plugins really free?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. All five are free and open on GitHub. Agent Reach also says it reads its supported sites with zero API fees." }
    },
    {
      "@type": "Question",
      "name": "Does Ponytail make Claude Code less accurate?",
      "acceptedAnswer": { "@type": "Answer", "text": "The video says it cuts usage by over 50% without losing accuracy. The author's benchmark reports 98% of risky logic shipped with a test, against 68% without it, but that is the author's own result over 39 tasks." }
    },
    {
      "@type": "Question",
      "name": "Why isn't my new plugin working?",
      "acceptedAnswer": { "@type": "Answer", "text": "Most of the time Claude Code hasn't reloaded. Start a new session or type /reload-plugins, then try again." }
    },
    {
      "@type": "Question",
      "name": "Which plugin should a beginner install first?",
      "acceptedAnswer": { "@type": "Answer", "text": "Claude Code Setup, because it scans your project and recommends what else to add. It is read only, so it can't break anything." }
    }
  ]
}
</script>
