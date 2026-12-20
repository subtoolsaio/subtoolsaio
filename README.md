<div align="center">

# 🎬 Sub Tools AIO

### Good stories deserve better subtitles.

**Subtitle, audio & video tools — all in one place.**<br>
For the little details that make a big difference on screen.

[![Visit Sub Tools AIO](https://img.shields.io/badge/Visit-subtoolsaio.com-E87530?style=for-the-badge&logo=googlechrome&logoColor=white)](https://subtoolsaio.com/)

![Free Tools](https://img.shields.io/badge/Free%20Tools-2E3440?style=flat-square)
![Local Processing](https://img.shields.io/badge/Local%20Processing-2E3440?style=flat-square)
![No File Uploads](https://img.shields.io/badge/No%20File%20Uploads-2E3440?style=flat-square)
![No Account Required](https://img.shields.io/badge/No%20Account%20Required-2E3440?style=flat-square)
![Actively Developed](https://img.shields.io/badge/Actively%20Developed-E87530?style=flat-square)

[The Toolbox](#the-toolbox) · [Our Philosophy](#what-we-care-about) · [Privacy](#your-files-stay-yours) · [Guidebook](#the-guidebook) · [About This Repository](#about-this-repository)

</div>

---

## A little more about us

A joke loses its punch when the subtitle arrives too late. A single broken timestamp can make an otherwise perfect file unusable. And sometimes, you just need to turn an SRT into a VTT without downloading another piece of software.

**Sub Tools AIO (Subtitle Tools All-in-One)** is an independent, browser-based project bringing subtitle editing, media processing, and on-device AI into one accessible toolbox. It's built for the small fixes that interrupt a good movie night and the larger jobs that take up an entire afternoon.

Whether you're editing dialogue, preparing captions for a video, organizing a season's worth of subtitles, or working across languages, the idea is the same: spend less time wrestling with files and more time getting the words where they belong.

## The toolbox

The project brings together twelve specialized workflows, from simple format conversions to advanced subtitle editing, media library organization, and local AI. Related operations belong in the same workspace rather than on dozens of nearly identical pages.

### 💬 Subtitle tools

| Tool | What it's designed to do |
| :--- | :--- |
| 🔄 **Subtitle Converter** | Convert entire batches between subtitle formats, produce multiple output formats in one run, handle character encoding, and flag information that cannot be preserved during conversion. Speaker-aware conversion is planned to preserve character labels wherever the destination format allows. |
| ⏱️ **Subtitle Synchronizer** | Fix subtitles that arrive too early or late, correct gradual timing drift, adjust frame-rate timing, and align subtitles using reference files or multiple timing points. |
| ✏️ **Pro Subtitle Editor** | Work directly with dialogue, cues, and timestamps using an interactive timeline, media previews, waveform tools, ASS styling, karaoke, and bilingual editing workflows. Dedicated merge and split workflows help combine subtitle files or divide them into smaller parts. Character labeling and speaker management are in development. |
| 🩹 **Subtitle Checker & Fixer** | Find broken timestamps, overlapping or duplicate cues, excessive reading speeds, and formatting problems. Review findings and apply appropriate repairs individually or in batches. |
| 🗂️ **Auto Subtitle Renamer** *(in development)* | Match external subtitles to their corresponding videos across folders, seasons, and inconsistent naming conventions. The design includes batch renaming, language suffixes, conflict review, missing-subtitle detection, and safeguards for original files. |

### 🎞️ Audio & video tools

| Tool | What it's designed to do |
| :--- | :--- |
| 📂 **Subtitle Extractor** | Inspect, extract, add, remove, or edit embedded subtitle tracks in supported containers. Work with multiple videos, track languages, and flags, without re-encoding video or audio during supported remux operations. |
| 🔍 **Image Subtitles to Text** | Turn bitmap subtitles such as PGS and VobSub into editable text using local OCR, review uncertain recognition results, correct text, and retain the original timing of exported cues. |
| 🎨 **Add Subtitles to Video** | Style captions, preview their appearance, and render them permanently into video. Longer, direct-to-disk exports are an experimental extension for compatible desktop browsers and media formats. |
| 🎧 **Extract & Convert Audio** | Extract audio from video, select audio tracks, convert supported audio formats, trim and join clips, and adjust volume, tempo, or pitch. AI-assisted voice and music separation extends the audio workflow. A proposed Bleep Censor feature would let users review and mask unwanted words without leaving the workspace. |

### 🌐 Language & on-device AI

| Tool | What it's designed to do |
| :--- | :--- |
| 🎙️ **Automatic Subtitle Generator** *(under validation)* | Turn speech in audio or video into timestamped subtitles using local speech recognition, without sending recordings to a remote transcription service. Multilingual recognition is part of the ongoing validation work; speaker diarization and per-cue language labels are being developed to make conversations easier to review. |
| 🌍 **Subtitle Translator** *(planned)* | Translate dialogue while retaining cue timing and supported subtitle formatting, with local translation as the intended processing model. |
| 🗣️ **Text to Speech & Voiceover** *(planned)* | Generate speech from text or subtitles on the device, with timing-aware voiceover and dubbing as development goals. Planned character-based voice assignment would allow different speakers to use different synthetic voices while retaining subtitle timing. |

> [!NOTE]
> The toolbox describes the project's product scope, including features in development, beta workflows, and planned tools. Not every capability is available publicly yet. Planned and experimental features are not promises of current availability. Visit [subtoolsaio.com](https://subtoolsaio.com/) for the current selection of tools, supported formats, and practical limits.

## What we care about

- **🎯 Get the details right.** A conversion that silently loses important styling or timing isn't a good conversion. Where a format or operation has limitations, the tool should make them clear.
- **⚡ Keep small jobs small.** Converting a text file shouldn't require loading a video-processing engine or an enormous AI model. Larger resources should load only when the task actually needs them.
- **📚 Make repetitive work less repetitive.** A hundred subtitle files shouldn't mean a hundred trips through the same dialog. Batch workflows are part of the toolbox, not an afterthought.
- **🧭 Keep people in control.** Preview changes where appropriate, explain failures, preserve originals by default, and ask for a decision when the evidence isn't good enough. Automation should save work, not create new problems to undo.
- **🌓 Let the interface serve the task.** Make everyday operations easy to find, keep advanced controls available when needed, and support responsive layouts with light and dark appearances.
- **💛 Keep the tools free.** No account, subscription, or paid processing credits are required to use the tools made available on the website.

## Your files stay yours

A subtitle file can contain an unreleased script. An audio recording might be a private conversation. A video could be something you haven't shown anyone yet.

None of those files should need to leave your device just to get a technical job done.

Sub Tools AIO is built around **local processing in the browser**:

- Subtitle, audio, video, and editing data are not uploaded for processing. Neither are task filenames, file paths, or media metadata.
- There is no remote AI inference or server-side processing fallback for tool operations.
- The tools do not retain task inputs, outputs, or editing projects in persistent browser storage. Saving or exporting files to your own device is separate from automatic storage by the website.
- Static engines, language resources, and AI models may need to be downloaded before use. Reusable resources and interface preferences may be cached separately from your task data.

Local processing doesn't mean the website makes no network requests. Page resources, runtime downloads, and applicable website services, including advertising or consent mechanisms, are separate from media processing. See the [Privacy Policy](https://subtoolsaio.com/privacy-policy/) for details.

There are practical trade-offs, too. Available memory, browser capabilities, codec support, model size, and storage permissions all affect what a device can handle. A full-length film is a different job from a few hundred lines of text. File-size limits and compatibility requirements matter more than impressive-sounding promises.

## The Guidebook

A format conversion may take a few clicks. Fixing gradual subtitle drift or understanding the difference between a selectable subtitle track and burned-in captions takes a little more context.

The **Sub Tools AIO Guidebook** is the companion to the toolbox, bringing together practical instructions, workflow explanations, format details, and troubleshooting guidance. It's there to help you understand not only which buttons to press, but which approach makes sense for the job.

[Explore the Guidebook →](https://subtoolsaio.com/guidebook/)

## Under the hood

Sub Tools AIO combines subtitle-processing components with browser technologies such as **JavaScript, Web Workers, WebAssembly, Web Audio, WebCodecs, and ONNX Runtime**, where appropriate.

The technical approach is to use task-specific engines and load them on demand, keep computationally intensive work off the main thread where practical, and avoid reading entire media files into memory when a compatible streaming approach can do the job. Selected workflows use or are being extended with local file access and direct-to-disk output, subject to browser support and validation.

Open-source components are chosen for their technical suitability and licensing terms. Existing, well-tested implementations are preferred over reinventing parsers, renderers, or media engines without good reason. Runtime assets are versioned, with integrity checks for the components that use the shared runtime loader.

A separate speaker diarization prototype combines Sherpa-ONNX, Pyannote segmentation, and CAM++ speaker embeddings. It has undergone initial browser inference tests, but long-form speaker consistency, model licensing verification, and production integration remain open. The design uses on-demand model loading, chunked static assets, integrity checks, and a dedicated worker rather than replacing the existing speech recognition engine.

The goal isn't the longest list of supported formats or the biggest AI model. It's an output you can actually use.

## An evolving toolbox

Development is guided by real problems: subtitles that gradually fall out of sync, image-based tracks that need to become editable text, video collections with filenames that refuse to agree, and media tasks that are inconvenient on ordinary hardware.

New work includes safer subtitle matching and batch renaming, broader media compatibility, and on-device language and speech workflows.

One direction is to make subtitles more useful than a sequence of timed text. Speaker labels and language metadata could travel from transcription to editing, format conversion, and eventually character-based dubbing. A character should remain recognizable even when the conversation switches languages, and users should be able to correct an uncertain assignment without rewriting the dialogue.

Other research directions include recognizing subtitles burned into video frames, reviewing and censoring unwanted words in recordings, and handling longer media with bounded memory. These are extensions of existing workflows, not reasons to create another collection of nearly identical tools. Features move from research and implementation to public availability only after the relevant engine, output quality, browser behavior, data safety, and licensing checks are satisfied.

## About this repository

This is the official GitHub profile repository for **Sub Tools AIO**. It introduces the project, its philosophy, and its product direction. It is not a distribution of the website's application source code.

Third-party open-source components retain their respective licenses. Applicable notices, attribution, and corresponding source are provided where required by those licenses. Nothing in this profile changes their licensing terms.

For project questions, feedback, or bug reports, contact [contact@subtoolsaio.com](mailto:contact@subtoolsaio.com). When reporting a problem, browser details, the operation involved, and a description of what happened are a useful starting point. Please avoid sending private or copyrighted media unless you have permission to share it.

---

<div align="center">

### 🎞️ One last line

*Less time fixing subtitles. More time with the stories they tell.*

**[subtoolsaio.com](https://subtoolsaio.com/)**

<sub>Sub Tools AIO · Subtitle Tools All-in-One</sub>

</div>
