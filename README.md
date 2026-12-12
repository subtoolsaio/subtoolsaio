<div align="center">

# 🎬 SubTools AIO

### Good stories deserve better subtitles.

**Subtitle, audio & video tools — all in one place.**<br>
For the little details that make a big difference on screen.

[![Visit SubTools AIO](https://img.shields.io/badge/Visit-subtoolsaio.com-E87530?style=for-the-badge&logo=googlechrome&logoColor=white)](https://subtoolsaio.com/)

![Free Tools](https://img.shields.io/badge/Free%20Tools-2E3440?style=flat-square)
![Browser Based](https://img.shields.io/badge/Browser%20Based-2E3440?style=flat-square)
![Local Processing](https://img.shields.io/badge/Local%20Processing-2E3440?style=flat-square)
![In Development](https://img.shields.io/badge/In%20Development-E87530?style=flat-square)

[The Toolbox](#-the-toolbox) · [Our Philosophy](#-what-we-care-about) · [Privacy](#-your-files-stay-yours) · [About This Repository](#-about-this-repository)

</div>

---

## 👋 A little more about us

A joke loses its punch when the subtitle arrives too late. A single broken timestamp can make an otherwise perfect file unusable. And sometimes, you just need to turn an SRT into a VTT without downloading another piece of software.

**SubTools AIO (Subtitle Tools All-in-One)** is being built for those moments. It's an independent web project bringing subtitle editing, media processing, and on-device AI into one accessible toolbox. The idea is to make fiddly jobs easier without taking control away from the person doing them.

Whether you're editing a film, preparing captions for a video, translating dialogue, or fixing subtitles for tonight's watch, there should be a simpler way to get the words where they belong.

## 🧰 The toolbox

The planned toolbox spans eleven workflows. Each brings related operations together instead of scattering them across dozens of nearly identical pages.

### 💬 Subtitle tools

| Tool | What it's designed to do |
| :--- | :--- |
| 🔄 **Subtitle Converter** | Switch subtitle formats, handle character encoding, convert batches, and flag formatting that cannot survive a conversion. |
| ⏱️ **Subtitle Synchronizer** | Shift timestamps, correct gradual drift, adjust frame-rate timing, and explore automatic alignment with speech. |
| ✏️ **Subtitle Editor** | Rewrite dialogue, split and merge cues, adjust timing, find and replace text, and preview subtitles alongside media. |
| 🩹 **Audit & Repair** | Catch overlaps, broken timestamps, duplicate cues, awkward line breaks, and reading-speed problems before export. |

### 🎞️ Audio & video tools

| Tool | What it's designed to do |
| :--- | :--- |
| 📂 **Subtitle Tracks** | Inspect, extract, add, or remove embedded subtitle tracks in supported media containers. |
| 🔍 **Subtitle OCR** | Recover editable text from image-based subtitles, such as PGS and VobSub, while retaining their timing. |
| 🎨 **Video Captions** | Style subtitles, preview their appearance, and burn captions into video. |
| 🎧 **Audio & Video** | Extract audio, convert media, trim and join clips, and adjust volume or playback speed. |

### 🌐 Language & on-device AI

| Tool | What it's designed to do |
| :--- | :--- |
| 🎙️ **Auto Subtitles** | Turn spoken audio into timestamped subtitles using local speech recognition. |
| 🌍 **Subtitle Translator** | Translate dialogue while preserving cue timing and supported formatting. |
| 🗣️ **Voice & Dubbing** | Generate speech from text or subtitles, with timing-aware voiceover and dubbing under development. |

> [!NOTE]
> This is the planned product scope, not a list of verified, live capabilities. Tools and features will be made available as their engines, browser compatibility, accuracy, and licensing are validated. Visit the website for the actual tools available.

## ✨ What we care about

- **🎯 Get the details right.** Timing, character encoding, and formatting are not afterthoughts. A useful subtitle tool should know what it can preserve and tell you when something might be lost.
- **⚡ Keep small jobs small.** Converting a text file shouldn't require loading a video-processing engine or an enormous AI model. Heavy resources should load only when the task needs them.
- **🧭 Keep people in control.** Preview changes, explain errors, make destructive actions deliberate, and keep the original file untouched.
- **🌓 Make room for different workflows.** Light and dark appearances, responsive layouts, and interfaces that work with the task rather than against it.
- **💛 Keep the tools free.** The project is designed around free access, without requiring an account to process a file.

## 🔒 Your files stay yours

A subtitle file can contain an unreleased script. An audio recording might be a private conversation. A video could be something you haven't shown anyone yet.

None of those files should need to leave your device just to get a technical job done.

SubTools AIO's processing architecture is designed around **local execution in the browser**:

- No uploading subtitles, audio, or video for processing.
- No remote AI inference or server-side processing fallback.
- No permanent storage of your input files, output files, or editing projects by the tools.
- Static engines and AI models may need to be downloaded before use; those downloads are separate from your media.

Local processing has trade-offs. Available memory, browser support, media codecs, and model size affect what a device can handle. A full-length film is a different job from a few hundred lines of text. Where a feature needs a more capable computer or has a file-size limit, we intend to say so plainly.

## 🛠️ Under the hood

The technical direction combines a shared subtitle-processing core with browser technologies such as **JavaScript, Web Workers, WebAssembly, Web Audio, WebCodecs, ONNX, and WebGPU**, where appropriate.

Rather than loading every engine on every page, individual workflows are designed to request only the resources they need. Open-source components are selected according to their capabilities and licensing terms, with attribution, notices, and source availability provided where required by the applicable licenses.

The goal isn't the longest list of supported formats or the biggest AI model. It's an output you can actually use.

## 📌 About this repository

This is the official GitHub profile repository for **SubTools AIO**. It introduces the project and its product direction. It is not a distribution of the website's application source code.

Third-party open-source components retain their respective licenses. Nothing in this profile changes those licensing terms.

---

<div align="center">

### 🎞️ One last line

*Less time fixing subtitles. More time with the stories they tell.*

**[subtoolsaio.com](https://subtoolsaio.com/)**

<sub>SubTools AIO · Subtitle Tools All-in-One</sub>

</div>
