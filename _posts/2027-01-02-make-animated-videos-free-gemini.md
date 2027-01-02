---
layout: post
title: "Make Animated Videos Free With Gemini in 4 Steps"
description: "Make animated videos free with Gemini: switch to Task, add three GitHub skills, teach it a style from reels you like, then send your topic in one prompt."
author: ness
categories: [AI Video, AI Automation]
tags: [gemini, ai video, animated videos, hyperframes, gemini skills]
image: assets/images/make-animated-videos-free-gemini-header.jpg
featured: false
---

You can make animated videos free with Gemini by switching it from Chat to Task, adding three free GitHub skills, teaching it a style from two or three reels, and sending your topic in one prompt. Gemini then plans the scenes, adds the captions and gives you an MP4. You add the skills once on the Gemini website, and after that you can work from your phone.

---

## Get the Free Guide

The guide has the download links, what to delete before you upload, both prompts to copy, and a fix table for when Gemini gets stuck.

**[Get the free Gemini Animated Video Guide →](https://hub.digicuratoragency.com/freebie?kw=gemini)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/A0uVkf8Xa7c"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## What Is Task Mode in Gemini?

Task is the setting in Google's Gemini app where it works through a job and gives you files back. In Chat it answers you. In Task it can run code on a computer in the cloud, and [Google's help page](https://support.google.com/gemini/answer/17094507) lists MP4 and MP3 among the files it can make.

You'll find the switch by the text box, in the phone app and on the website. To use it you need to be 18 or older, signed in with a personal Google account, with your Gemini history turned on. As of January 2027 it isn't available in the European Economic Area, the UK, Switzerland or Nigeria.

## How Do You Make an Animated Video With Gemini?

There are four steps, and the second one is a one-time setup.

1. **Tap Task.** Open Gemini, start a new chat and switch from Chat to Task.
2. **Add the three free skills.** A skill is a folder of instructions that Gemini follows. You need one for animation, one for cuts and one for captions.
3. **Give it a style.** Attach two or three reels you like and ask Gemini to write down the pacing, the transitions, the text and the sound as a skill called my-style.
4. **Send your topic.** One short prompt with your topic, the length and who it is for. Ask to see the script first, then let it make the video.

The voiceover goes in the same prompt, so you don't need ElevenLabs or another voice app. You can also attach your own recording and ask Gemini to time the scenes to it.

## Which Free GitHub Skills Do You Need?

You need HyperFrames, an FFmpeg skill and a Whisper skill. All three are open source.

| Skill | What it does | What to upload |
|---|---|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Animates scenes from code | The folder skills/hyperframes, without its .woff2 and .mjs files |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Cuts, joins and resizes video | The folder skills/ffmpeg-skill |
| [transcription-skill](https://github.com/kajisho5/transcription-skill) | Uses Whisper to time the captions | Only the file SKILL.md |

Download each one as a ZIP from GitHub and unzip it. Then go to gemini.google.com and open Customize, Skills, Create, Upload.

This is the step where people get stuck on a phone. [Google only allows skill uploads on the website](https://support.google.com/gemini/answer/17094296), so the phone app won't show you the option. I'd do it on a computer, since you also need to unzip folders and delete a few files.

## Why Does the Style Step Matter?

Without a style, your video looks like everyone else's, because Gemini falls back on the same defaults for everybody. Two or three reels with a shared look give it a pattern to follow.

Ask for rules with numbers in them, such as seconds per shot, text size and colours. Those are easier to repeat than "make it look modern". Copy the style and leave the other creator's words, footage and logos alone.

Once my-style exists, you reuse it for every video. If something looks off, fix the rule in the skill so the next video starts from the better version. I use the same idea in [copying a viral reel's structure first](https://blog.digicuratoragency.com/copy-a-viral-reel-structure-first/).

## Is It Free, and Where Does It Stop?

Yes, it's free to start, with a usage limit. Google made Task free in the U.S., Japan, Korea, Canada, Australia and India in [November 2026](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/).

- **The limit depends on the work.** It refreshes every 5 hours until you reach a weekly limit, and [Google doesn't publish an exact number](https://support.google.com/gemini/answer/16275805).
- **Some tools may not run.** Scripts inside a skill can't go online. If Gemini says it can't install something, ask it to do the same job with the tools it already has.
- **Check the result.** Read every word on screen before you post, and turn on the AI label.

If Gemini can't finish the animation, HyperFrames also works with Claude Code, Codex, Cursor and Gemini CLI on a computer. I've covered the Claude side in [12 free Claude skills for 3D animation](https://blog.digicuratoragency.com/12-free-claude-skills-3d-animation/), and another free Google route in [viral 3D videos with no Blender](https://blog.digicuratoragency.com/viral-3d-videos-free-ai-no-blender/).

## FAQ

### Can I make animated videos with Gemini for free?

Yes. Task mode has a free tier in six countries, including the U.S., Canada and India, and the three GitHub skills are free. Free accounts have a usage limit that refreshes every 5 hours until you reach a weekly limit.

### Can I do all of this on my phone?

Almost. You can send tasks from the Gemini phone app, but you can only upload skills at gemini.google.com. Add them once in a browser, and then work from the app.

### Do I need ElevenLabs for the voiceover?

No. You can ask Gemini for the voiceover in the same prompt, or attach a recording of your own voice and ask it to time the scenes to that.

### Why does Gemini refuse the HyperFrames folder?

The folder holds .woff2 font files and .mjs scripts, which are not on Google's list of supported skill files. Delete those and upload the folder again.

### Why can't I see the Task button?

Check that you are 18 or older, on a personal Google account, and outside the European Economic Area, the UK, Switzerland and Nigeria. Work and school accounts don't get it.

## Make Your First One

Set up the three skills once, make one style from reels you like, and keep your first animated video with Gemini short so you don't run into the limit. If you'd rather have the videos made for you, Content Engine lets you paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads. [Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Can I make animated videos with Gemini for free?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Task mode has a free tier in six countries, including the U.S., Canada and India, and the three GitHub skills are free. Free accounts have a usage limit that refreshes every 5 hours until you reach a weekly limit."
      }
    },
    {
      "@type": "Question",
      "name": "Can I do all of this on my phone?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Almost. You can send tasks from the Gemini phone app, but you can only upload skills at gemini.google.com. Add them once in a browser, and then work from the app."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need ElevenLabs for the voiceover?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. You can ask Gemini for the voiceover in the same prompt, or attach a recording of your own voice and ask it to time the scenes to that."
      }
    },
    {
      "@type": "Question",
      "name": "Why does Gemini refuse the HyperFrames folder?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The folder holds .woff2 font files and .mjs scripts, which are not on Google's list of supported skill files. Delete those and upload the folder again."
      }
    },
    {
      "@type": "Question",
      "name": "Why can't I see the Task button?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Check that you are 18 or older, on a personal Google account, and outside the European Economic Area, the UK, Switzerland and Nigeria. Work and school accounts don't get it."
      }
    }
  ]
}
</script>
