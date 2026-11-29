---
layout: post
title: "Edit Videos With Claude Code: Captions, Effects, Cuts"
description: "Edit videos with Claude Code: pick effects in the FX Studio Style Guide, paste one prompt, drag in your clip, and Claude adds captions, cuts and effects."
author: ness
categories: [Claude Code, AI Automation]
tags: [edit videos with claude code, claude code, video effects, ai video editing, content creation]
image: assets/images/edit-videos-with-claude-code-fx-studio-header.jpg
featured: false
---

To edit videos with Claude Code, you pick the effects and caption styles you want, copy one prompt, paste it into Claude Code and drag your video in. Claude cuts the pauses, adds your captions and every effect you picked, and renders the finished short on your own computer. The picking happens in the Style Guide that comes with FX Studio, where every effect has a small sketch and a code.

---

## Get the Free Guide

The guide has the one-line install for my 25 free reel effects on GitHub, the full effect list, the commands I type, and a fix table for when a render looks off.

**[Get the free Reel Effects for Claude Code guide →](https://hub.digicuratoragency.com/freebie?kw=footage)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/BUmSN0YNuzQ"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## What Is Actually Going On When Claude Edits a Video?

Claude Code, the coding agent from Anthropic, edits a video by running a prompt against a file on your computer. There is no timeline and no editing app to learn. You tell it which effects you want, you hand it the video, and it writes a new finished file.

That is why the clips you see online look like magic and feel hard to copy. The person posting already has a list of named effects and a prompt that calls them. Once you have the same two things, the edit is a paste and a drag.

Two parts of my setup do that job. FX Studio has 190+ styles and a Style Guide for choosing them. The free version is a set of 25 of those effects that I put on GitHub.

## How Do You Edit Videos With Claude Code, Step by Step?

The full edit takes five steps, and only two of them involve typing.

1. **Take a video you already have.** A raw take of you talking works. An AI avatar video works too.
2. **Open the Style Guide that comes with FX Studio.** Every effect and caption style has a little sketch and a code, so you can see the look before you choose it.
3. **Tap Add on the ones you like, then press Copy prompt.** A stamp drop, an orbit ring and a live cursor are three I picked in the video.
4. **Open Claude Code, paste that prompt and drag your video in.**
5. **Let Claude finish.** It cuts the pauses, adds your captions and every effect you picked, and renders the finished short right on your computer.

If you want the folder structure and brand sheet side of this, I covered it in my [Claude Code video editing setup](https://blog.digicuratoragency.com/claude-code-video-editing-setup/) post.

## What Kind of Video Can You Use?

FX Studio works on vertical and 16:9 videos, in any language. You do not need to film anything new, because the starting point is a talking video you already have.

The 25 free effects are a little narrower. Vertical phone videos with you in frame work best, and a wide video gets cropped to vertical around your face. Every free effect follows your face and is placed so it does not cover it: words and shapes go behind your head, and cards go beside it or on your chest.

## How Do You Try It Free With the 25 Effects on GitHub?

The free version is one command. Install the [25 free reel effects from GitHub](https://github.com/nessalazne/claude-reel-effects), drag a video into Claude Code, type `/reel-fx` and the name of the effect, and Claude adds it to your video.

A few of the 25, with what you type and what you get:

| Type this | What happens |
|---|---|
| `orbit` | Your reels circle you, passing behind and in front |
| `spotlight` | The lights go down, gold rays and a glowing word appear behind you |
| `reject-stamp` | A big red stamp slams down |
| `giant-captions` | Huge captions, one spoken word at a time |
| `comment-type` | A comment bar types your keyword and posts it |
| `countdown` | A 3, 2, 1 flip clock next to your head |

You can say the timing in plain words, like "when I say watch this", and Claude finds the exact second. Short windows look best, around 1 to 4 seconds per effect. The first run takes 2 to 3 minutes while Claude sets itself up. It needs ffmpeg and Python and installs them if they are missing.

Here is how the free set compares with the full studio, as of November 2026:

| | 25 free effects | FX Studio |
|---|---|---|
| Effects | 25 | 190+ styles |
| How you pick | Type `/reel-fx` and the effect name | Tap Add in the Style Guide, then Copy prompt |
| Captions | Only `giant-captions` adds them | Caption styles you pick in the Style Guide |
| Your audio | Stays exactly as it was | Claude cuts the pauses |
| Video shape | Vertical works best, wide is cropped | Vertical and 16:9 |

The free effects are starter versions of each look with no sound design, and you should watch every result before you post it. The full set lives at [FX Studio](https://builds.digicuratoragency.com/fx-studio/). For the story of how the free set got built, read [how Claude Code built 25 free video effect templates](https://blog.digicuratoragency.com/claude-video-effect-templates/), and for a prompt-only route, see [editing videos with Claude Code in three prompts](https://blog.digicuratoragency.com/claude-code-video-editing-three-prompts/).

## FAQ

### Do I need video editing experience to edit videos with Claude Code?

No. You choose effects by tapping Add in the FX Studio Style Guide or by typing an effect name after `/reel-fx`, and Claude does the edit.

### Does it work on 16:9 videos or only vertical ones?

FX Studio works on vertical and 16:9 videos, in any language. The 25 free effects work best on vertical phone videos and crop a wide video to vertical around your face.

### Can I use an AI avatar video instead of filming myself?

Yes. A raw take of you talking or an AI avatar video both work as the starting video.

### Where does the finished video render?

On your own computer. With the free effects, Claude checks a few still frames first, then saves a new file named `yourvideo_reelfx.mp4` next to your original.

### How many effects are free?

25 effects are free on GitHub as of November 2026. The full FX Studio has 190+ styles.

## The Short Version

You can edit videos with Claude Code without opening an editor: pick the looks, paste one prompt, drag in a video you already have. Start with the 25 free effects, and move to FX Studio when you want the Style Guide, the caption styles and the pause cutting.

If you would rather skip the editing step, Content Engine lets you paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads. [Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Do I need video editing experience to edit videos with Claude Code?",
      "acceptedAnswer": { "@type": "Answer", "text": "No. You choose effects by tapping Add in the FX Studio Style Guide or by typing an effect name after /reel-fx, and Claude does the edit." }
    },
    {
      "@type": "Question",
      "name": "Does it work on 16:9 videos or only vertical ones?",
      "acceptedAnswer": { "@type": "Answer", "text": "FX Studio works on vertical and 16:9 videos, in any language. The 25 free effects work best on vertical phone videos and crop a wide video to vertical around your face." }
    },
    {
      "@type": "Question",
      "name": "Can I use an AI avatar video instead of filming myself?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. A raw take of you talking or an AI avatar video both work as the starting video." }
    },
    {
      "@type": "Question",
      "name": "Where does the finished video render?",
      "acceptedAnswer": { "@type": "Answer", "text": "On your own computer. With the free effects, Claude checks a few still frames first, then saves a new file named yourvideo_reelfx.mp4 next to your original." }
    },
    {
      "@type": "Question",
      "name": "How many effects are free?",
      "acceptedAnswer": { "@type": "Answer", "text": "25 effects are free on GitHub as of November 2026. The full FX Studio has 190+ styles." }
    }
  ]
}
</script>
