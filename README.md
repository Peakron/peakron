# Peakron · AI Funscript Generator, Editor & Player

[Peakron](https://peakron.net/) is an AI-powered funscript generator, editor, and player for 2D and VR videos, supporting local and cloud processing, single-axis and 6-axis motion, and synchronized device playback.

**[Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=product)** · [Watch demos and try a sample script](examples.md) · [Release notes](https://github.com/Peakron/downloads/releases) · [Device compatibility](https://peakron.net/devices)

Windows x64 · macOS on Apple silicon · Debian-based Linux x64

[![Peakron Home with a dance workout, recent videos and scripts, and quick actions for generating, mixing and editing](https://raw.githubusercontent.com/Peakron/.github/main/profile/images/peakron-home-dance.webp)](https://github.com/Peakron/guides/blob/main/edit-export-script.md)

## Turn a 2D or VR video into a funscript

[![Three video frames mapped to points on an editable funscript curve](https://raw.githubusercontent.com/Peakron/.github/main/profile/images/video-to-funscript.webp)](https://peakron.net/tutorials/generate-first-script)

Start with a video file or a [supported web link](https://peakron.net/tutorials/generate-funscript-from-link). Generate one stroke track or six motion axes. Preview the curve alongside the video, then adjust the parts you want to change.

| What you have | Where to start |
| --- | --- |
| A video and no script | [Generate your first funscript](https://github.com/Peakron/guides/blob/main/generate-first-script.md) |
| A video and a matching `.funscript` | [Link them in your library](https://github.com/Peakron/guides/blob/main/match-manage-scripts.md) |
| A stroke track you want to keep | [Add extra axes to all or part of the video](https://github.com/Peakron/guides/blob/main/generate-first-script.md#add-axes-to-an-existing-script) |
| A folder of videos | [Generate scripts in a batch](https://github.com/Peakron/guides/blob/main/generate-first-script.md#generate-scripts-in-a-batch) |

### Local or Cloud processing?

**Local** keeps your video on your computer and sends analysis data online. **Cloud** uploads a silent copy of the video for processing. Both require sign-in, internet access and credits. You must be 18 or older to create an account.

[Compare processing options](https://github.com/Peakron/guides/blob/main/generate-first-script.md#output-and-processing) · [View plans and credits](https://peakron.net/plans)

## Fine-tune a passage in the funscript editor

Select a passage in Studio and compare the dashed original curve with the cyan preview. If the timing feels right but the strokes are too long, use **Motion** to narrow the range. In this example, the target range is 18–83.

[![Peakron’s Motion preview maps 22 selected nodes to a narrower stroke range beside a dance workout](images/editor-motion.webp)](https://peakron.net/tutorials/adjust-script-range#range "Adjust the motion range")

| Phase Shift | Smooth |
| --- | --- |
| [![Phase Shift preview showing 23 nodes shifted to the right](images/editor-phase-shift.webp)](https://peakron.net/tutorials/retime-script-actions#shift "Shift the timing of a passage") | [![Smooth preview showing softer peaks and valleys at the same timestamps](images/editor-smooth.webp)](https://peakron.net/tutorials/smooth-script-motion#smooth "Smooth motion without changing timing") |
| If the motion starts too early, delay the selected passage. Here the shift is +244 ms. | Soften abrupt changes without moving the nodes in time. This preview uses 40% smoothness. |

When a step repeats, select its motion once and use **Repeat fragment**. This preview adds two copies of a six-node pattern with a 0.3-second transition between repeats. The original stays in place. Check the amber markers to see which nodes the copies will replace.

[![Peakron’s Repeat fragment preview shows two copies in cyan and the 12 nodes they will replace in amber](images/editor-repeat.webp)](https://peakron.net/tutorials/retime-script-actions#repeat "Repeat a passage and adjust the joins")

Use **Speed check** to find fast strokes and preview a speed limit. Keep earlier versions in **History** and export the script as a `.funscript` file.

[Edit a funscript](https://github.com/Peakron/guides/blob/main/edit-export-script.md) · [Fix speed spikes](https://peakron.net/tutorials/smooth-script-motion) · [Compare versions](https://peakron.net/tutorials/manage-script-versions)

## Play a funscript in sync with video

Open **Play with script** to preview motion without a device. If the motion leads or lags the video, use **Calibrate** to adjust the playback offset.

[![Peakron funscript player with a video, motion curve and device output controls](https://raw.githubusercontent.com/Peakron/guides/main/images/player-device-controls.webp)](https://github.com/Peakron/guides/blob/main/play-video-with-script.md)

For synchronized device playback, connect The Handy, Lovense, Keon, Keon 2, Autoblow Ultra, VacuGlide 2, OSR / TCode or OSSM. Other compatible devices can connect through Bluetooth or Buttplug / Intiface. Available axes depend on the device, firmware and connection.

[Play a video with its script](https://github.com/Peakron/guides/blob/main/play-video-with-script.md) · [Connect a device](https://github.com/Peakron/guides/blob/main/connect-device.md) · [Adjust output range and timing](https://peakron.net/tutorials/adjust-playback-output)

## Create a Mix or music video

[Build a Mix](https://peakron.net/tutorials/create-your-first-mix) from scripted clips by pace and pose. Select a part on the timeline to adjust its duration, speed and range. Here, the middle part lasts 21 seconds and uses 70% of the motion range.

[![Peakron Mix editor with the middle part selected on a three-part timeline above the dance clips and script curve](images/mix-editor.webp)](https://peakron.net/tutorials/create-your-first-mix#adjust "Adjust the pace, duration and range of a Mix")

To make a music video, [cut clips to the beat](https://peakron.net/tutorials/create-your-first-music-video) and adjust how often the shot changes. This 120 BPM example combines 13 clips from three videos. Export the finished video with its matching funscript.

[![Peakron music video editor showing a 32-second dance sequence with Balanced cut frequency and a synchronized script](images/music-video-editor.webp)](https://peakron.net/tutorials/rebuild-music-video#settings "Adjust music video intensity and cut frequency")

## Get started

[Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=product_footer) · [All guides](https://github.com/Peakron/guides) · [FAQ](https://github.com/Peakron/guides/blob/main/faq.md) · [Discussions](https://github.com/Peakron/peakron/discussions) · [Contact support](https://peakron.net/support/contact) · [Discord](https://discord.gg/DWWAwHmQFC)

For version announcements, open [Peakron Downloads](https://github.com/Peakron/downloads) and choose **Watch → Custom → Releases**.
