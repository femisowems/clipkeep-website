<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/layered-k-lockup-reversed-580.png">
  <img alt="ClipKeep" src="https://raw.githubusercontent.com/femisowems/clipkeep/main/docs/layered-k-lockup-580.png" width="420">
</picture>

# Everything you copy, kept.

**ClipKeep is a native macOS clipboard manager with an Android & iOS companion — searchable history, OCR, boards, snippets, and cloud sync. Nothing you copy is ever lost again.**

[![Version](https://img.shields.io/badge/version-v2.25.1-387A6F)](https://github.com/femisowems/clipkeep/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-native-387A6F)](https://github.com/femisowems/clipkeep)
[![Android](https://img.shields.io/badge/Android-companion-387A6F)](https://github.com/femisowems/clipkeep-mobile)
[![iOS](https://img.shields.io/badge/iOS-companion-387A6F)](https://github.com/femisowems/clipkeep-mobile)
[![Live Site](https://img.shields.io/badge/live-clipkeep.starterdev.com-387A6F)](https://clipkeep.starterdev.com)

[**🌐 Visit the live site**](https://clipkeep.starterdev.com) · [**⬇️ Download for Mac**](https://github.com/femisowems/clipkeep/releases/latest)

<img alt="ClipKeep in 10 seconds" src="https://raw.githubusercontent.com/femisowems/clipkeep/main/clipkeep-what-is.gif" width="720">

*ClipKeep in 10 seconds*

</div>

---

## ✨ Highlights

| | |
|---|---|
| 🔍 **Searchable history** | Every text, link, image, colour, and file you copy — kept, searchable, and one keystroke away. |
| 🖼️ **OCR built in** | Text inside images is recognised automatically, so a screenshot becomes searchable, copyable text. |
| 📌 **Boards** | Pinboards for the clips you keep coming back to — organise once, paste forever. |
| 🧩 **Snippets** | Reusable templates with `{placeholders}` and fill-ins — type the template, fill the blanks, paste the finished text. |
| 🔒 **Secret detection** | Passwords and sensitive clips are detected and auto-expire, so they never linger in your history. |
| 📚 **Paste Stack** | Queue up several clips and paste them through in order — made for form-filling and repetitive work. |
| ⌨️ **⌘⇧V quick paste** | The panel lives at your fingertips: summon it, pick a clip, and you're back where you were. |
| 🎨 **Four themes** | Warm Tint, Midnight, Ember, and Lagoon — the panel looks at home on any desktop. |
| ☁️ **Cloud sync** | Mac, Android & iOS stay in step — copy on one device, paste on another. |
| ✅ **Verified updates** | The self-updater checks a SHA-256 checksum on every download before it installs. |

## 🔗 Links

- **Live site** — [clipkeep.starterdev.com](https://clipkeep.starterdev.com)
- **Download for Mac** — [latest release (v2.25.1)](https://github.com/femisowems/clipkeep/releases/latest)
- **Mac app** — [femisowems/clipkeep](https://github.com/femisowems/clipkeep)
- **Mobile (Android & iOS)** — [femisowems/clipkeep-mobile](https://github.com/femisowems/clipkeep-mobile)
- **Privacy** — [clipkeep.starterdev.com/privacy](https://clipkeep.starterdev.com/privacy)

---

## About this repo

This repo holds the production marketing site for ClipKeep — a plain static site (a single `index.html` plus `assets/`, HTML/CSS/JS, no build step, no framework; fonts self-hosted, zero external requests).

- **Design:** one dual-theme site that follows the visitor's system theme (`prefers-color-scheme`) — **Midnight** (dark, cinematic, glowing teal) in dark mode and **Lagoon** (light, editorial, off-white with mustard highlights) in light mode, decided by Femi on **Dec 9, 2026**. Both halves share the same sections and copy: floating clip cards, a live auto-typing search demo, count-up stats, and the panel showcase with its four-theme switcher. The header lockup swaps with the theme too — the standard two-tone lockup on light, the reversed all-white-word lockup on dark.
- **Hosting:** Vercel, connected to this GitHub repo — pushes to `main` deploy to production automatically. Domain `clipkeep.starterdev.com`; DNS for `starterdev.com` is managed on Cloudflare, with the `clipkeep` record pointing at Vercel.
- **Redeploy:** push to `main` — that's it. To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
- **Brand:** the Layered K lockup; on dark backgrounds the reversed lockup (all-white wordmark) is the correct form, and is what the site header uses.

<div align="center">

Built by **Femi Sowemimo · StarterDev**

*Everything you copy, kept.*

</div>
