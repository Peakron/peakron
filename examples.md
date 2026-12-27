# Peakron examples and video tutorials

## Try the six-axis demo

**[Download Motion Lab (ZIP)](https://raw.githubusercontent.com/Peakron/peakron/main/samples/peakron-six-axis.zip)** · 18 seconds · 1280 × 720 · Silent MP4 and six matching funscript files

The animation follows the same position data as the scripts. It illustrates how six tracks work together. The curves were authored for this example and do not measure AI generation quality.

1. Unzip the archive. Keep all seven files together with their original names.
2. In **Library**, import `Motion Lab.mp4`. Choose **Import → Import script** and select `Motion Lab.funscript`, the primary track. [Link the script and video](https://github.com/Peakron/guides/blob/main/match-manage-scripts.md) if needed.
3. Open the script in Studio to inspect the six tracks. Use **Play with script** to preview the timing without a device.
4. Watch the cyan stroke repeat every two seconds. At **00:06**, five more tracks start moving while the stroke keeps the same rhythm. All six scripts end at position 50.

[![Six motion curves alongside a moving platform in the Motion Lab sample](images/six-axis-demo.webp)](https://raw.githubusercontent.com/Peakron/peakron/main/samples/peakron-six-axis.zip)

| Track | File |
| --- | --- |
| L0 · Stroke | `Motion Lab.funscript` |
| L1 · Surge | `Motion Lab.surge.funscript` |
| L2 · Sway | `Motion Lab.sway.funscript` |
| R0 · Twist | `Motion Lab.twist.funscript` |
| R1 · Roll | `Motion Lab.roll.funscript` |
| R2 · Pitch | `Motion Lab.pitch.funscript` |

## Explore Peakron

[![Peakron Home with a dance workout, recent videos and scripts, and quick actions for generating, mixing and editing](https://raw.githubusercontent.com/Peakron/.github/main/profile/images/peakron-home-dance.webp)](https://github.com/Peakron/guides/blob/main/edit-export-script.md)

Pick a task to see the controls in action. The short clips open as MP4 files. The guides explain each step and include troubleshooting.

| Task | Watch | Follow along |
| --- | --- | --- |
| Start from a supported video page | [Web link](https://peakron.net/tutorials/interactions/en-US/choose-web.mp4) | [Generate a funscript from a link](https://peakron.net/tutorials/generate-funscript-from-link) |
| Change how far the stroke travels | [Motion style](https://peakron.net/tutorials/interactions/en-US/choose-style.mp4) | [Compare Gentle, Exact and Intense](https://github.com/Peakron/guides/blob/main/generate-first-script.md#motion-style) |
| Correct a playback delay | [Offset adjustment](https://peakron.net/tutorials/walkthroughs/en-US/player-offset-applied-steps.mp4) | [Calibrate video and script timing](https://github.com/Peakron/guides/blob/main/play-video-with-script.md#4-fix-the-sync-offset) |
| Connect a compatible device | [Device setup](https://peakron.net/tutorials/walkthroughs/en-US/device-setup-steps.mp4) | [Choose a connection](https://github.com/Peakron/guides/blob/main/connect-device.md) |
| Arrange clips by pace and pose | [Mix setup](https://peakron.net/tutorials/walkthroughs/en-US/create-steps.mp4) | [Build your first Mix](https://peakron.net/tutorials/create-your-first-mix) |
| Save a music video with its script | [Export steps](https://peakron.net/tutorials/walkthroughs/en-US/mv-export-steps.mp4) | [Export and edit in Studio](https://peakron.net/tutorials/export-music-video) |

## Inspect a sample funscript

[Download Tutorial Beat 120 (.funscript)](https://peakron.net/tutorials/mix1/downloads/tutorial-music-cut.funscript)

This 30-second example contains 61 timed positions. Open the file in a text editor to see how each action pairs a time in milliseconds (`at`) with a motion position from 0 to 100 (`pos`). The last action is at 30,000 ms. Use the [export guide](https://peakron.net/tutorials/export-music-video) to see how the script accompanies a video.

## Add axes to an existing stroke track

If you already have a single-axis funscript, try **Add multi-axis** on a short section of its video. Select the existing stroke as the source, set the time range and confirm **Stroke and manual tracks kept** before generating. Compare the extra tracks with the original in Studio.

[Add motion axes step by step](https://github.com/Peakron/guides/blob/main/generate-first-script.md#add-axes-to-an-existing-script) · [Check device compatibility](https://peakron.net/devices)

[Explore Peakron](README.md) · [Download the desktop app](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=examples) · [Ask the community](https://github.com/Peakron/peakron/discussions)
