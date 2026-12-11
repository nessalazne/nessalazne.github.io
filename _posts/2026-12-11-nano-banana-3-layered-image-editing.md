---
layout: post
title: "Nano Banana 3: Google's Layered Image Editing Explained"
description: "Nano Banana 3 is Google's new image model for layered editing. See what it can isolate, how lighting follows an edit, and where you can try it today."
author: ness
categories: [Claude Code, AI Automation]
tags: [nano banana 3, google gemini, ai image editing, image layers, claude code]
image: assets/images/nano-banana-3-layered-image-editing-header.jpg
featured: false
---

Nano Banana 3 is the image model Google released on December 8, 2026, and Google calls it its best and most precise image model yet. It is built for step-by-step editing: you can isolate one object in a picture, split a flat image into layers, and change one piece while the rest of the scene stays intact. As of December 2026 it is rolling out in the Gemini app and Google AI Studio, among other Google products.

---

## Get the Free Guide

The edit prompts written out in full, where to open Nano Banana 3, and the fixes for the things that trip people up first.

**[Get the free Nano Banana 3 Layered Editing Guide →](https://hub.digicuratoragency.com/freebie?kw=layers)**

---

<div style="max-width: 315px; margin: 2rem auto;">
  <div style="position: relative; padding-bottom: 177.78%; height: 0; overflow: hidden; border-radius: 10px;">
    <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      src="https://www.youtube.com/embed/Ct6-lBetjtg"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
</div>

## What Is Nano Banana 3?

Nano Banana 3 is Google's image generation and editing model, announced by Google DeepMind on December 8, 2026. The announcement says it directly addresses the top user feedback from the past year, and most of that feedback was about control. Older image models redraw the whole picture when you ask for one small change.

This one works the other way. It finds the pixel boundary of an object from a tap, a doodle or a text description, then edits only that object. In the examples from the launch, you grab a mushroom and move it around, or change the material on a frog and nothing else in the scene shifts.

## How Does Layered Editing Work in Nano Banana 3?

Nano Banana 3 separates a flat image into a background, objects and text, and fills in what was hidden behind each piece. That last part matters. When you move the mushroom, there is real background underneath it instead of a hole.

One of the launch examples is an expanded image that comes back as separate layers for the hat, the wildflowers, the person and the background. You decide which layer changes. Here is what Google lists for control, as of December 2026:

| Control | What it does |
|---------|--------------|
| Isolate | Select one object with a tap, a doodle or a text description |
| Layers | Split a flat image into background, objects and text |
| Colour and font | Recolour an object with a hex code, or restyle text by naming a font |
| Transparent backgrounds | Export stickers, icons and logos, or pull a subject out of a photo |
| SVG output | Layered files with editable text, in the Gemini API or Google Flow |

If you already build pages with Claude Code, this pairs well with a [single design system file for Claude and ChatGPT](https://blog.digicuratoragency.com/ai-design-system-file/), because exact hex codes and named fonts are the same language that file uses.

## What Happens to Light and Shadow When You Move Something?

The lighting adjusts to the edit, so a moved object still looks like it belongs in the scene. Move the lamp and the light follows it. Google describes the same behaviour for shadows that shift, labels that conform to curved surfaces, and reflections that react to background elements like water. The launch demos also show refraction and a graphic wrapped onto a textured bag.

This is the part I find most useful for product shots. A product you reposition used to look pasted on, because the shadow stayed where the product had been.

## What Else Improved in Nano Banana 3?

Consistency and text are the two other big changes. Google lists these improvements:

1. **Multi-turn consistency.** It follows a changing request across many edits while the composition stays the same.
2. **Subject consistency.** Characters and products stay recognisable from scene to scene.
3. **Text and translation.** It renders legible text and can translate copy inside an existing visual.
4. **Quality and size.** Native 1K and 2K output, with upscaling up to 4K and 8K.
5. **Brand and style control.** It takes multiple reference images to hold a style.

Every image made or edited with Nano Banana 3 carries an invisible SynthID watermark and C2PA Content Credentials. If you batch a lot of visuals, my post on [pay-as-you-go AI image tools with Claude Code](https://blog.digicuratoragency.com/pay-as-you-go-ai-image-tools-claude-code/) covers the cost side.

## Where Can You Try Nano Banana 3?

Nano Banana 3 started rolling out globally on December 8, 2026, and where you open it depends on what you make. Google says availability and specific features vary by product.

- **Everyone:** the Gemini app, Google Search and Gemini Notebook.
- **Designers:** Google Flow, plus integrations rolling out in Adobe, Figma Weave, Comfy and Unreal Engine.
- **Builders:** Google AI Studio with a paid API key or a Google AI Pro or Ultra subscription, the Gemini API paid tier, and Google Antigravity.

I'm testing it with Claude Code for slide decks and websites. The idea is simple: Claude Code builds the page or the deck, and Nano Banana 3 makes images I can correct one object at a time. If you want more looks to feed it, start with [10 AI art styles from one prompt set](https://blog.digicuratoragency.com/10-ai-art-styles-one-prompt-set-claude/).

## FAQ

### What is Nano Banana 3?

Nano Banana 3 is Google's image generation and editing model, released on December 8, 2026. Google calls it its best and most precise image model yet, built to edit one object or layer while the rest of the image stays intact.

### Can Nano Banana 3 split an image into layers?

Yes. It separates a flat image into a background, objects and text, and fills in what was hidden behind each piece so you can edit one layer without disturbing the others.

### Where is Nano Banana 3 available?

As of December 2026 it is rolling out in the Gemini app, Google Search, Gemini Notebook, Google Flow, Google AI Studio, the Gemini API paid tier and Google Antigravity. Google says availability and specific features vary by product.

### Does Nano Banana 3 keep characters consistent between edits?

Google says it keeps characters and products recognisable from scene to scene and follows a changing request across many edits while the composition stays the same.

### What resolution does Nano Banana 3 output?

It produces native 1K and 2K images, with upscaling up to 4K and 8K, according to Google's announcement.

## The Short Version

Nano Banana 3 changes how you fix an AI image. You stop regenerating the whole picture and start editing the one object or layer that is wrong, and the light, shadows and reflections adjust with it. Open it in the Gemini app, try one isolate edit and one layer split, and you will see the difference in a few minutes.

If the next step for you is turning ideas into finished posts, Content Engine does that part: paste any link or idea and get a published video in under 3 minutes, with DM automation armed to capture leads.

**[Meet Content Engine →](https://builds.digicuratoragency.com/content-engine/)**

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is Nano Banana 3?",
      "acceptedAnswer": { "@type": "Answer", "text": "Nano Banana 3 is Google's image generation and editing model, released on December 8, 2026. Google calls it its best and most precise image model yet, built to edit one object or layer while the rest of the image stays intact." }
    },
    {
      "@type": "Question",
      "name": "Can Nano Banana 3 split an image into layers?",
      "acceptedAnswer": { "@type": "Answer", "text": "Yes. It separates a flat image into a background, objects and text, and fills in what was hidden behind each piece so you can edit one layer without disturbing the others." }
    },
    {
      "@type": "Question",
      "name": "Where is Nano Banana 3 available?",
      "acceptedAnswer": { "@type": "Answer", "text": "As of December 2026 it is rolling out in the Gemini app, Google Search, Gemini Notebook, Google Flow, Google AI Studio, the Gemini API paid tier and Google Antigravity. Google says availability and specific features vary by product." }
    },
    {
      "@type": "Question",
      "name": "Does Nano Banana 3 keep characters consistent between edits?",
      "acceptedAnswer": { "@type": "Answer", "text": "Google says it keeps characters and products recognisable from scene to scene and follows a changing request across many edits while the composition stays the same." }
    },
    {
      "@type": "Question",
      "name": "What resolution does Nano Banana 3 output?",
      "acceptedAnswer": { "@type": "Answer", "text": "It produces native 1K and 2K images, with upscaling up to 4K and 8K, according to Google's announcement." }
    }
  ]
}
</script>
