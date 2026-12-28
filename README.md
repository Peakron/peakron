# Peakron · AI Funscript Generator, Editor & Player

[Peakron](https://peakron.net/) uses AI to automatically generate funscripts from 2D and VR videos. Choose local models or cloud processing to create single-axis or 6-axis motion. Fine-tune the timing and range, then sync playback with a compatible device.

**Already have a funscript?** Import it and start editing or playing it right away.

**[Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=product)** · [Demos and sample files](examples.md) · [Release notes](https://github.com/Peakron/downloads/releases) · [Device compatibility](https://peakron.net/devices)

Windows x64 · macOS on Apple silicon · Debian-based Linux x64

[![Peakron Home showing a dance workout, AI funscript generation, script editing, video mixing, VR and device controls](https://raw.githubusercontent.com/Peakron/.github/main/profile/images/peakron-home-dance.webp)](https://peakron.net/)

*Generate, edit and play funscripts in one desktop app.*

| Start with | What you can do |
| --- | --- |
| A 2D or VR video | [Generate a funscript automatically](#turn-a-2d-or-vr-video-into-a-funscript) and preview the motion alongside the video. |
| An existing funscript | [Link it to a video](https://github.com/Peakron/guides/blob/main/match-manage-scripts.md) and [adjust timing, range or speed](#fine-tune-a-passage-in-the-funscript-editor). |
| A compatible device | [Sync playback](#play-a-funscript-in-sync-with-video) and correct any delay. |
| Several clips | [Create a Mix or music video](#create-a-mix-or-music-video) with a matching script. |

## Turn a 2D or VR video into a funscript

A funscript tells a device how far to move and when. Open a video file or a [supported web link](https://peakron.net/tutorials/generate-funscript-from-link). Choose **Single-axis** for the main stroke or **Multi-axis** for all six tracks. Select **Local** or **Cloud**, then start generation.

Peakron’s [AI funscript generator](https://github.com/Peakron/guides/blob/main/faq.md#what-makes-peakrons-video-to-funscript-generation-different) uses models trained in-house to analyze movement and build the motion curves automatically. Preview the result alongside the video and adjust any passage in the editor.

[![Three video frames mapped to points on an editable funscript curve](https://raw.githubusercontent.com/Peakron/.github/main/profile/images/video-to-funscript.webp)](https://peakron.net/tutorials/generate-first-script)

[Generate your first funscript](https://github.com/Peakron/guides/blob/main/generate-first-script.md) · [Generate scripts in a batch](https://github.com/Peakron/guides/blob/main/generate-first-script.md#generate-scripts-in-a-batch)

## Single-axis and 6-axis funscripts

A **single-axis** script controls the main stroke. **[Multi-axis](https://peakron.net/features/multi-axis)** adds surge, sway, twist, roll and pitch. Already have a stroke you like? [Keep it and add axes to a selected passage](https://github.com/Peakron/guides/blob/main/generate-first-script.md#add-axes-to-an-existing-script).

[![Motion demo showing an unchanged stroke curve and five additional axes starting at six seconds](images/six-axis-demo.webp)](examples.md#try-the-six-axis-demo)

**[Download the 18-second video and six scripts (ZIP)](https://raw.githubusercontent.com/Peakron/peakron/main/samples/peakron-six-axis.zip)** · [How to try the demo](examples.md#try-the-six-axis-demo)

Watch the first six seconds with stroke alone, then see the other five axes join in. The animation and six scripts share a timeline created specifically for this demo.

## Local AI models or cloud processing?

| Mode | What leaves your computer? | Where does processing happen? |
| --- | --- | --- |
| [Local](https://peakron.net/features/local-generation) | Analysis data. The video stays on your computer. | Local models analyze the video. Peakron generates the main stroke online and analyzes additional axes locally. |
| Cloud | A silent copy of the video. | Peakron generates the stroke and any additional axes online. |

Both modes require sign-in, internet access and [credits](https://peakron.net/plans). You must be 18 or older to create an account. [Check local model availability](https://github.com/Peakron/guides/blob/main/generate-first-script.md#4-prepare-local-models) or [compare processing options](https://github.com/Peakron/guides/blob/main/generate-first-script.md#output-and-processing).

## Generate a funscript from a VR video

Import a supported VR video and leave **VR** on **Auto**. If Peakron treats it as a standard video, choose **On**. For a 2D video incorrectly detected as VR, choose **Off**. Choose the number of axes separately. [See the VR workflow](https://peakron.net/features/vr).

## Fine-tune a passage in the funscript editor

Select a passage in Studio and compare the dashed original curve with the cyan preview. If the timing feels right but the strokes are too long, use **Motion** to narrow the range. In this example, the target range is 18–83.

[![Peakron’s Motion preview maps 22 selected nodes to a narrower stroke range beside a dance workout](images/editor-motion.webp)](https://peakron.net/tutorials/adjust-script-range#range "Adjust the motion range")

<details>
<summary>Compare Phase Shift, Smooth and Repeat</summary>

**Phase Shift** delays or advances the selected passage. Here the motion starts too early, so a +244 ms shift moves it later.

[![Phase Shift preview showing 23 nodes shifted to the right](images/editor-phase-shift.webp)](https://peakron.net/tutorials/retime-script-actions#shift "Shift the timing of a passage")

**Smooth** softens abrupt changes while keeping the original timing. This preview uses 40% smoothness.

[![Smooth preview showing softer peaks and valleys at the same timestamps](images/editor-smooth.webp)](https://peakron.net/tutorials/smooth-script-motion#smooth "Smooth motion without changing timing")

**Repeat fragment** copies a selected pattern. This preview adds two copies of a six-node pattern with a 0.3-second transition between repeats. The original stays in place. Check the amber markers to see which nodes the copies will replace.

[![Peakron’s Repeat fragment preview shows two copies in cyan and the 12 nodes they will replace in amber](images/editor-repeat.webp)](https://peakron.net/tutorials/retime-script-actions#repeat "Repeat a passage and adjust the joins")

</details>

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

## Frequently asked questions

**Can AI generate a 6-axis funscript from a VR video?**

Yes. Leave **VR** on **Auto** or select **On** if detection misses the format. Choose **Multi-axis** and click **Generate stroke + multi-axis**. [Check all six tracks](https://github.com/Peakron/guides/blob/main/faq.md#how-do-i-generate-a-6-axis-funscript-from-a-video) before playback.

**Can I use Peakron without generating a new script?**

Yes. Import your video and its `.funscript` file, then [link them](https://github.com/Peakron/guides/blob/main/match-manage-scripts.md). You can [edit and sync the existing script](https://github.com/Peakron/guides/blob/main/faq.md#how-do-i-edit-an-existing-funscript-and-sync-it-with-a-video) or play it as it is.

**Can I generate a funscript locally without uploading my video?**

Yes. With **Local**, the video stays on your computer. Peakron sends analysis data online to generate the stroke and processes the other axes locally. You still need internet access, sign-in and credits. [Compare Local and Cloud](#local-ai-models-or-cloud-processing).

**Can I preview a funscript without a device?**

Yes. [Link a script to its video](https://github.com/Peakron/guides/blob/main/match-manage-scripts.md) and select **Play with script** to check the timing on screen.

**How do I create a funscript for The Handy?**

Choose **Single-axis** to generate the stroke. You can preview the timing before you connect. [Set up The Handy and sync playback](https://github.com/Peakron/guides/blob/main/faq.md#how-do-i-generate-a-funscript-for-the-handy).

**Will my device play all six axes?**

The available outputs depend on your hardware, firmware and connection. [Check compatibility and axis mappings](https://github.com/Peakron/guides/blob/main/connect-device.md#3-check-the-output-settings) before enabling device output. For TCode controllers, see the [OSR2 and SR6 setup guide](https://github.com/Peakron/guides/blob/main/connect-device.md#osr2-and-sr6-setup-with-tcode).

## Get started

[Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=product_footer) · [All guides](https://github.com/Peakron/guides) · [FAQ](https://github.com/Peakron/guides/blob/main/faq.md) · [Discussions](https://github.com/Peakron/peakron/discussions) · [Contact support](https://peakron.net/support/contact) · [Discord](https://discord.gg/DWWAwHmQFC)

For version announcements, open [Peakron Downloads](https://github.com/Peakron/downloads) and choose **Watch → Custom → Releases**.
