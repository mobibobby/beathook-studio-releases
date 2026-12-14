<p align="center"><img src="assets/icon.png" width="98" alt=""></p>
<h1 align="center">BeatHook Studio</h1>
<p align="center"><strong>Find the hook. Cut on the beat. Hear the loop.</strong><br>
An experimental Mac editor for songs, interviews, field recordings and audio from video.</p>
<p align="center"><a href="https://github.com/mobibobby/beathook-studio-releases/releases/latest"><strong>Download for Mac ↗</strong></a>　 ·　 <a href="TUTORIALS.md">Try the demo song</a>　 ·　 <a href="#requirements">Check your Mac</a></p>

<p align="center">Apple Silicon　 ·　 macOS 14+　 ·　 Unsigned preview　 ·　 On-device processing</p>

![Afterglow in BeatHook Studio. The orange selection spans eight bars from 16 to 32 seconds. The chord lane follows the playhead and two clips are saved in Segments.](assets/editor.png)

**Hear what you're looking at.** [Download Afterglow, a 48-second practice track](https://raw.githubusercontent.com/mobibobby/beathook-studio-releases/main/assets/Afterglow.wav) and [recreate the orange loop](TUTORIALS.md#1-cut-the-eight-bar-hook). The melody enters at 00:16. The same four chords come around twice before the melody drops out at 00:32.

## New in 0.8.0

Playback, recording detection, Snap preferences and project recovery are now handled by separate parts of the app. Your editing workflow stays the same. Open existing v1 projects directly without conversion.

## New in 0.7.2

Portable project headers omit source paths. [Re-save older projects safely](TUTORIALS.md#move-a-project-safely). Portable projects include full audio and may contain tags. Share a clip to send only an excerpt.

## New in 0.7.1

**↓ Export → Audio settings → Preview → Share or Save As**

Adjust sample rate, channels, AAC bitrate, fades and peak level. [Try an export or align the grid](TUTORIALS.md#preview-a-custom-export).

Automatic detection now samples more of the middle of longer tracks and checks for a steady pulse in uncertain cases. **Snap → Alignment** lets you line up bars, beats or time intervals with the clip start.

## Share a clip

**Speed** now sits next to **Play Track**. It changes listening speed only.

| In Segments | What happens |
|---|---|
| **↑ Share** | Send just the saved clip as M4A via AirDrop, Messages or another available macOS service. |
| **↓ Export** or **⌘E** | Choose one of eight presets, then **Share** or **Save As**. |
| **⇧⌘E** | Export all saved clips to a folder using one preset. |

[Try sharing the demo hook](TUTORIALS.md#share-a-clip)

## Working with speech or sound effects?

The menu beside the filename shows **Music**, **Speech** or **General Audio**. BeatHook checks short excerpts on your Mac. Mixed recordings can fool detection. Click the type to override it and save the project to keep your choice.

[Trim an interview or sound effect →](TUTORIALS.md#7-trim-an-interview-or-sound-effect)

## What can I make?

| | Start here | Take it further |
|---|---|---|
| **A hook** | Magic Hooks ranks up to three passages by rhythm, energy and contrast. Picks follow time order. ★ marks the best score. Hover to see why. | Compare 15 or 30 seconds with 8, 12 or 16 bars. Detected sections and phrases help guide picks. |
| **A practice loop** | Drag the grips, snap to beats or bars and loop the selection at half speed. | Compare Smooth, Beat and Bar in Loop Join. Listen across the seam before moving Out. |
| **A ringtone** | Pick a start and export up to 30 seconds with softened edges. | Choose M4R for iPhone or M4A for Android. Your longer clip stays intact. |
| **A set of samples** | Smart Split finds quiet gaps. Keep just the parts you like. | Rename clips inline, undo up to five saved changes per clip and batch-export 24-bit WAV or AAC M4A. |
| **A listening study** | Inspect BPM, possible keys and estimated chords. Click a chord to select its range. | Explore meter, sections and phrases on supported Macs. Tap a tempo or set a custom grid. |
| **Audio from video** | Drop a local video to open its first audio track. | Export the soundtrack or cut it into clips. The original video stays untouched. |

**Keep the edit, decide later.** Save a linked `.beathook` project or embed the audio in a portable copy for another Mac. Editing and analysis run locally. Sharing sends the rendered clip to the service you choose. No account or cloud upload is needed.

## Requirements

| | What you need |
|---|---|
| Mac | Apple Silicon (M1 or newer). Check **Apple menu → About This Mac → Chip**. Intel builds are unavailable. |
| System | macOS 14 Sonoma or later. The 0.8.0 build was tested on macOS 27. Earlier versions still need hardware testing. |
| Music analysis | Local tempo, key, chord estimates and hook ranking work without Apple Music Understanding. **macOS 27+** adds detected beats, bars, sections, segments, phrases and predominant key where available. Meter is estimated from detected beats and bars. |
| Audio | Local files your Mac can decode, including WAV, M4A, MP3 and FLAC. Codec support varies. |
| Video | Try MP4, MOV or M4V with AAC audio. WebM, MKV, AVI, MPEG and 3GP may need an existing FFmpeg installation. Protected media and streaming links are unsupported. |
| Storage | Allow about 23 MB per minute for temporary audio from 48 kHz stereo video, plus a similar amount for a portable copy. Leave space for exports. |

No Xcode or separate model download is required. Treat musical labels as listening suggestions, especially with dense arrangements or changing meter.

## Install

1. Open **[Latest release](https://github.com/mobibobby/beathook-studio-releases/releases/latest)** and expand **Assets**.
2. Download the file ending in **arm64.pkg**. The adjacent **.sha256** file contains its checksum. The source archives contain this guide and demo assets.
3. Double-click the package → **Continue** → **Install**. Open **BeatHookStudio** from Applications.

> [!IMPORTANT]
> The preview installer is unsigned and unnotarized. macOS may block it. If it does, leave security settings in place and wait for a signed release.

## Feedback & support

BeatHook Studio is experimental. [Search existing reports](https://github.com/mobibobby/beathook-studio-releases/issues) or choose a form below.

| 🐛 [Report a bug](https://github.com/mobibobby/beathook-studio-releases/issues/new?template=bug.yml) | 💡 [Request a feature](https://github.com/mobibobby/beathook-studio-releases/issues/new?template=feature.yml) | 💬 [Share feedback](https://github.com/mobibobby/beathook-studio-releases/issues/new?template=feedback.yml) |
|---|---|---|
| What happened and how to reproduce it | What you want to do and why | What felt easy or confusing |

**Public reports** show your GitHub username and anything you submit. Use the demo track and describe the steps in text. Leave out names, contact details, file paths, screenshots, logs, recordings and project files.

Opening a form from Help (0.6.6+) sends the app and macOS versions to GitHub in the link, even if you never submit. Use the links above to enter versions manually. [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

**Security or privacy concern?** [Report privately](https://github.com/mobibobby/beathook-studio-releases/security/advisories/new). Please omit actual personal data and secrets.

## Learn by doing

[Cut eight bars](TUTORIALS.md#1-cut-the-eight-bar-hook) · [Compare hook picks](TUTORIALS.md#2-compare-magic-hooks) · [Make a ringtone](TUTORIALS.md#3-make-a-ringtone) · [Extract audio](TUTORIALS.md#4-take-a-soundtrack-from-video) · [Practice chords](TUTORIALS.md#5-practice-a-chord-change) · [Save and export](TUTORIALS.md#6-save-a-project-and-export-a-set)

Press **⌘?** in the app for searchable help and an interactive trim exercise. Choose **Settings → Appearance** for System, Light or Dark.

<details>
<summary><strong>Uninstall and recovery</strong></summary>

Quit BeatHook Studio and move the app from Applications to Trash. Your projects, media and exports remain. Preferences and the package receipt may remain too. If you want to clear the recovery snapshot, save your project first, quit, then remove only <code>~/Library/Application Support/BeatHookStudio/Session.json</code>.

</details>

[Release notes and checksums](https://github.com/mobibobby/beathook-studio-releases/releases) · [Feedback & support](#feedback--support)

This public repository hosts installers, guides and demo assets. The app source is maintained separately.
