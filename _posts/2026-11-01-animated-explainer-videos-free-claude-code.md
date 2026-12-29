---
layout: post
title: "Animated Explainer Videos Free With Claude Code"
description: "Make animated explainer videos free with Claude Code. A 99-style film skill writes the story, voiceover and music, and draws every frame in code."
author: ness
categories: [Claude Code, AI Automation]
tags: [animated explainer videos, claude code, claude skills, ai video, content automation]
image: assets/images/animated-explainer-videos-free-claude-code-header.jpg
featured: false
---

You can make animated explainer videos free with Claude Code by installing an open source skill called Lemo-Opuscar. It ships with 99 film styles, and once you pick one and describe your idea in plain English, the agent writes the story, generates the voiceover and storyboards, adds the music and sound effects, then renders the whole video frame by frame in code. No video generation model touches it, so there are no per-second credits to buy.

The part you do takes a few minutes. You choose a style, type a sentence about your topic, answer its questions once, and walk away. The agent then works for 30 to 60 minutes. My 45-second watercolor test took 27.

---

## Get the Free Guide

The guide has the install commands, the exact prompts I use, the style list and a fix table for the three things that break on a first run.

**[Get the free Animated Explainer Video Setup Guide →](https://hub.digicuratoragency.com/freebie?kw=film)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/IqeuXcFyxcc"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## How Do You Make an Animated Explainer Video With Claude Code?

Five steps take you from an idea to a rendered MP4, and only the first two need you at the keyboard.

1. **Install the skill.** Add the marketplace with `claude plugin marketplace add lemomo-ai/lemo-opuscar`, then install with `claude plugin install lemo-opuscar@lemolab`.
2. **Pick a style and describe the idea.** One sentence is enough: "Make a 45-second film in the watercolor style about the coffee farm my family runs. Warm female narrator."
3. **Answer the questions once.** The agent asks up front about anything it can't decide, whether you have your own voice, music or other material, and whether you want a storyboard first.
4. **Let it write and score.** It drafts the story, synthesizes the narration with a text-to-speech engine, lays in the music and the sound effects, and builds the shot list.
5. **Let it render.** Every frame is drawn in code through canvas and WebGL, then FFmpeg composites the picture, the score and the voice into a 1920x1080 file, at 24 frames per second unless the style sets its own rate.

The output is a real video file. Nothing is stitched together from stock clips.

## What Are the 99 Art Styles?

The styles are grouped by what the picture looks like rather than by topic, so you pick the look first and pour any subject into it. There are 15 groups.

| Group | A few of the styles in it |
|---|---|
| Edit and documentary | Caption News, 1920s Newsreel, City Symphony, Broadcast News Package |
| Painting and illustration | Crayon Picture Book, Watercolor Brush, Impasto Oil Painting |
| Sketch and board | Whiteboard Explainer, Chalkboard, Sketchnote, Stick-figure Explainer |
| Traditional crafts | Chinese Ink Wash, Shadow Puppetry, Ukiyo-e, Stained Glass |
| Print and printmaking | Risograph Print, Woodcut Print, Silkscreen Travel Poster, Pop Art |
| Graphic and type | Swiss Motion Graphics, 60s Spy Title Sequence, Art Deco, Bauhaus Shapes |
| Line diagrams | Blueprint, Isometric Infographic, Exploded Teardown, Pen Plotter |
| Cartoons | 1930s Rubber Hose Cartoon, 80s Cel Anime, Mid-century Cartoon |
| Games | 16-bit Pixel RPG, 2.5D Pixel Art, Microgame Frenzy |
| Film and tape | CRT ASCII Terminal, 1920s Silent Film, Double Exposure |
| Screens and interfaces | Dark Tech Keynote, Sci-fi Hologram HUD, Spreadsheet Film |
| Light and lines | Circuit Board, Firefly Pointillism, Neon Tubes |
| 3D and miniature | Brick Toy, Paper Pop-up Book, Tilt-Shift Miniature, Memphis Diorama |
| Instruments and evidence | Satellite Briefing, LiDAR Survey, Under the Microscope, Thermal Camera |
| Data and maps | Data Storytelling, Transit Map, 3D Map Explainer |

Thirty-three of them landed on 12 November 2026. Each style has a demo film and a page with stills in the [interactive gallery](https://lemomo-ai.github.io/lemo-opuscar/), so you can watch the look before you spend a run on it.

If you want to compare this against the other code-rendered video skills, I covered [five Claude skills for five AI video styles](https://blog.digicuratoragency.com/5-claude-skills-ai-video-styles/) earlier, and the [Claude skill I use for animated reels](https://blog.digicuratoragency.com/claude-skill-unlimited-animated-reels/) runs on the same no-credits idea in a vertical format.

## Why Render in Code Instead of Using a Video Model?

Code rendering removes the two things that make AI video expensive and unpredictable: per-second billing and drift between shots.

- **No generation credits.** The frames are drawn by your machine, so a 45-second film and a six-minute film cost the same in dollars.
- **The look holds.** A style is a specification in a `STYLE.md` file, not a prompt you hope lands the same way twice.
- **You can edit it.** Every shot is source code with a `build.sh`, so changing a colour or a timing is an edit, not a reroll.
- **It is auditable.** The agent leaves the story, the shot list and the technique notes on disk next to the output.

The proof of concept is a film called OPUSCAR 98: 98 Best Picture winners from 1927 to 2025, each rendered in a style appropriate to its year, six and a half minutes long, every frame and every edit produced in code by Claude Opus 5.5. The full shot-by-shot breakdown is published at [the OPUSCAR 98 gallery](https://lemomo-ai.github.io/lemo-opuscar/opuscar98/).

## Can Agencies Build Their Own Branded Style?

Yes, and this is the part that matters if you make videos for clients. You can start from a library style or from a blank page, feed it reference images or a film you like plus your brand colours, logo and font, and the agent builds a style around them.

The flow has five steps: it interviews you one question at a time about audience, platform and frame size, renders a single style frame for approval, makes a 15 to 30 second demo film, then saves the result once you sign off. Finished styles land in `~/lemo-my-styles/<slug>/` with a `style.json`, a `STYLE.md`, a decision log and the demo source. That folder sits outside the library on purpose, so plugin updates never overwrite your work.

## What Does It Actually Need to Run?

Three local dependencies and a Claude Code session, with no API keys for the default setup.

- Node.js 20 or newer
- FFmpeg 7 or newer (Ubuntu 24.04 ships 6.1, which is too old, so use a static build)
- Python 3.11 or newer, or `uv`
- Kokoro for English narration, which the agent installs and runs on your computer, or a recording of your own voice
- For three styles only (Manga Panels, Text Flash Cuts and Comic History Cartoon), an image generator you bring

Be realistic about the clock. Your hands-on time is minutes, but the repo notes that a film typically takes 30 to 60 minutes of agent runtime and a fair amount of tokens. Claude Fable, Opus and Sonnet all work if you set effort to high, and other models may not reproduce the styles well. Start one, go do something else, come back to a finished file. If the audio is the weak spot in your edits, the [three free tools I use to fix Claude sound effects](https://blog.digicuratoragency.com/claude-sound-effects-3-free-tools/) slot in afterwards.

Films you make are yours, client and commercial films included, with no credit required. The code is MIT licensed. The style prompts and guides are CC BY-NC 4.0, with an extra permission to use them for your own films and client projects. Selling them, or putting them in a paid product, needs a commercial licence from LemoLab. The demo films and stills are CC BY 4.0, and six narration tracks keep their own terms, so leave those alone.

## FAQ

### Is Lemo-Opuscar free?

Yes, it is free to install and use, and the films you make are yours, client work included. The code is MIT licensed and the style docs are CC BY-NC 4.0 with a permission to use them for your own films. You pay nothing for rendering because no video generation model is called, though you do spend Claude tokens on the agent run.

### How long does one animated explainer video take?

Your input takes a few minutes. The repository says the agent itself needs about 30 to 60 minutes of runtime to write, score and render a film.

### Which model do I need?

Claude Fable, Opus or Sonnet, with effort set to high (type /effort high in Claude Code). The repo warns that other models may not reproduce the styles well.

### Can I use my own brand colours and logo?

Yes. You give the agent reference images or a reference film plus your colours, logo and font, and it builds a custom style around them. Custom styles save to `~/lemo-my-styles/` and survive plugin updates.

### What resolution does it output?

1920x1080 at 24 frames per second by default, though some styles set their own frame rate. Other sizes are on request, so you can ask for vertical 1080x1920 for Reels or Shorts.

## Start With One Film

Install the plugin, pick a style off the gallery, and give it one sentence about something you already know. The first run teaches you more about what the styles can hold than any amount of reading, and it costs you tokens rather than credits.

If you want the whole pipeline instead of one video, that is what I built next. Paste any link or any idea and get a published video in under 3 minutes, with DM automation armed to capture the leads it brings in. [Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Lemo-Opuscar free?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes, it is free to install and use, and the films you make are yours, client work included. The code is MIT licensed and the style docs are CC BY-NC 4.0 with a permission to use them for your own films. You pay nothing for rendering because no video generation model is called, though you do spend Claude tokens on the agent run." }
    },
    {
      "@type": "Question",
      "name": "How long does one animated explainer video take?",
      "acceptedAnswer": { "@type": "Answer", "text": "Your input takes a few minutes. The repository says the agent itself needs about 30 to 60 minutes of runtime to write, score and render a film." }
    },
    {
      "@type": "Question",
      "name": "Which model do I need?",
      "acceptedAnswer": { "@type": "Answer", "text": "Claude Fable, Opus or Sonnet, with effort set to high (type /effort high in Claude Code). The repo warns that other models may not reproduce the styles well." }
    },
    {
      "@type": "Question",
      "name": "Can I use my own brand colours and logo?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. You give the agent reference images or a reference film plus your colours, logo and font, and it builds a custom style around them. Custom styles save to ~/lemo-my-styles/ and survive plugin updates." }
    },
    {
      "@type": "Question",
      "name": "What resolution does it output?",
      "acceptedAnswer": { "@type": "Answer", "text": "1920x1080 at 24 frames per second by default, though some styles set their own frame rate. Other sizes are on request, so you can ask for vertical 1080x1920 for Reels or Shorts." }
    }
  ]
}
</script>
