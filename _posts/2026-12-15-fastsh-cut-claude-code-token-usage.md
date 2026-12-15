---
layout: post
title: "Fastsh: Cut Claude Code Token Usage in Half"
description: "Fastsh is a free, open source tool that keeps one terminal open so Claude Code can batch 10 to 15 commands, cutting token usage and API spend by about half."
author: ness
categories: [Claude Code, AI Automation]
tags: [cut claude code token usage, fastsh, claude code, mcp server, codex]
image: assets/images/fastsh-cut-claude-code-token-usage-header.jpg
featured: false
---

Fastsh is a free, open source tool that cuts Claude Code token usage by keeping one terminal open for the whole session, so the agent can send it 10 to 15 commands in one batch instead of starting a new shell for each one. In the project's own benchmark, Claude Code finished the same job in 21.3 seconds instead of 39.1, and the API bill for that task dropped from $0.43 to $0.22. It runs on Windows 10 and 11, and it also works with Codex and Antigravity.

---

## Get the Free Guide

The guide has the full install commands, the agent rule I paste into Claude Code and Codex, the prompts I run, and a fix table for when it misbehaves.

**[Get the free fastsh Setup Guide for Claude Code →](https://hub.digicuratoragency.com/freebie?kw=tokens)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/xLMIQxqSCOk"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## Why does Claude Code burn so many tokens on simple commands?

Claude Code spends tokens every time it sends a command and reads the result, and on Windows each of those commands starts a brand new terminal in the background. Tokens are the units an AI model uses to count what it reads and writes, so every extra round trip costs you.

The fastsh README names two problems. First, each tool call launches a fresh PowerShell or Git Bash process, which adds about 150 milliseconds before anything runs, every single time. Second, if a command leaves a background process holding its output open, the agent waits for the shell to time out, which takes 25 to 60 seconds.

The bigger cost is the back and forth. When Claude runs 11 commands one at a time, it replays the conversation on every turn. That replay is where the tokens go.

If token costs are your main worry, I also covered [four Claude Code plugins that cut token usage in half](https://blog.digicuratoragency.com/four-claude-code-plugins-cut-token-usage/) with a different approach.

## How does fastsh run 10 to 15 commands at once?

Fastsh is one program that stays open from the start, and Claude Code talks to it through an MCP server instead of opening a new shell per command. MCP (Model Context Protocol) is the standard way AI tools plug into outside programs.

It gives the agent three tools and nothing else:

1. **run** sends a single command.
2. **run_batch** sends 10 to 15 independent commands in one call. They run side by side and the results come back together.
3. **session** starts a long-running process like a dev server, then reads from it, writes to it or stops it.

On top of that, 59 common developer commands (`rg`, `fd`, `jq`, `sed`, `awk`, `diff` and more) run inside fastsh itself with a 64 MB memory cache, so no new process starts at all. When a web page is fetched, fastsh hands back a compact map under 8.8 KB instead of the whole page, and the agent asks for only the section it needs.

The README says most of the roughly 48% cost cut comes from `run_batch`, because fewer turns means less replaying of the conversation. This is the same idea behind [running Claude sub-agents in parallel](https://blog.digicuratoragency.com/claude-100-sub-agents-parallel-setup/): do the work side by side, then read it once.

## How much faster is Claude Code with fastsh?

In the repo's 22-check Windows 11 benchmark, Claude Code CLI ran almost twice as fast and spent about half as much. These are the project's own numbers as of December 2026, not mine:

| Agent | Wall time | Tool time | Calls | Cost |
|-------|-----------|-----------|-------|------|
| Claude Code CLI | 39.1 s to 21.3 s | 25.2 s to 0.75 s | 11 to 2 | $0.43 to $0.22 |
| Claude Desktop | 31.6 s to 18.9 s | 12.6 s to 0.72 s | 5 to 3 turns | 40% less wall time |
| Antigravity IDE | 61.5 s to 20.9 s | 38.0 s to 1.0 s | 12 to 1 batch | 4.1 KB inline payload |

Your own savings will depend on what you ask the agent to do. Tasks with lots of small checks, like searching a repo, counting files or reading logs, gain the most. After you install it, `fastsh doctor` benchmarks your own PC in about a second, and `fastsh ui` opens a local dashboard that shows time and money saved.

## How do you install fastsh?

You download one .exe from the GitHub releases page and let it set itself up for every AI tool it finds on your machine. Here are the steps from the README:

1. Go to the [fastsh GitHub repo](https://github.com/QwinkleTee/fastsh) and open Releases. Download `fastsh-windows-x86_64.exe` for Intel or AMD, or `fastsh-windows-arm64.exe` for Snapdragon.
2. Check the file against `SHA256SUMS.txt` with `Get-FileHash`.
3. Run `install --dry-run` to see what it would change without touching anything.
4. Run `install --with-rules`. This adds the MCP config, a rule that tells the agent to use fastsh and batch its commands, and a hook that stops it falling back to PowerShell.
5. Restart Claude Code, Codex or Antigravity, then run `fastsh doctor`.

It keeps `.fastsh.bak` backups of every config it edits, and `fastsh uninstall` removes it cleanly. As of December 2026 the latest release is v1.5.0 and the repo has over 2,300 stars.

## FAQ

### Is fastsh free?

Yes. Fastsh is free and open source under the MIT License, and its dashboard runs only on your own machine with no outbound telemetry.

### Does fastsh work on Mac?

As of December 2026, fastsh is built for Windows 10 and 11. The releases are Windows .exe files for Intel, AMD and ARM, and the README does not list a Mac or Linux build.

### Which AI tools does fastsh work with?

The README lists 23 clients, including Claude Code, Claude Desktop, Codex CLI, Antigravity, Cursor and Windsurf. The installer finds the ones on your machine and sets each of them up.

### How much does fastsh cut Claude Code token usage?

In the project's own 22-check benchmark, Claude Code CLI went from 11 tool calls to 2, and API spend for the task dropped from $0.43 to $0.22, about 48% less.

### How do I remove fastsh?

Run `fastsh uninstall`. It removes the MCP entries, the rules, the hooks and the Start Menu shortcut it added.

## Try it on your next session

To cut Claude Code token usage without changing how you prompt, install fastsh with the rules switched on and let the agent batch its own commands. Run `fastsh doctor` first so you have a before number to compare against.

If you also use Claude Code to edit your videos, FX Studio has 190+ effects and the Style Builder. You pick the look and Claude Code edits your video. It works on a raw take, an AI avatar or a faceless video.

**[See FX Studio →](https://builds.digicuratoragency.com/fx-studio/)**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is fastsh free?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. Fastsh is free and open source under the MIT License, and its dashboard runs only on your own machine with no outbound telemetry." }
    },
    {
      "@type": "Question",
      "name": "Does fastsh work on Mac?",
      "acceptedAnswer": { "@type": "Answer", "text": "As of December 2026, fastsh is built for Windows 10 and 11. The releases are Windows .exe files for Intel, AMD and ARM, and the README does not list a Mac or Linux build." }
    },
    {
      "@type": "Question",
      "name": "Which AI tools does fastsh work with?",
      "acceptedAnswer": { "@type": "Answer", "text": "The README lists 23 clients, including Claude Code, Claude Desktop, Codex CLI, Antigravity, Cursor and Windsurf. The installer finds the ones on your machine and sets each of them up." }
    },
    {
      "@type": "Question",
      "name": "How much does fastsh cut Claude Code token usage?",
      "acceptedAnswer": { "@type": "Answer", "text": "In the project's own 22-check benchmark, Claude Code CLI went from 11 tool calls to 2, and API spend for the task dropped from $0.43 to $0.22, about 48% less." }
    },
    {
      "@type": "Question",
      "name": "How do I remove fastsh?",
      "acceptedAnswer": { "@type": "Answer", "text": "Run fastsh uninstall. It removes the MCP entries, the rules, the hooks and the Start Menu shortcut it added." }
    }
  ]
}
</script>
