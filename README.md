# 🎨 Universal Content Generator

**Turn any project's visual identity into ready-to-post social content — right in your browser, zero install, zero backend.**

One HTML file. Four generator modes. A full theme engine with hex colors, custom fonts, and adjustable sizing. Export PNG, JPEG, or animated GIF, sized for X/Twitter in landscape, square, or portrait — all client-side, nothing ever leaves your browser.

<p align="center">
  <img alt="static badge" src="https://img.shields.io/badge/type-single--file%20HTML-black?style=flat-square">
  <img alt="static badge" src="https://img.shields.io/badge/dependencies-none%20to%20install-black?style=flat-square">
  <img alt="static badge" src="https://img.shields.io/badge/backend-none-black?style=flat-square">
  <img alt="static badge" src="https://img.shields.io/badge/license-MIT-black?style=flat-square">
</p>

---

## Why this exists

Every project ends up needing the same thing: a steady stream of branded images for announcements, memes, quotes, and collab posts. Hiring a designer for every post doesn't scale, and generic template sites don't match your actual brand. This tool replaces a fixed template with a **theme engine** — define your look once, reuse it forever, across four different kinds of content.

## ✨ Four generator modes

| Mode | What it's for |
|---|---|
| **Post Card** | Announcements, tips, milestones, quotes, reminders — tag chip, eyebrow, headline, body, optional stat |
| **Quote Maker** | Just text — a big quote with a decorative mark and an attribution line |
| **Meme Maker** | Upload multiple images, each individually sized/positioned, with classic or fully custom captions |
| **Collab / Collaboration** | Multiple people's photos in one graphic — circle/square avatars, adjustable spacing, name labels |

## 🎨 Theme engine

- **4 built-in presets** to start from — Neo-brutalist (hard shadows, sharp corners), Soft minimal (rounded, blurred shadow), Dark mode, Editorial (serif headline) — or go fully custom
- **Every color** (background, card surface, text, muted text, accent, border) has both a color-picker swatch *and* a hex text input, kept in sync
- **11 font choices** — System sans, Manrope, Inter, Poppins, Arial, Helvetica, Georgia, Times New Roman, Courier New, Verdana, Trebuchet MS — set independently for headline, body, and label/mono text
- **Independent text-size sliders** for headline, body, and label text (0.7×–1.5×)
- **Border weight, corner radius, shadow style** (hard offset / soft blur / none), and **background pattern** (grid / dots / none)
- **Show/hide the card surface** entirely — turn it off to let content (especially meme images) fill more of the frame, edge-to-edge
- **Animated shimmer sweep** with an intensity toggle (Off / Subtle / Bold)
- **Save your theme as JSON** — one click to copy, paste it back in on your next project for an exact match

## 🖼️ Meme Maker details

- Upload as many images as you want (up to 6), each with its own **Size**, **Position X**, and **Position Y** sliders — nothing gets auto-cropped, the whole photo always shows
- Image **border weight** and **corners** (sharp / rounded / circle), shared across all images in the frame
- Optional **colorful animated shimmer** — a rotating rainbow ring around each image
- Top/bottom captions with a one-click **classic meme style** (white text, black outline, Impact-style font) or fully custom **font, color, and size**

## 👥 Collab / Collaboration details

- Set the number of people (1–8) — upload+name fields generate automatically
- Each person gets **Photo zoom**, **Pan X**, and **Pan Y** sliders to reframe their photo inside its avatar shape
- **Avatar shape**: circle, square, or rounded square
- **Layout**: side-by-side, overlapping stack, or Venn-style blended overlap
- **Spacing slider** (0–100%) controls how tight or spread apart the group is, independent of the layout choice
- Missing photos fall back to a colored circle with the person's initial
- Each avatar gets its own animated shimmer ring, phase-offset so they pulse in sequence

## 📐 Formats

Landscape (1200×675), Square (1080×1080), Portrait (1080×1350) — same theme and content, three export shapes.

## 🚀 Quick start

### Desktop
Download `content-generator.html` and open it in any modern browser — no build step, no install.

### iPhone / mobile
Local `.html` files don't reliably run their JavaScript when opened straight from the Files app on iOS. Host it as a real URL instead:

1. Push `content-generator.html` to a **public** GitHub repo (web upload UI, no CLI needed)
2. Open the file in the repo, click **Raw**, copy that URL
3. Prepend `https://htmlpreview.github.io/?` to it, e.g.:
   ```
   https://htmlpreview.github.io/?https://raw.githubusercontent.com/USERNAME/REPO/main/content-generator.html
   ```
4. Open that link in **Safari**

On iOS, tapping Download PNG/JPEG/GIF opens the image in a new tab — long-press it and choose **Save to Photos**. The tool detects iOS automatically and shows this reminder on-screen.

### Android
Any modern mobile browser (Chrome, Firefox, Samsung Internet) can open the file directly or via the same hosted-URL approach above. Downloads save to the device's normal Downloads/Photos flow without the extra long-press step iOS requires.

## 🛠️ Built with

Vanilla HTML, CSS, and JavaScript — no framework, no bundler. GIF encoding via [gif.js](https://github.com/jnordberg/gif.js), fully embedded in the file itself (no external network calls needed for export — everything works offline once the page has loaded).

## 📄 License

MIT — use it, fork it, brand it, ship it.
