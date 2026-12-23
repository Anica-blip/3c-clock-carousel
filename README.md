# 🎠 3C Clock Carousel

> ⚖️ This repository is protected under a binding [Legal Disclaimer](./LEGAL_DISCLAIMER.md) that governs all use, cloning, and forking from the date of inception. Please read before use.

> A 3C Thread To Success™ Cooking Lab open-source tool. Animate uploaded card images in a vertical clock-rotation carousel sequence, mix the result with audio, and export it as a video — ready for conversion to MP4 for social media and content production.
> Live at [anica-blip.github.io/3c-clock-carousel](https://anica-blip.github.io/3c-clock-carousel/) (owner sign-in).

---

**⚠️ Intellectual Property Notice**
This repository is open source under the MIT License — the code skeleton is free to clone and adapt.
The 3C Thread To Success™ brand, including its name, structure, characters (Caelum, Aurion, Jan, Casey, Anica), persona system (Falcon, Panther, Wolf, Lion), philosophy, and overall ecosystem identity remains the intellectual property of the creator and is **not** included in this license.
Commercial use of the brand or replication of the ecosystem identity is not permitted without permission.

---

## 🎭 The 3C Ecosystem

This project is part of a larger system built around five core identities:

**Aurion** → Engagement & Experience — 3C Mascot, community voice, diamond-energy guide
**Caelum** → Structure & Direction — Chief Advisor, PR Manager, Brand Integrity Officer
**Jan** → Clarity & Support — Writing Director, Lifeline Mentor & Anchor
**Casey** → Story & Play — Creative Director, Lifeline Playmaker & Ace Maven
**Anica (Founder)** → Authority & Vision — Systems Strategist, Project Architect, the Chef

Together, they create a balanced environment for growth, learning, and progression.

---

## 🎠 What Is 3C Clock Carousel?

An owner-only tool with two tabs, **Carousel** and **Mixer**. Everything happens in the browser: pictures, video and audio are never uploaded anywhere.

### ✨ Carousel tab

- **Drag & Drop Upload** — upload multiple card images at once
- **Drag-to-Reorder** — rearrange card sequence directly in the upload panel
- **Clock Carousel Animation** — 2 cards visible at a time; front card pops up on entry, shifts back as the next card rises
- **Timing Controls** — card display duration, transition speed, and export loop count
- **Background Controls** — set a custom background colour or enable a transparent background for compositing
- **WebM Export** — records the animation with the browser's native `MediaRecorder` API and downloads `3c-clock-carousel.webm`
- **Watermarked** — "3C Thread To Success™ · Cooking Lab" is drawn into every export

### 🎬 Mixer tab

- Load a video (`.webm` or `.mp4`) and an audio file (`.mp3`, `.wav` or `.m4a`)
- **Audio Volume**, **Audio Start** (0 to 10 seconds) and **Loop Audio** controls
- **Preview Mix**, then **Export Video**, which downloads `3c-carousel-mix.mp4` or `3c-carousel-mix.webm`, depending on what the browser can record
- A **Convert File Format** button opens freeconvert.com in a new tab

---

## 🖥️ Usage

1. Open the live address and sign in with GitHub (the owner's account only)
2. **Carousel tab:** upload 2 or more portrait card images, drag the thumbnails into order, adjust timing and background
3. Click **▶ Play** to preview the animation
4. Click **⬇ Export WebM** to record and download the video
5. **Mixer tab (optional):** load the exported video and an audio file, set the controls, preview, then **⬇ Export Video**

### Converting WebM → MP4

The carousel export is a `.webm` video. To convert:

- **[HandBrake](https://handbrake.fr/)** (free, GUI) — recommended for quick conversions
- **FFmpeg** (CLI): `ffmpeg -i 3c-clock-carousel.webm -c:v libx264 output.mp4`
- **[CloudConvert](https://cloudconvert.com/)** — browser-based, no install

---

## 🌐 Browser Compatibility

| Browser | Preview | Export (WebM) |
|---------|---------|---------------|
| Chrome  | ✅      | ✅            |
| Edge    | ✅      | ✅            |
| Firefox | ✅      | ✅            |
| Safari  | ✅      | ❌ Not supported |

> Safari does not support `canvas.captureStream()`. Export will show an error on Safari. Use Chrome or Edge for the full workflow.

---

## 📁 File Structure

```
3c-clock-carousel/
├── index.html                       Main application (Carousel and Mixer tabs)
├── login.html                       Owner sign-in page
├── auth-guard.js                    Owner-only guard for index.html
├── app.js                           Carousel: animation, upload, and export logic
├── mixer.js                         Mixer: video and audio merge and export
├── style.css                        Styles and layout
├── fonts.css                        Self-hosted font (sign-in page)
├── fonts/                           Open Sans (woff2)
├── favicon.png                      Tab icon
├── 3C Thread To Success logo.png    Logo on the sign-in page
├── LICENSE
├── LEGAL_DISCLAIMER.md
├── README.md
└── SETUP.md
```

## ⚙️ How It Is Built

| Part | What |
|---|---|
| Front end | Plain HTML, CSS and JavaScript, no build step. Canvas API (animation), MediaRecorder API (recording), Web Audio API (Mixer), File API (local files) |
| Files | None stored anywhere. Pictures, video and audio are read in the browser and exports are saved to the device |
| Worker | None |
| Database | None |
| Sign-in | GitHub sign-in through Supabase, owner only |
| Hosting | GitHub Pages |

Names only here. Every address and step is in [SETUP.md](SETUP.md).

## 🔐 Security and Privacy

- **Who can use it:** only the owner. Signing in with GitHub is not enough on its own: after sign-in the app asks Supabase whether the account is the owner, and signs any other account out. If the check cannot be made, the page stays hidden.
- **Your files stay on your device.** Nothing you load or export is sent to a server.
- **No secrets** are kept in this repository. The only key in the code is Supabase's public key, which is public by design.
- **No outside font service:** the sign-in page uses a font served from this repository. The app loads the Supabase sign-in library from jsDelivr.

## 📖 Documentation

- [SETUP.md](SETUP.md) — every connection and step to run, change or move this app
- [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md)
- [LICENSE](LICENSE) — MIT

---

## 🎨 Credits

*Designed and Built with ❤️ by Claude (Anthropic) × Chef Anica · 3C Thread To Success™ Cooking Lab* 🧪👨‍🍳

*"Think Smarter, Not Harder — Zero Shortcuts"*

---

## 👤 Creator

**Anica-blip ("Chef")**
Founder of 3C Thread To Success™ ("Cooking Lab")
Independent Creator | Community Builder

---

## 🧠 Philosophy

*"Think it. Do it. Own it."*

This project was built from vision, persistence, and a commitment to creating meaningful and structured experiences — even with minimal resources. The Clock Carousel exists so that a set of cards can become a moving piece of content in minutes.
