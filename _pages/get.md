---
layout: page
title: Get Your Free Guide
permalink: /get/
---

<div class="keyword-lookup-wrapper">

  <div class="keyword-lookup-hero">
    <p class="keyword-lookup-sub">Type the keyword from the video below</p>
    <form id="keywordForm" onsubmit="lookupKeyword(event)">
      <div class="keyword-input-row">
        <input
          type="text"
          id="keywordInput"
          class="keyword-input"
          placeholder="e.g. EDIT"
          autocomplete="off"
          autocorrect="off"
          autocapitalize="off"
          spellcheck="false"
        />
        <button type="submit" class="keyword-btn">Get It →</button>
      </div>
    </form>
  </div>

  <div id="keywordResults"></div>

</div>

<style>
.keyword-lookup-wrapper {
  max-width: 620px;
  margin: 2rem auto 3rem;
}
.keyword-lookup-hero {
  text-align: center;
  padding: 2.5rem 1.5rem 2rem;
  background: #f8fffe;
  border: 1px solid #d4f0e5;
  border-radius: 10px;
  margin-bottom: 1.5rem;
}
.keyword-lookup-sub {
  font-size: 1.05rem;
  color: #555;
  margin-bottom: 1.25rem;
}
.keyword-input-row {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  flex-wrap: wrap;
}
.keyword-input {
  flex: 1;
  min-width: 200px;
  max-width: 320px;
  padding: 0.6rem 1rem;
  font-size: 1.1rem;
  border: 2px solid #1a5d1a;
  border-radius: 6px;
  outline: none;
  letter-spacing: 0.04em;
  font-weight: 600;
  color: #222;
}
.keyword-input:focus {
  border-color: #123d12;
  box-shadow: 0 0 0 3px rgba(26,93,26,0.15);
}
.keyword-btn {
  padding: 0.6rem 1.4rem;
  background: #1a5d1a;
  color: #fff;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s;
  white-space: nowrap;
}
.keyword-btn:hover {
  background: #123d12;
}

/* Result cards */
.keyword-results-label {
  font-size: 0.85rem;
  color: #888;
  text-align: center;
  margin-bottom: 0.75rem;
}
.keyword-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.1rem 1.25rem;
  border: 1px solid #d4f0e5;
  border-left: 4px solid #1a5d1a;
  border-radius: 8px;
  margin-bottom: 0.75rem;
  background: #fff;
  flex-wrap: wrap;
}
.keyword-card-info {
  flex: 1;
  min-width: 200px;
}
.keyword-card-title {
  font-weight: 700;
  font-size: 1rem;
  color: #222;
  margin-bottom: 0.2rem;
}
.keyword-card-desc {
  font-size: 0.88rem;
  color: #666;
  margin: 0;
}
.keyword-card-btn {
  display: inline-block;
  padding: 0.5rem 1.1rem;
  background: #1a5d1a;
  color: #fff !important;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 700;
  text-decoration: none !important;
  white-space: nowrap;
  transition: background 0.2s;
}
.keyword-card-btn:hover {
  background: #123d12;
  color: #fff !important;
}
.keyword-card-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}
.keyword-card-post-link {
  font-size: 0.82rem;
  color: #1a5d1a !important;
  text-decoration: none !important;
  text-align: right;
  white-space: nowrap;
}
.keyword-card-post-link:hover {
  text-decoration: underline !important;
  color: #123d12 !important;
}

/* Not found */
.keyword-not-found {
  text-align: center;
  padding: 1.5rem;
  background: #fff8f8;
  border: 1px solid #f5c6c6;
  border-radius: 8px;
  color: #c0392b;
  font-size: 0.95rem;
}
.keyword-not-found strong {
  display: block;
  font-size: 1rem;
  margin-bottom: 0.25rem;
}
</style>

<script>
var GUIDES = {
  "gemini": [
    {
      title: "The Gemini Animated Video Guide",
      desc: "The four steps from the video: where to tap, the three free GitHub skills and how to add them, and the prompts to copy.",
      url: "https://hub.digicuratoragency.com/freebie?kw=gemini",
      post: "https://blog.digicuratoragency.com/make-animated-videos-free-gemini/"
    }
  ],
  "2027": [
    {
      title: "Your 2027 Profile Video in Google Flow",
      desc: "Every prompt from my video, in order, with the settings and what each step costs.",
      url: "https://hub.digicuratoragency.com/freebie?kw=2027",
      post: "https://blog.digicuratoragency.com/google-flow-2027-profile-video/"
    }
  ],
  "cancel": [
    {
      title: "Replica Setup Guide: Rebuild the App You Pay For",
      desc: "How to install the 11 free Replica skills for Claude and rebuild an app you pay for every month, from recon to deploy.",
      url: "https://hub.digicuratoragency.com/freebie?kw=cancel"
    }
  ],
  "courses": [
    {
      title: "AI Courses Starter Guide",
      desc: "The three free AI academies from Anthropic, OpenAI and xAI, the order to take them in, and the prompts I use to make each lesson stick.",
      url: "https://hub.digicuratoragency.com/freebie?kw=courses"
    }
  ],
  "tokens": [
    {
      title: "The fastsh Setup Guide for Claude Code",
      desc: "How to install fastsh on Windows, connect it to Claude Code, Codex or Antigravity, and get your agent batching commands so it spends fewer tokens.",
      url: "https://hub.digicuratoragency.com/freebie?kw=tokens",
      post: "https://blog.digicuratoragency.com/fastsh-cut-claude-code-token-usage/"
    }
  ],
  "replicate": [
    {
      title: "The 3D Style Replicator Guide",
      desc: "The two prompts I use to copy a viral 3D video style in Antigravity on a free Gemini model, plus the setup and the fixes.",
      url: "https://hub.digicuratoragency.com/freebie?kw=replicate",
      post: "https://blog.digicuratoragency.com/viral-3d-videos-free-ai-no-blender/"
    }
  ],
  "finder": [
    {
      title: "The Find Skills Install Guide",
      desc: "Install the free Claude skill that searches the skills directory for your task, vets the results and installs the best match.",
      url: "https://hub.digicuratoragency.com/freebie?kw=finder",
      post: "https://blog.digicuratoragency.com/find-skills-claude-skill-700000-skills/"
    }
  ],
  "layers": [
    {
      title: "Nano Banana 3 Layered Editing Guide",
      desc: "Copy-paste prompts and setup steps for editing one object or one layer at a time with Google's Nano Banana 3.",
      url: "https://hub.digicuratoragency.com/freebie?kw=layers",
      post: "https://blog.digicuratoragency.com/nano-banana-3-layered-image-editing/"
    }
  ],
  "scenes": [
    {
      title: "12 Free Claude Skills for 3D Scenes",
      desc: "All 12 skill links I used to build animated 3D scenes on my laptop, with setup steps for three of them and the prompts I start with.",
      url: "https://hub.digicuratoragency.com/freebie?kw=scenes",
      post: "https://blog.digicuratoragency.com/12-free-claude-skills-3d-animation/"
    }
  ],
  "leads": [
    {
      title: "The Sellbird Setup Guide",
      desc: "Install Sellbird, train it on your offer and run your first cold email campaign on your Claude plan, with every email waiting for your OK.",
      url: "https://hub.digicuratoragency.com/freebie?kw=leads",
      post: "https://blog.digicuratoragency.com/sellbird-free-claude-agent-lead-generation/"
    }
  ],
  "toolkit": [
    {
      title: "5 Free Claude Code Plugins, Explained",
      desc: "What each of the five plugins from the video does, the exact install command, and the first thing to try with it.",
      url: "https://hub.digicuratoragency.com/freebie?kw=toolkit",
      post: "https://blog.digicuratoragency.com/free-claude-code-plugins-github-ponytail-unslop/"
    }
  ],
  "footage": [
    {
      title: "Free Reel Effects for Claude Code",
      desc: "How to install my 25 free reel effects, add them to a video you already have, and fix the usual problems.",
      url: "https://hub.digicuratoragency.com/freebie?kw=footage",
      post: "https://blog.digicuratoragency.com/edit-videos-with-claude-code-fx-studio/"
    }
  ],
  "rerun": [
    {
      title: "The Trial Reel Rerun Guide",
      desc: "How I pick the reels worth rerunning, make new versions of them and post them as Instagram trial reels to people who don't follow me.",
      url: "https://hub.digicuratoragency.com/freebie?kw=rerun",
      post: "https://blog.digicuratoragency.com/instagram-trial-reels-rerun-best-reels/"
    }
  ],
  "replace": [
    {
      title: "The Claude Replacement Check",
      desc: "The plan, limits and test prompts for Claude Meetings, Whiteboards, Sheets and Data, so you know what to cancel before your next renewal.",
      url: "https://hub.digicuratoragency.com/freebie?kw=replace",
      post: "https://blog.digicuratoragency.com/claude-meetings-whiteboards-sheets-data/"
    }
  ],
  "autopilot": [
    {
      title: "The Content Engine Autopilot Guide",
      desc: "How Content Engine turns one video, reel, article or idea into a posted short, and what to prepare before your first run.",
      url: "https://hub.digicuratoragency.com/freebie?kw=autopilot",
      post: "https://blog.digicuratoragency.com/content-engine-chrome-extension-claude-autopilot/"
    }
  ],
  "remake": [
    {
      title: "Reverse Engineer Any Video Guide",
      desc: "How to break any video down shot by shot with rea-video, plan the remake, and fix the errors you will hit on the way.",
      url: "https://hub.digicuratoragency.com/freebie?kw=remake",
      post: "https://blog.digicuratoragency.com/reverse-engineer-any-video-rea-video/"
    }
  ],
  "vault": [
    {
      title: "The AI Video Repo Vault",
      desc: "Five free GitHub repos that turn Claude Code into a motion designer, with the install steps and the prompts I run.",
      url: "https://hub.digicuratoragency.com/freebie?kw=vault",
      post: "https://blog.digicuratoragency.com/free-github-repos-fix-ai-video-slop/"
    }
  ],
  "breakdown": [
    {
      title: "Reel Breakdown Playbook",
      desc: "Turn any viral reel into frames, cut times and a scene map you can rebuild on, all on your own machine.",
      url: "https://hub.digicuratoragency.com/freebie?kw=breakdown",
      post: "https://blog.digicuratoragency.com/copy-a-viral-reel-structure-first/"
    }
  ],
  "recast": [
    {
      title: "Reel Breakdown Skill Guide",
      desc: "Install the free recast skill and turn any viral reel into a reusable style prompt, all on your own machine.",
      url: "https://hub.digicuratoragency.com/freebie?kw=recast",
      post: "https://blog.digicuratoragency.com/remake-any-viral-reel-claude-skill/"
    }
  ],
  "frontend": [
    {
      title: "The Frontend Design Skills Pack",
      desc: "The five Claude Code skills I use to take AI slop out of a front end, with every install command and the prompts I run them with.",
      url: "https://hub.digicuratoragency.com/freebie?kw=frontend",
      post: "https://blog.digicuratoragency.com/5-claude-code-frontend-design-skills/"
    }
  ],
  "styles": [
    {
      title: "The 10 AI Art Styles Prompt Set",
      desc: "Ten copy-paste style prompts that turn one scene into ten different looking reels, plus the walkthrough for animating them to your own voice.",
      url: "https://hub.digicuratoragency.com/freebie?kw=styles",
      post: "https://blog.digicuratoragency.com/10-ai-art-styles-one-prompt-set-claude/"
    }
  ],
  "navigate": [
    {
      title: "Agent Browser Setup Guide",
      desc: "Install Vercel's Agent Browser and wire it into Claude Code or Codex so your agent drives a real browser with element refs instead of screenshots.",
      url: "https://hub.digicuratoragency.com/freebie?kw=navigate",
      post: "https://blog.digicuratoragency.com/vercel-agent-browser-coding-agent-control-browser/"
    }
  ],
  "taste": [
    {
      title: "Claude Video Editing Prompt Pack",
      desc: "The three prompts that turn a folder on your laptop into a video editor Claude Code can run.",
      url: "https://hub.digicuratoragency.com/freebie?kw=taste",
      post: "https://blog.digicuratoragency.com/claude-code-video-editing-three-prompts/"
    }
  ],
  "repo": [
    {
      title: "25 Video Effect Templates: Build Your Own Library With Claude Code",
      desc: "A walkthrough for turning any reel effect you spot into reusable code you can drop into your next video, the way I built mine.",
      url: "https://hub.digicuratoragency.com/freebie?kw=repo",
      post: "https://blog.digicuratoragency.com/claude-video-effect-templates/"
    }
  ],
  "animate": [
    {
      title: "Animated Explainer Videos in Claude Code",
      desc: "Install the 99-style film skill, run your first film, and build a style around your own brand.",
      url: "https://hub.digicuratoragency.com/freebie?kw=animate",
      post: "https://blog.digicuratoragency.com/animated-explainer-videos-free-claude-code/"
    }
  ],
  "film": [
    {
      title: "Animated Explainer Videos in Claude Code",
      desc: "Install the 99-style film skill, run your first film, and build a style around your own brand.",
      url: "https://hub.digicuratoragency.com/freebie?kw=film",
      post: "https://blog.digicuratoragency.com/animated-explainer-videos-free-claude-code/"
    }
  ],
  "reels": [
    {
      title: "Animated Reels with Claude",
      desc: "How to get Claude to write a full animated reel in code from one idea, with the prompt, the setup steps and the fixes for when a render goes wrong.",
      url: "https://hub.digicuratoragency.com/freebie?kw=reels",
      post: "https://blog.digicuratoragency.com/claude-skill-unlimited-animated-reels/"
    }
  ],
  "editor": [
    {
      title: "Claude Code Video Editing Setup",
      desc: "The folder, the tool install and the brand sheet that let Claude Code edit in your style, with every prompt to copy.",
      url: "https://hub.digicuratoragency.com/freebie?kw=editor",
      post: "https://blog.digicuratoragency.com/claude-code-video-editing-setup/"
    }
  ],
  "team": [
    {
      title: "The AI Team Setup Guide",
      desc: "How to build an idea-scouting agent and a brand email agent that hand work to each other, with the prompts to copy.",
      url: "https://hub.digicuratoragency.com/freebie?kw=team",
      post: "https://blog.digicuratoragency.com/ai-agents-never-create-alone/"
    }
  ],
  "sfx": [
    {
      title: "The Claude Sound Effects Stack",
      desc: "The three free tools that put real sound effects on a Claude edit, with the install commands and the prompts I run on a finished render.",
      url: "https://hub.digicuratoragency.com/freebie?kw=sfx",
      post: "https://blog.digicuratoragency.com/claude-sound-effects-3-free-tools/"
    }
  ],
  "decode": [
    {
      title: "The REA Setup Playbook",
      desc: "The full install, the exact commands, and the fix table for Reverse Engineer Anything, the open-source MCP server that lets your AI agent study any app feature and rebuild it.",
      url: "https://hub.digicuratoragency.com/freebie?kw=decode",
      post: "https://blog.digicuratoragency.com/reverse-engineer-anything-ai-agent-tool/"
    }
  ],
  "outreach": [
    {
      title: "The Harvey Outreach Setup",
      desc: "How to install the open-source Harvey sales agent, train it on your own offer, and run a safe first cold email batch on your Claude Code subscription.",
      url: "https://hub.digicuratoragency.com/freebie?kw=outreach",
      post: "https://blog.digicuratoragency.com/harvey-open-source-sales-agent-claude-code/"
    }
  ],
  "gpt": [
    {
      title: "The ChatGPT Book Commands Playbook",
      desc: "100 ChatGPT codes to study any book, plus the four commands from the video: mind map, sketchnotes, flashcards and a comic page.",
      url: "https://hub.digicuratoragency.com/freebie?kw=gpt",
      post: "https://blog.digicuratoragency.com/chatgpt-commands-book-mind-map/"
    }
  ],
  "audit": [
    {
      title: "Cloudflare Security Audit Playbook",
      desc: "Install Cloudflare's free security audit skill in Claude Code or Codex, run your first audit, and understand the report it writes.",
      url: "https://hub.digicuratoragency.com/freebie?kw=audit",
      post: "https://blog.digicuratoragency.com/cloudflare-security-audit-skill-free/"
    }
  ],
  "finance": [
    {
      title: "The Faceless Channel System",
      desc: "The five-stage AI pipeline behind a finance channel reportedly making $58K a month, with the full prompts for each stage.",
      url: "https://hub.digicuratoragency.com/freebie?kw=finance",
      post: "https://blog.digicuratoragency.com/faceless-finance-channel-ai-system/"
    },
    {
      title: "3 Claude Finance Agents, Set Up Right",
      desc: "The exact install steps and commands for the Market Researcher, Model Builder, and Earnings Reviewer agents from Anthropic's financial-services repo.",
      url: "https://hub.digicuratoragency.com/freebie?kw=finance",
      post: "https://blog.digicuratoragency.com/claude-finance-agents-stock-research/"
    }
  ],
  "ltx": [
    {
      title: "LTX-2.5 Local Video Generator",
      desc: "Install the open-source LTX-2.5 video model on your own machine and generate multishot clips for free.",
      url: "https://hub.digicuratoragency.com/freebie?kw=ltx",
      post: "https://blog.digicuratoragency.com/ltx-2-5-free-local-ai-video-model/"
    }
  ],
  "free": [
    {
      title: "The Free LLM API Playbook",
      desc: "The 16 permanent free providers, the gateway that connects them to Claude Code, and the exact settings that keep a session alive when your limit hits.",
      url: "https://hub.digicuratoragency.com/freebie?kw=free",
      post: "https://blog.digicuratoragency.com/free-llm-apis-claude-code-no-usage-limits/"
    }
  ],
  "jev": [
    {
      title: "Jev + Claude Router Playbook",
      desc: "Set up the two-model router that sends cheap decisions to Jev and only the hard cases to Claude.",
      url: "https://hub.digicuratoragency.com/freebie?kw=jev",
      post: "https://blog.digicuratoragency.com/jev-cut-ai-token-costs-70-percent/"
    }
  ],
  "agents": [
    {
      title: "The 100 Sub-Agent Setup for Claude Code",
      desc: "Fan one task across a hundred Claude sub-agents, score every result, and stop re-prompting.",
      url: "https://hub.digicuratoragency.com/freebie?kw=agents",
      post: "https://blog.digicuratoragency.com/claude-100-sub-agents-parallel-setup/"
    },
    {
      title: "The AI Agent Breakdown: LLM Brain vs. Harness System",
      desc: "A real walkthrough of the two parts inside every AI agent and how to read your own setup like an engineer.",
      url: "https://hub.digicuratoragency.com/freebie?kw=agents",
      post: "https://blog.digicuratoragency.com/ai-agents-llm-brain-harness-system/"
    }
  ],
  "site": [
    {
      title: "Website-First Outreach Setup",
      desc: "Set up the Claude skill that finds local businesses with dated websites, builds each one a replacement, and delivers it through their own contact form.",
      url: "https://hub.digicuratoragency.com/freebie?kw=site",
      post: "https://blog.digicuratoragency.com/local-business-outreach-claude-website/"
    }
  ],
  "opus": [
    {
      title: "500+ Opus 5.5 Video Prompts: The Free Library Guide",
      desc: "How to find, copy, and render a working Claude Opus 5.5 video prompt from a free 500+ prompt library instead of starting from a blank page.",
      url: "https://hub.digicuratoragency.com/freebie?kw=opus",
      post: "https://blog.digicuratoragency.com/opus-5-5-viral-video-prompts-library/"
    },
    {
      title: "The Opus 5.5 Prompt Fix Guide",
      desc: "The four prompt habits Claude Opus 5.5 quietly broke, and the exact lines to fix them, word for word.",
      url: "https://hub.digicuratoragency.com/freebie?kw=opus",
      post: "https://blog.digicuratoragency.com/claude-opus-5-5-prompt-changes/"
    }
  ],
  "agent": [
    {
      title: "Instagram Agent Skill Setup Playbook",
      desc: "The full walkthrough for installing the 16-skill Claude Instagram Agent Skill, filling in your voice profile, and running the two skills that need API keys.",
      url: "https://hub.digicuratoragency.com/freebie?kw=agent",
      post: "https://blog.digicuratoragency.com/claude-instagram-agent-skill/"
    },
    {
      title: "The YouTube Agent Skill Setup Playbook",
      desc: "How I install all 12 skills, fill in the voice profile every one of them reads, and run the first six commands.",
      url: "https://hub.digicuratoragency.com/freebie?kw=agent",
      post: "https://blog.digicuratoragency.com/claude-youtube-agent-skill/"
    }
  ],
  "jarvis": [
    {
      title: "Build Your Own JARVIS Voice Assistant",
      desc: "The full setup for a free, open source voice assistant that runs on your Claude Code subscription, no API keys required.",
      url: "https://hub.digicuratoragency.com/freebie?kw=jarvis",
      post: "https://blog.digicuratoragency.com/jarvis-voice-assistant-claude-code/"
    }
  ],
  "linkedin": [
    {
      title: "Claude LinkedIn Agent Skill Setup Guide",
      desc: "Install 11 free Claude skills that draft your LinkedIn posts, comments, and replies, then run a local humanizer that scores your draft against five AI detection checks.",
      url: "https://hub.digicuratoragency.com/freebie?kw=linkedin",
      post: "https://blog.digicuratoragency.com/claude-linkedin-agent-skill/"
    }
  ],
  "avatar": [
    {
      title: "The Niche Account Growth Playbook",
      desc: "The three-step Claude Code research system I run before I write a single post for a niche service account.",
      url: "https://hub.digicuratoragency.com/freebie?kw=avatar",
      post: "https://blog.digicuratoragency.com/grow-niche-account-100k-ai/"
    }
  ],
  "scraper": [
    {
      title: "Google Maps Scraper Kit: The Full Setup Guide",
      desc: "Run a free, open-source Google Maps scraper on your own computer and let Claude Code pull local leads for you, no subscription, no data cap.",
      url: "https://hub.digicuratoragency.com/freebie?kw=scraper",
      post: "https://blog.digicuratoragency.com/google-maps-scraper-kit-claude-code/"
    }
  ],
  "orca": [
    {
      title: "The Orca Setup Guide",
      desc: "How to install Orca and run every Claude Code and Codex subscription you own from one workspace.",
      url: "https://hub.digicuratoragency.com/freebie?kw=orca",
      post: "https://blog.digicuratoragency.com/orca-free-ai-agent-manager-claude-codex/"
    }
  ],
  "engage": [
    {
      title: "The Engagement Rate Playbook",
      desc: "A step-by-step system for spotting your best-performing posts and turning that pattern into a repeatable content system with Claude Code.",
      url: "https://hub.digicuratoragency.com/freebie?kw=engage",
      post: "https://blog.digicuratoragency.com/engagement-rate-ai-content-playbook/"
    }
  ],
  "plugins": [
    {
      title: "5 Claude Code Plugins You Need to Install Right Now",
      desc: "The exact install commands and config for Claude Code Setup, OmniRoute, Find Skills, Strix, and Agent Reach, so you can set them up in one sitting.",
      url: "https://hub.digicuratoragency.com/freebie?kw=plugins",
      post: "https://blog.digicuratoragency.com/5-claude-code-plugins-install-right-now/"
    },
    {
      title: "4 Free Claude Plugins Setup Guide",
      desc: "Install Impeccable, 21st MCP, Humanizer, and Claude Code Setup in Claude Code or Codex, with the commands I run and a fix table for the first-run errors.",
      url: "https://hub.digicuratoragency.com/freebie?kw=plugins",
      post: "https://blog.digicuratoragency.com/four-free-claude-plugins-fix-generic-ai-output/"
    },
    {
      title: "Four Claude Code Plugins Guide",
      desc: "Install Ponytail, OmniRoute, Graphify, and Agent Skills and cut your Claude Code token usage, with every command and config file.",
      url: "https://hub.digicuratoragency.com/freebie?kw=plugins",
      post: "https://blog.digicuratoragency.com/four-claude-code-plugins-cut-token-usage/"
    }
  ],
  "batch": [
    {
      title: "The Batch Talking Head System",
      desc: "The four-stage setup for making ten AI talking head videos in one sitting, without a camera.",
      url: "https://hub.digicuratoragency.com/freebie?kw=batch",
      post: "https://blog.digicuratoragency.com/batch-ai-talking-head-videos/"
    }
  ],
  "montage": [
    {
      title: "Open Montage Setup Guide",
      desc: "Install the free AI video pipeline, run your first render with zero API keys, and fix the common errors.",
      url: "https://hub.digicuratoragency.com/freebie?kw=montage",
      post: "https://blog.digicuratoragency.com/open-montage-free-ai-video-tool/"
    }
  ],
  "mcp": [
    {
      title: "The 4 MCPs That Finish a Claude Code or Codex Build",
      desc: "How context.dev, Chrome DevTools MCP, Supabase MCP, and Vercel MCP take a build from a chat prompt to a live, tested app.",
      url: "https://hub.digicuratoragency.com/freebie?kw=mcp",
      post: "https://blog.digicuratoragency.com/4-mcps-claude-codex-build-workflow/"
    },
    {
      title: "4 MCPs Setup Guide for Claude Code",
      desc: "The exact commands, API keys, and fixes to install Perplexity, Firecrawl, Playwright, and Context7.",
      url: "https://hub.digicuratoragency.com/freebie?kw=mcp",
      post: "https://blog.digicuratoragency.com/4-mcps-make-claude-useful/"
    }
  ],
  "blocks": [
    {
      title: "47 Blocks to Ship a Real App with AI",
      desc: "The building blocks vibe coders skip. 28-page PDF.",
      url: "https://hub.digicuratoragency.com/freebie?kw=blocks"
    }
  ],
  "graph": [
    {
      title: "The Graphify Setup Guide",
      desc: "Install Graphify, map your project once, and stop Claude Code from burning usage relearning your codebase every session.",
      url: "https://hub.digicuratoragency.com/freebie?kw=graph",
      post: "https://blog.digicuratoragency.com/graphify-claude-code-project-map/"
    }
  ],
  "markitdown": [
    {
      title: "The Markitdown Setup Guide",
      desc: "Cut your Claude PDF token bill in half with Microsoft's free markdown converter",
      url: "https://hub.digicuratoragency.com/freebie?kw=markitdown",
      post: "https://blog.digicuratoragency.com/markitdown-claude-pdf-tokens/"
    }
  ],
  "rank": [
    {
      title: "The Claude SEO + AI Search Playbook",
      desc: "Audit your site, score your AI search readiness, and fix what's holding you back, free",
      url: "https://hub.digicuratoragency.com/freebie?kw=rank",
      post: "https://blog.digicuratoragency.com/free-claude-seo-skill-ai-search-ranking/"
    }
  ],
  "gate": [
    {
      title: "The AI Video Approval Gate Playbook",
      desc: "A Step-by-Step Guide to Stop Wasting Money on AI Video",
      url: "https://hub.digicuratoragency.com/freebie?kw=gate",
      post: "https://blog.digicuratoragency.com/why-creators-waste-money-ai-video/"
    }
  ],
  "stack": [
    {
      title: "The Open Source Swap Stack",
      desc: "Four free GitHub projects that replace Higgsfield, ElevenLabs, Semrush and Notion, with the install commands and the setup prompts.",
      url: "https://hub.digicuratoragency.com/freebie?kw=stack",
      post: "https://blog.digicuratoragency.com/free-github-alternatives-paid-apps/"
    },
    {
      title: "The G-Stack Playbook",
      desc: "Set Up a 23-Tool Claude Code Ops Team Like Garry Tan's",
      url: "https://hub.digicuratoragency.com/freebie?kw=stack",
      post: "https://blog.digicuratoragency.com/garry-tan-claude-code-g-stack/"
    }
  ],
  "motion": [
    {
      title: "The Motion Playbook",
      desc: "4 Claude Code Skills for Remotion Motion Graphics That Don't Look Like Slop",
      url: "https://hub.digicuratoragency.com/freebie?kw=motion",
      post: "https://blog.digicuratoragency.com/ai-motion-graphics-skills-remotion-claude-code/"
    }
  ],
  "scrape": [
    {
      title: "The Agent Reach Setup Guide",
      desc: "Install the free, open-source CLI that gives Claude Code or Codex real access to LinkedIn, YouTube, Reddit, X and any web page, with no scraping subscription.",
      url: "https://hub.digicuratoragency.com/freebie?kw=scrape",
      post: "https://blog.digicuratoragency.com/agent-reach-free-ai-web-scraping-claude/"
    },
    {
      title: "The Claude Lead Scraper Playbook",
      desc: "Install ScrapeGraphAI in Claude Code and scrape free leads into a spreadsheet on autopilot",
      url: "https://hub.digicuratoragency.com/freebie?kw=scrape",
      post: "https://blog.digicuratoragency.com/scrape-free-leads-claude-scrapegraphai/"
    }
  ],
  "tbc": [
    {
      title: "The One-Link Shorts System",
      desc: "Turn one link into a finished, captioned short without re-recording a single take",
      url: "https://hub.digicuratoragency.com/freebie?kw=tbc",
      post: "https://blog.digicuratoragency.com/one-link-short-form-video-studio/"
    }
  ],
  "education": [
    {
      title: "Course Platform Playbook",
      desc: "Your 3-Phase Guide to Owning Your Course Business (Not Renting Skool)",
      url: "https://hub.digicuratoragency.com/freebie?kw=education",
      post: "https://blog.digicuratoragency.com/replace-skool-own-ai-course-platform/"
    }
  ],
  "generate": [
    {
      title: "The Pay-As-You-Go AI Image Playbook",
      desc: "Cut AI image costs from 34 cents to 5 cents per generation with Claude Code",
      url: "https://hub.digicuratoragency.com/freebie?kw=generate",
      post: "https://blog.digicuratoragency.com/pay-as-you-go-ai-image-tools-claude-code/"
    }
  ],
  "meta": [
    {
      title: "The Meta Ads AI Playbook",
      desc: "Your 3-Phase Guide to Running Meta Ads With Claude Code",
      url: "https://hub.digicuratoragency.com/freebie?kw=meta",
      post: "https://blog.digicuratoragency.com/run-meta-ads-with-claude-code/"
    }
  ],
  "local": [
    {
      title: "The Local Client Outreach Playbook",
      desc: "Your 4-Prompt System to Land Local Business Clients Fast",
      url: "https://hub.digicuratoragency.com/freebie?kw=local",
      post: "https://blog.digicuratoragency.com/get-local-business-clients-ai/"
    }
  ],
  "voice": [
    {
      title: "The VibeVoice Setup Playbook",
      desc: "Clone Your Voice and Generate AI Audio for Free with Microsoft VibeVoice",
      url: "https://hub.digicuratoragency.com/freebie?kw=voice",
      post: "https://blog.digicuratoragency.com/microsoft-vibevoice-free-voice-cloning-ai/"
    }
  ],
  "skills": [
    {
      title: "Claude Skill Packs Setup Guide",
      desc: "Every download link for the five free Claude skill packs, the install commands, and the prompt that makes them write like your business instead of a generic one.",
      url: "https://hub.digicuratoragency.com/freebie?kw=skills",
      post: "https://blog.digicuratoragency.com/claude-skill-packs-every-department/"
    },
    {
      title: "The Free Claude Skills Directory",
      desc: "Every skill pack, repo, and customization tip for Marketing, Social, Design, Finance & Legal",
      url: "https://hub.digicuratoragency.com/freebie?kw=skills",
      post: "https://blog.digicuratoragency.com/free-claude-skills-by-department/"
    }
  ],
  "vox": [
    {
      title: "The Vox Animation Playbook",
      desc: "The Complete 10-State Engine for Free Documentary Paper-Collage Videos",
      url: "https://hub.digicuratoragency.com/freebie?kw=vox",
      post: "https://blog.digicuratoragency.com/vox-style-animations-free-ai/"
    }
  ],
  "hyperframes": [
    {
      title: "The HyperFrames Playbook",
      desc: "Your Free Guide to Building Animated Explainer Videos Inside Claude",
      url: "https://hub.digicuratoragency.com/freebie?kw=hyperframes",
      post: "https://blog.digicuratoragency.com/hyperframes-free-animated-explainer-videos-claude/"
    }
  ],
  "design": [
    {
      title: "5 Free Tools That Turn Claude Into an AI Designer",
      desc: "The install commands, setup steps, and first test for Taste, Impeccable, Playwright CLI, Awesome Design Skills, and img2threejs.",
      url: "https://hub.digicuratoragency.com/freebie?kw=design",
      post: "https://blog.digicuratoragency.com/5-free-tools-claude-ai-designer/"
    },
    {
      title: "The AI Design System File Playbook",
      desc: "Save one DESIGN.md file as a skill so Claude and ChatGPT build every site with your typography, spacing, and colors already loaded.",
      url: "https://hub.digicuratoragency.com/freebie?kw=design",
      post: "https://blog.digicuratoragency.com/ai-design-system-file/"
    },
    {
      title: "The AI App Design Playbook",
      desc: "Your System for Turning a Generic AI App Into One Users Open Daily",
      url: "https://hub.digicuratoragency.com/freebie?kw=design",
      post: "https://blog.digicuratoragency.com/ai-app-design-conversion-system/"
    }
  ],
  "recycle": [
    {
      title: "Free Claude Skills for Your Content: Setup Guide",
      desc: "Install my free Claude skills for Reel scripts, carousels, captions, profile and comment replies, and turn one video into a week of posts.",
      url: "https://hub.digicuratoragency.com/freebie?kw=recycle",
      post: "https://blog.digicuratoragency.com/5-claude-skills-social-media-content-team/"
    }
  ],
  "repurpose": [
    {
      title: "The Repurpose System Playbook",
      desc: "How one source video becomes a short, an SEO blog post, and a lead magnet, and how to run the pipeline yourself.",
      url: "https://hub.digicuratoragency.com/freebie?kw=repurpose",
      post: "https://blog.digicuratoragency.com/repurpose-one-video-three-assets/"
    },
    {
      title: "The Content Repurposing Playbook",
      desc: "Turn One Video Into a Video, Blog Post, and Lead Magnet in Minutes",
      url: "https://hub.digicuratoragency.com/freebie?kw=repurpose",
      post: "https://blog.digicuratoragency.com/repurpose-content-automatically-video-blog-freebie/"
    }
  ],
  "director": [
    {
      title: "The Vibe Directing Playbook",
      desc: "Your Step-by-Step Guide to Building Full AI Films From One Sentence",
      url: "https://hub.digicuratoragency.com/freebie?kw=director",
      post: "https://blog.digicuratoragency.com/vibe-directing-openart-director-ai-video/"
    }
  ],
  "apps": [
    {
      title: "The Niche App Playbook",
      desc: "Your 3-Phase Guide to Turning a Free Tool's Gap Into a Focused App People Pay For",
      url: "https://hub.digicuratoragency.com/freebie?kw=apps",
      post: "https://blog.digicuratoragency.com/simple-niche-apps-40k-month/"
    }
  ],
  "builder": [
    {
      title: "The Full-App Builder Playbook",
      desc: "The 4-step system to build a deployable app with Claude Code \u2014 auth, payments and dashboard, no developers needed.",
      url: "https://hub.digicuratoragency.com/freebie?kw=builder",
      post: "https://blog.digicuratoragency.com/build-full-app-claude-code/"
    }
  ],
  "app": [
    {
      title: "The Zero-Code App Launch Playbook",
      desc: "Your 5-step playbook to go from idea to a live app in hours with Claude Code and Railway \u2014 no dev team, no code.",
      url: "https://hub.digicuratoragency.com/freebie?kw=app",
      post: "https://blog.digicuratoragency.com/claude-code-railway-live-app/"
    },
    {
      title: "The Reverse-Engineer Playbook",
      desc: "Turn a proven app's bad reviews into your build plan \u2014 worked on a real meal tracker",
      url: "https://hub.digicuratoragency.com/freebie?kw=app",
      post: "https://blog.digicuratoragency.com/reverse-engineer-app-claude-code/"
    }
  ],
  "receipt": [
    {
      title: "The Boring App Build Playbook",
      desc: "The screenshot prompt that makes Claude Code reverse-engineer a proven App Store app, the PRD it returns, and the phased build prompt — worked through on a $80K/month receipt tracker.",
      url: "https://hub.digicuratoragency.com/freebie?kw=receipt",
      post: "https://blog.digicuratoragency.com/boring-apps-receipt-tracker-claude-code/"
    }
  ],
  "prompts": [
    {
      title: "prompts.chat MCP Setup Guide",
      desc: "Connect the 10,000-prompt open-source library to Claude Code so your agent finds the right prompt instead of you.",
      url: "https://hub.digicuratoragency.com/freebie?kw=prompts",
      post: "https://blog.digicuratoragency.com/prompts-chat-free-prompt-library-claude-code-mcp/"
    },
    {
      title: "How to Actually Prompt Fable 5",
      desc: "Anthropic's field guide to Fable 5 — effort levels, the verification prompt that stops it faking progress, and the memory + sub-agent setups that make it reliable on long runs.",
      url: "https://guides.digicuratoragency.com/guides/fable-5-prompting-guide",
      post: "https://blog.digicuratoragency.com/fable-5-prompting-guide/"
    }
  ],
  "prompt": [
    {
      title: "The Prompt Master Setup Playbook",
      desc: "Your 1-minute guide to installing the free Claude skill that stops wasted messages",
      url: "https://hub.digicuratoragency.com/freebie?kw=prompt",
      post: "https://blog.digicuratoragency.com/prompt-master-claude-skill/"
    },
    {
      title: "How to Actually Prompt Fable 5",
      desc: "Anthropic's field guide to Fable 5 — effort levels, the verification prompt that stops it faking progress, and the memory + sub-agent setups that make it reliable on long runs.",
      url: "https://guides.digicuratoragency.com/guides/fable-5-prompting-guide",
      post: "https://blog.digicuratoragency.com/fable-5-prompting-guide/"
    }
  ],
  "niche": [
    {
      title: "The Trending Niche Finder",
      desc: "The exact Claude Code research prompt and 5-signal scoring framework to find trending, low-competition content niches in minutes — no guessing.",
      url: "https://guides.digicuratoragency.com/guides/ai-find-trending-content-niches",
      post: "https://blog.digicuratoragency.com/ai-find-trending-content-niches/"
    }
  ],
  "spy": [
    {
      title: "The Trending Niche Finder",
      desc: "The exact Claude Code research prompt and 5-signal scoring framework to find trending, low-competition content niches in minutes — no guessing.",
      url: "https://guides.digicuratoragency.com/guides/ai-find-trending-content-niches",
      post: "https://blog.digicuratoragency.com/ai-find-trending-content-niches/"
    }
  ],
  "fable": [
    {
      title: "The Same-Prompt Model Test Kit",
      desc: "The brief template, the six-point scoring sheet and the setup for running one video prompt through two Claude models.",
      url: "https://hub.digicuratoragency.com/freebie?kw=fable",
      post: "https://blog.digicuratoragency.com/claude-fable-5-2-vs-opus-5-5-video/"
    },
    {
      title: "The Claude Fable 5.1 System Prompt Study Guide",
      desc: "Clone the leaked 8,000-line Anthropic prompt, read it in Claude Code without blowing your context, and pull out the tool rules for your own skills.",
      url: "https://hub.digicuratoragency.com/freebie?kw=fable",
      post: "https://blog.digicuratoragency.com/claude-fable-5-1-system-prompt-leak/"
    },
    {
      title: "Claude Fable 5.1 Workflow Breakdown",
      desc: "How to actually run long, unattended Claude Code sessions now that the model holds focus and costs less to do it.",
      url: "https://hub.digicuratoragency.com/freebie?kw=fable",
      post: "https://blog.digicuratoragency.com/claude-fable-5-1-cheaper-at-scale/"
    },
    {
      title: "Fable vs Opus: The 4 App-Build Test Prompts",
      desc: "The exact 4 prompts used to test Claude Fable 5 against Opus — one per app (quiz app, booking app, landing page, simulation game) so you can run the same head-to-head yourself.",
      url: "https://guides.digicuratoragency.com/guides/claude-fable-vs-opus",
      post: "https://blog.digicuratoragency.com/claude-fable-vs-opus/"
    },
    {
      title: "Fable 5's Leaked System Prompt, Decoded",
      desc: "The full 120,000-character Fable 5 system prompt leak, where to read it, and how to inject its reasoning structure into a cheaper open-source model.",
      url: "https://blog.digicuratoragency.com/fable-5-leaked-system-prompt/"
    },
    {
      title: "The Chef's Kitchen Loop for Claude Code",
      desc: "The 3-tier model system — head chef, sous chef, line cooks — plus the exact executor sub-agent and loop setup to stop burning your best Claude model on grunt work.",
      url: "https://guides.digicuratoragency.com/guides/chefs-kitchen-loop-claude-code",
      post: "https://blog.digicuratoragency.com/chefs-kitchen-loop-claude-code/"
    }
  ],
  "edit": [
    {
      title: "The Claude Video Editing Stack",
      desc: "The five tools that let Claude Code edit your videos, and the skill file that ties them together.",
      url: "https://hub.digicuratoragency.com/freebie?kw=edit",
      post: "https://blog.digicuratoragency.com/claude-video-editing-stack/"
    },
    {
      title: "The Storyboard Edit",
      desc: "A step by step walkthrough of how I get Claude Code to edit a video from one sentence, storyboard included.",
      url: "https://hub.digicuratoragency.com/freebie?kw=edit",
      post: "https://blog.digicuratoragency.com/claude-code-video-editing-one-sentence/"
    },
    {
      title: "Claude Design → Video Cheat Sheet",
      desc: "Turn Claude-generated designs into polished short-form video with the Hyperframes workflow.",
      url: "https://guides.digicuratoragency.com/guides/claude-design-hyperframes",
      post: "https://blog.digicuratoragency.com/claude-design-to-video-hyperframes/"
    }
  ],
  "research": [
    {
      title: "The Viral Video Breakdown System",
      desc: "The exact prompts I use to pull the hook, storytelling, and visual layout out of any video, then spot the trend across several of them.",
      url: "https://hub.digicuratoragency.com/freebie?kw=research",
      post: "https://blog.digicuratoragency.com/reverse-engineer-viral-videos-ai/"
    },
    {
      title: "Claude + NotebookLM Research Guide",
      desc: "A step-by-step setup guide for pairing Claude Code with NotebookLM for deep research workflows.",
      url: "https://guides.digicuratoragency.com/guides/claude-notebooklm-research",
      post: "https://blog.digicuratoragency.com/claude-code-notebooklm-research/"
    }
  ],
  "routine": [
    {
      title: "Claude Code Routines Cheat Sheet",
      desc: "2-page PDF covering all 3 trigger types, the 5-element prompt formula, and the top workflows to build first.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-routines",
      post: "https://blog.digicuratoragency.com/claude-code-routines-automate-workflows/"
    }
  ],
  "blueprint": [
    {
      title: "Claude Code Folder Setup Guide",
      desc: "3-page PDF with the full folder structure diagram and a checklist to get your project configured in under 20 minutes.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-folder-setup",
      post: "https://blog.digicuratoragency.com/claude-code-folder-setup/"
    }
  ],
  "activate": [
    {
      title: "Claude Code 4-File System Cheat Sheet",
      desc: "The exact 4 files that activate Claude's full context — a quick-reference guide for your Claude Code setup.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-setup-4-file-system",
      post: "https://blog.digicuratoragency.com/claude-code-setup-4-file-system/"
    }
  ],
  "claude": [
    {
      title: "The Claude Master Session Setup",
      desc: "Pin one chat, put it in charge of your other sessions, and get back a list of what is actually waiting on you.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/claude-master-session-nested-sessions/"
    },
    {
      title: "The 5 Claude Video Styles Breakdown",
      desc: "What HyperFrames, Onetake, Collage B-roll, Claude Animation Base, and Lemo Opuscar each need as input and how to install them.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/5-claude-skills-ai-video-styles/"
    },
    {
      title: "The Claude Behavior Guide",
      desc: "The full CLAUDE.md file with 215K+ GitHub stars, plus the exact steps to drop it into your project and make Claude follow it.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/claude-behavior-file-fixes-coding-habits/"
    },
    {
      title: "Free Claude Skills for Your Content: Setup Guide",
      desc: "Install my free Claude skills for Reel scripts, carousels, captions, profile and comment replies, and turn one video into a week of posts.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/5-claude-skills-social-media-content-team/"
    },
    {
      title: "The Master Skills Setup Guide",
      desc: "Install the four Claude master skills (Edit, Virality, Build, Publish) and run your first cut, script and post.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/claude-master-skills-1m-views/"
    },
    {
      title: "The Claude Opus 5.5 Usage Limit Fix",
      desc: "The exact claude.md config that stops Claude Opus 5.5 from burning your heaviest model on tasks that never needed it.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/claude-opus-5-5-usage-limits-claude-md-config/"
    },
    {
      title: "The 3 Claude Connectors Setup Playbook",
      desc: "The exact commands to give Claude live research, web scraping, and browser control with Perplexity, Firecrawl, and Playwright.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/3-claude-connectors-full-ai-system/"
    },
    {
      title: "The ECC Install Guide",
      desc: "How to install ECC into Claude Code or Codex without breaking your setup: the command, the scopes, the rules folders, and the fixes.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/ecc-claude-code-repo-agents-skills/"
    },
    {
      title: "The LinkedIn OS Setup Guide",
      desc: "Install 11 free Claude skills that draft your LinkedIn posts, comments and replies, and wait for your approval before anything goes out.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/free-linkedin-os-claude-skills/"
    },
    {
      title: "The Weekend Claude Build Guide",
      desc: "Five no-code Claude systems with the exact project instructions, prompts, and fixes to build them in one weekend.",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/5-claude-ai-systems-weekend-no-code/"
    },
    {
      title: "The Solo AI Business Stack",
      desc: "Your 3-Part Guide to Running a Business Solo With Claude Code",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/run-business-solo-claude-code/"
    },
    {
      title: "The Ship-Your-App Cheat Sheet",
      desc: "Your 5-Step System to Build, Deploy & Get Paid in Under 60 Seconds",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/ship-app-60-seconds-claude-code-railway/"
    },
    {
      title: "The One-Prompt Full Stack App Playbook",
      desc: "Your 4-Phase Guide to Shipping a Live App With Claude Code \u2014 Database, Login, and Deploy Included",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/full-stack-app-one-prompt-claude-code/"
    },
    {
      title: "Claude Code Beginner's Playbook",
      desc: "Your No-Code Guide to Building Real Apps With Claude Code",
      url: "https://hub.digicuratoragency.com/freebie?kw=claude",
      post: "https://blog.digicuratoragency.com/claude-code-for-non-developers/"
    },
    {
      title: "Claude 101: Beginner's Cheat Sheet",
      desc: "A quick-reference PDF with the 3-part prompt formula, 5 essential Claude commands, and the top 3 workflows to set up first.",
      url: "https://guides.digicuratoragency.com/guides/claude-101-beginners-guide",
      post: "https://blog.digicuratoragency.com/claude-101-beginners-guide/"
    }
  ],
  "extension": [
    {
      title: "Chrome Extension Content Automation Setup Guide",
      desc: "Step-by-step PDF showing how to install the extension, connect your accounts, and automate posting to every platform in under 20 minutes.",
      url: "https://guides.digicuratoragency.com/guides/chrome-extension-content-automation",
      post: "https://blog.digicuratoragency.com/chrome-extension-content-automation/"
    }
  ],
  "build": [
    {
      title: "The Weekend App Playbook",
      desc: "Your 3-Phase Guide to Shipping a Monetizable App Prototype in One Weekend",
      url: "https://hub.digicuratoragency.com/freebie?kw=build",
      post: "https://blog.digicuratoragency.com/build-app-prototype-weekend-no-coding/"
    },
    {
      title: "The App Idea Research Prompt Guide",
      desc: "Screenshot Any App, Get a Full Business Case: The Claude Reverse-Engineering Prompt + a Worked Example",
      url: "https://hub.digicuratoragency.com/freebie?kw=build",
      post: "https://blog.digicuratoragency.com/app-idea-research-claude/"
    },
    {
      title: "Claude Code 4 Tips Cheat Sheet",
      desc: "A 1-page quick-reference guide covering the 4 Claude Code tips that shift it from a chatbot into a full agentic workflow system — CLAUDE.md, Skills, Sub-agents, and Hooks.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-4-tips",
      post: "https://blog.digicuratoragency.com/claude-code-4-tips/"
    },
    {
      title: "Build a $1M App With Claude Code — Prompt Guide",
      desc: "Two power prompts for reverse-engineering any top App Store app from screenshots and building your own version with Claude Code — no dev team needed.",
      url: "https://guides.digicuratoragency.com/guides/build-1m-app-claude-code",
      post: "https://blog.digicuratoragency.com/build-1m-app-claude-code/"
    }
  ],
  "remotion": [
    {
      title: "Remotion + Claude Code Setup Guide",
      desc: "A 5-phase setup guide for building animated videos with Remotion inside Claude Code and Antigravity IDE — no video editor needed.",
      url: "https://guides.digicuratoragency.com/guides/remotion-claude-code-video-creator",
      post: "https://blog.digicuratoragency.com/remotion-claude-code-video-creator/"
    }
  ],
  "clone": [
    {
      title: "The Replica Skill Setup Guide",
      desc: "How to install Claude's free 11-skill Replica system and clone any app, from reverse engineering to a sellable rebuild.",
      url: "https://hub.digicuratoragency.com/freebie?kw=clone",
      post: "https://blog.digicuratoragency.com/clone-any-app-claude-replica-skill/"
    },
    {
      title: "The Website Cloning Playbook",
      desc: "Clone any page with Claude + Ditto MCP, then make it yours in 4 steps",
      url: "https://hub.digicuratoragency.com/freebie?kw=clone",
      post: "https://blog.digicuratoragency.com/clone-any-website-claude-ditto-mcp/"
    },
    {
      title: "Clone Any $800K App in 15 Minutes",
      desc: "A 4-phase cheat sheet for cloning any SaaS app using Claude Code — no dev team, no coding background, and no $800K budget required.",
      url: "https://guides.digicuratoragency.com/guides/clone-800k-app-claude-code",
      post: "https://blog.digicuratoragency.com/clone-800k-app-claude-code/"
    }
  ],
  "codes": [
    {
      title: "5 Must-Have Claude Code Skills for Creators",
      desc: "The 5 open-source Claude Code skills and AI tools that automate your content workflow — with direct links to install each one today.",
      url: "https://guides.digicuratoragency.com/guides/5-skills-for-creators-claude-code",
      post: "https://blog.digicuratoragency.com/5-skills-for-creators-claude-code/"
    }
  ],
  "carousel": [
    {
      title: "Carousel Video Creator + App Builder Prompt Guide",
      desc: "The exact prompts for generating AI carousel videos with Higgsfield MCP or Kie.ai — plus the two-prompt system for reverse-engineering any $1M App Store app with Claude Code.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-carousel-video-higgsfield-kieai",
      post: "https://blog.digicuratoragency.com/claude-code-carousel-video-higgsfield-kieai/"
    }
  ],
  "wiggum": [
    {
      title: "Chief Wiggum Goal Execution System",
      desc: "Paste-ready /goal and Mission Control skill blocks for Claude Code — the two-layer AI goal execution system that actually ships your goals.",
      url: "https://guides.digicuratoragency.com/guides/chief-wiggum-ai-goal-executor",
      post: "https://blog.digicuratoragency.com/chief-wiggum-ai-goal-executor/"
    }
  ],
  "skill": [
    {
      title: "5 Claude Code Skills — Real Project Setup Guide",
      desc: "The 5-skill stack that automates your entire content workflow — with step-by-step instructions for each skill and the exact sequence to run them in a real project.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-5-skills-project",
      post: "https://blog.digicuratoragency.com/claude-code-5-skills-project/"
    }
  ],
  "growthos": [
    {
      title: "Beat Context Rot: The Claude Code Handoff Method",
      desc: "The six-section handoff.md template and copy-paste prompt that stop Claude Code sessions from getting dumber the longer they run.",
      url: "https://guides.digicuratoragency.com/guides/beat-context-rot-claude-code-handoff",
      post: "https://blog.digicuratoragency.com/beat-context-rot-claude-code-handoff/"
    }
  ],
  "subagent": [
    {
      title: "Beat Context Rot: The Claude Code Handoff Method",
      desc: "The six-section handoff.md template and copy-paste prompt that stop Claude Code sessions from getting dumber the longer they run.",
      url: "https://guides.digicuratoragency.com/guides/beat-context-rot-claude-code-handoff",
      post: "https://blog.digicuratoragency.com/beat-context-rot-claude-code-handoff/"
    }
  ],
  "sub agent": [
    {
      title: "Beat Context Rot: The Claude Code Handoff Method",
      desc: "The six-section handoff.md template and copy-paste prompt that stop Claude Code sessions from getting dumber the longer they run.",
      url: "https://guides.digicuratoragency.com/guides/beat-context-rot-claude-code-handoff",
      post: "https://blog.digicuratoragency.com/beat-context-rot-claude-code-handoff/"
    }
  ],
  "cms": [
    {
      title: "Claude Code CMS Dashboard Playbook",
      desc: "A practical build checklist, data model, safety rules, and Claude Code prompt for adding a client-safe CMS to AI-built websites.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-cms-dashboard",
      post: "https://blog.digicuratoragency.com/claude-code-cms-dashboard/"
    }
  ],
  "studio": [
    {
      title: "The One-Prompt Video Studio Playbook",
      desc: "The prompts, approval gates and budget caps I use to run Open Montage from Claude Code, from first prompt to finished video.",
      url: "https://hub.digicuratoragency.com/freebie?kw=studio",
      post: "https://blog.digicuratoragency.com/open-montage-ai-production-team-one-prompt/"
    },
    {
      title: "Recreate a Viral Video With AI",
      desc: "The exact prompt behind my Marketing Studio clip, a fill-in version for your own look, and the steps to run it in GrowthOS.",
      url: "https://hub.digicuratoragency.com/freebie?kw=studio",
      post: "https://blog.digicuratoragency.com/recreate-viral-video-ai-marketing-studio/"
    },
    {
      title: "The Malleable Software Playbook",
      desc: "A step-by-step playbook for auditing your current software stack and building flexible AI business systems you own — with Claude Code prompts included.",
      url: "https://guides.digicuratoragency.com/guides/malleable-software-ai-business",
      post: "https://blog.digicuratoragency.com/malleable-software-ai-business/"
    }
  ],
  "commands": [
    {
      title: "Claude Code Slash Commands Cheat Sheet",
      desc: "All 12 must-know Claude Code slash commands — the 7 from the video plus 5 more builder commands — with what each does, when to use it, and a pro tip.",
      url: "https://guides.digicuratoragency.com/guides/claude-code-slash-commands",
      post: "https://blog.digicuratoragency.com/claude-code-slash-commands/"
    },
    {
      title: "Claude Slash Commands Cheat Sheet",
      desc: "10 built-in Claude Code slash commands — 6 from the video plus 4 essential builder commands — with what each does, when to use it, and pro tips.",
      url: "https://guides.digicuratoragency.com/guides/claude-slash-commands-guide",
      post: "https://blog.digicuratoragency.com/claude-slash-commands-guide/"
    }
  ]
};

function lookupKeyword(e) {
  e.preventDefault();
  var raw = document.getElementById('keywordInput').value.trim();
  var key = raw.toLowerCase();
  var resultsEl = document.getElementById('keywordResults');

  if (!key) {
    resultsEl.innerHTML = '';
    return;
  }

  var matches = GUIDES[key];

  if (!matches || matches.length === 0) {
    resultsEl.innerHTML =
      '<div class="keyword-not-found">' +
        '<strong>Keyword not found.</strong>' +
        'Double-check the word from the video — keywords are not case-sensitive.' +
      '</div>';
    return;
  }

  var label = matches.length > 1
    ? '<p class="keyword-results-label">' + matches.length + ' guides found for <strong>' + raw.toUpperCase() + '</strong></p>'
    : '<p class="keyword-results-label">Here\'s your free guide for <strong>' + raw.toUpperCase() + '</strong></p>';

  var cards = matches.map(function(g) {
    var postLink = g.post
      ? '<a href="' + g.post + '" class="keyword-card-post-link">Read the blog post →</a>'
      : '';
    return (
      '<div class="keyword-card">' +
        '<div class="keyword-card-info">' +
          '<div class="keyword-card-title">' + g.title + '</div>' +
          '<p class="keyword-card-desc">' + g.desc + '</p>' +
        '</div>' +
        '<div class="keyword-card-actions">' +
          '<a href="' + g.url + '" target="_blank" rel="noopener" class="keyword-card-btn">Get the Free Guide →</a>' +
          postLink +
        '</div>' +
      '</div>'
    );
  }).join('');

  resultsEl.innerHTML = label + cards;
  resultsEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
}
</script>
