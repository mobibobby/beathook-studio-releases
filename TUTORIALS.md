[← BeatHook Studio](README.md)　 /　 [Download the app](https://github.com/mobibobby/beathook-studio-releases/releases/latest)

# Make your first loop

[**Download Afterglow.wav**](https://raw.githubusercontent.com/mobibobby/beathook-studio-releases/main/assets/Afterglow.wav)　 ·　 48 seconds　 ·　 120 BPM　 ·　 4/4　 ·　 A minor

This original practice track was made for these exercises. If it opens in a player, save the audio file to your Mac. Drop it into BeatHook Studio.

![Afterglow waveform with the melody highlighted between 16 and 32 seconds](assets/map.svg)

## 1. Cut the eight-bar hook

1. Play the track. Listen for the drums at **00:08** and the higher melody at **00:16**.
2. Choose **Snap → Bar**. If the grid looks different, click **BPM**, set **120 BPM** and **4 beats/bar**, then **Apply**.
3. Drag across the waveform from **00:16** to **00:32**. For an exact finish, set **Length → 8 bars** after positioning In.
4. Turn **Loop** on and press **Play Clip**. Check that the melody comes back on the first beat. At this tempo the duration reads **00:16.000 · 8 bars**. Change Snap to Beat to see 32 beats.
5. Click **Add Clip**, click its name in Segments, type **Main hook** and press **Return**. Click the row’s **✓** to keep the revision. Press **⌘S** to save.

![BeatHook Studio in System appearance with the Main hook selected and the intro saved separately](assets/system.png)

To recreate the second clip, choose **New Clip**, select **00:00–00:08**, click **Add Clip** and name it **Intro**. Your list order may differ.

**Hear the seam.** Open **Loop Join → Original**. Compare **Suggested** in Smooth mode for a tiny trim of up to 50 ms. Beat and Bar can remove more to match In’s position in the rhythm. An exact loop may have no trim available. Choose **Cancel** to keep all eight bars or **Apply Out** to accept a change.

**Try an edit.** Select Main hook. With Bar snapping on, move the playhead between two marks and press **I**. In moves exactly to the playhead. **+** extends to the previous bar and **−** shortens to the next. At Out, the directions reverse.

Use **×** to revert pending edits or **✓** to save a revision. Undo and Redo appear after your first saved change. Each clip keeps five previous revisions in the project. Saving a different edit after Undo clears Redo.

## 2. Compare Magic Hooks

**Magic Hooks → click a time → Play Clip**

The first search on a new song uses 15 seconds. On our test Mac, Afterglow returned **00:08** and **00:28**. Listen to how the first pick builds into the melody while the second crosses the breakdown. Suggestions can vary.

- Times run from earliest to latest. ★ marks the highest score. Hover for rank and reasoning. The filled button matches your selection.
- Choose **8 bars** in the Magic Hooks row. Picks refresh automatically. **Length** changes the current selection instead.
- Click **Add Clip** only for a pick you want to keep. For a spoken recording, try **Smart Split** to find quiet gaps.

## 3. Make a ringtone

Select **Main hook** → click **↓ Export** beside its name → choose a ringtone preset → **Save As** or **Share**.

| Phone | File | Next step |
|---|---|---|
| iPhone | M4R | For the GarageBand option in [Apple’s ringtone guide](https://support.apple.com/en-us/118402), export the clip as WAV instead and open it from Files in GarageBand. |
| Android | M4A | Transfer the file to your phone and [set it as a ringtone](https://support.google.com/files/answer/10018943). |

Both ringtone presets take up to 30 seconds from In. For a longer selection, audition the first 30 seconds before exporting. Setting the tone on the phone is a separate step and has not been tested on hardware.

## 4. Take a soundtrack from video

Drop an MP4 or MOV you have permission to use. Wait for the waveform. Press **⌘E** before selecting a range to export the full first audio track. To save highlights, select each passage and click **Add Clip**, then **⇧⌘E**.

If a video fails to open, check that it contains unprotected audio. Try MP4 with AAC audio. For other codecs the app can use FFmpeg already installed at `/opt/homebrew/bin/ffmpeg` or `/usr/local/bin/ffmpeg`.

## 5. Practice a chord change

Click **Chords** above the playback controls. Follow **Am → F → C → G** on Afterglow. Click a chord block to draft its range. Turn on **Loop**, set **Speed** beside **Play Track** to **0.5×** and play the clip. Speed affects listening only.

Choose **Snap → Chord** and **Play Track** to move between changes with **J** and **L**. On macOS 27+, try **Structure → Phrases** and click a phrase to hear a longer passage. **Snap → Phrase** makes J and L follow phrase boundaries. A question mark marks an inferred section label.

## 6. Save a project and export a set

| Goal | Action |
|---|---|
| Move a clip intact | Drag its title. Use ← or → to shift one Snap step. |
| Trim by ear | Drag the playhead, then press **I** for In or **O** for Out. Hold Shift while dragging an edge to ignore Snap. |
| Focus on a short edit | Zoom in and choose **Center Clip**. **Fit** restores the full track. |
| Keep working tomorrow | **⌘S** saves the project. Keep the source file in place for linked projects. |
| Move to another Mac | **⇧⌘S → Portable** embeds the audio in one .beathook file. Open it with **⌘O**. |
| Export every saved clip | **Save clip ✓ → ⇧⌘E**. Choose WAV for further editing or M4A for smaller files. |

**Playback shortcuts**　 J back · K play/pause · L forward · ⇧L loop · Space play/pause · ⇧Space switch track/clip

Press Return after editing a name. J and L need a Snap interval and stay within the active track or clip. For a safe practice area, open **⌘? → Your first clip**.

## 7. Trim an interview or sound effect

![Speech mode with time-based snapping, Smart Split and speed controls](assets/speech.png)

1. Open a local recording. If the type beside the filename is wrong, choose **Speech** for dialogue or **General Audio** for other sounds.
2. Try **Smart Split** to find pauses. Click a part to preview it. If no gaps appear, drag across the waveform.
3. Choose **Snap → 100 ms** for fine adjustments. Use **J / K / L** to step back, play or pause, and step forward. **I / O** aligns each edge exactly to the playhead.
4. Click **Add Clip** and export the clip from its row. **⌘S** saves your project and recording type preference.

Speech and General Audio hide musical controls. A musical Snap setting uses 1 second instead. Loop Join keeps Smooth. Pick **Music** to get beat, bar, chord, structure and hook tools back, or **Automatic** to use local detection.


## Share a clip

1. Open the practice track, select **00:16–00:32** and click **Add Clip**.
2. Check the clip name. It becomes the filename. Save pending changes with **✓**.
3. Click **↑ Share**. Choose AirDrop and a nearby device, or try another available service. Cancel to send nothing.

For a different format, click **↓ Export** → choose a preset → **Share** or **Save As**.

| Goal | Preset | Result |
|---|---|---|
| Message | Quick Share | M4A · 192 kbps stereo |
| Listen | High Quality | M4A · 256 kbps stereo |
| Edit | Studio Quality | WAV · 24-bit PCM |
| Keep a lossless copy | Apple Lossless | M4A · ALAC |
| Send dialogue | Voice | M4A · 96 kbps mono |
| Reduce clicks | Loop | WAV · brief fades, same duration |
| iPhone | iPhone Ringtone | M4R · first 30 seconds at most |
| Android | Android Ringtone | M4A · first 30 seconds at most |

Quick Share and High Quality use 128 kbps for mono. A loop still needs matching musical endpoints. Listen with **Play Clip → Loop** before exporting.

Sharing creates a local temporary copy of the chosen range, including when you cancel. BeatHook removes expired copies after 24 hours while running or on a later launch. Your chosen service handles delivery.

## Preview a custom export

1. Select a saved clip → **↓ Export** → **High Quality**.
2. Expand **Audio settings**. Try **48 kHz**, **Stereo**, **192 kbps**, then add a **0.5 s** fade out.
3. Lower your listening volume before trying **Normalize peak to −1 dBFS**. This adjusts the highest sample before encoding. Quiet recordings can get much louder.
4. **Preview** → adjust → **Preview** again → **Share** or **Save As**.

| Control | What to expect |
|---|---|
| Sample rate | Source, 44.1 kHz or 48 kHz |
| Channels | Preset default, mono or stereo |
| AAC bitrate | Target only. WAV and Apple Lossless have no bitrate picker. |
| Fades | Applied inside the clip. Long fades can overlap. Loop and ringtone presets keep at least 8 ms of smoothing on ordinary clips. |
| Reset | Return to preset defaults. Changing preset or reopening Export also resets adjustments. |

Preview plays a temporary render at normal speed. The row’s quick Share and Export All keep preset defaults.

## Align the grid by ear

**Snap → Bar → Shift-drag the left handle onto a downbeat → Snap → Alignment → Align bars to clip start**

The clip stays put. BeatHook uses that instant as a fixed reference for the grid, even if you later move the handle. This can drift on live music. Reopen **Alignment** to restore automatic timing or the default grid for a manual tempo.

**Example** · At 120 BPM in 4/4, aligning to 00:03.250 puts the next bar at 00:05.250. With **1 sec** selected, the next mark is 00:04.250. **Align to track start** resets timed steps to zero.

Chord, Section and Phrase follow detected changes directly. Snap Off has no grid.

## Move a project safely

**Portable privacy** · Open an older portable project → **⇧⌘S** → check **Portable** → choose a neutral filename → save a new copy. Reopen it before moving it to another Mac. From 0.7.2 the new header omits the original path. Existing copies remain unchanged.

Portable includes the entire recording, any embedded audio tags, clip names and history. To send just one excerpt, use **Segments → Share**. Linked projects still store a local file location.
