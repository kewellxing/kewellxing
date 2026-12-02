<div align="center">
  <img src="https://raw.githubusercontent.com/kewellxing/hifi-x-dac-bench/main/assets/social-preview.png" alt="HIFI X DAC Bench — USB DAC checkup for macOS" width="100%">
</div>

### Hi, I'm Kewell 👋

Independent macOS audio developer building tools for **verifiable bit-perfect playback**, **Core Audio Exclusive (Hog Mode)**, **USB DACs**, and **lossless/DSD signal integrity**.

## Start Here

### 1. Check your USB DAC on macOS
**[HIFI X DAC Bench](https://github.com/kewellxing/hifi-x-dac-bench)** is a free technical preview that checks sample-rate switching, Hog Mode access, USB stability, device identity, and macOS-to-DAC compatibility.

- [Download the free preview](https://github.com/kewellxing/hifi-x-dac-bench/releases/latest)
- [View real interface screenshots](https://github.com/kewellxing/hifi-x-dac-bench#screenshots-and-privacy)
- [Share a DAC compatibility result](https://github.com/kewellxing/hifi-x-dac-bench/issues/new?template=dac-compatibility.yml)

### 2. Find fake lossless audio in the terminal
**[lossless-fft-check](https://github.com/kewellxing/lossless-fft-check)** is an MIT-licensed macOS CLI that detects likely lossy-to-lossless transcodes with a conservative 16K Blackman-Harris FFT audit.

```bash
brew install kewellxing/tap/lossless-fft-check
```

### 3. Play local music with verifiable signal-path evidence
**[HIFI X Player](https://github.com/kewellxing/hifi-x-player)** is a complete macOS player for local FLAC, APE, DSD, and other lossless libraries, with exclusive USB DAC output, native rate switching, a 12-case PCM CRC check, and batch lossless-source auditing.

- [Try the 60-minute full-feature trial](https://www.hifixplayer.com/)
- [View the latest GitHub release](https://github.com/kewellxing/hifi-x-player/releases/latest)
- [USB DAC compatibility (supports most UAC2 DACs)](https://www.hifixplayer.com/dac-compatibility)

---

## Why these tools exist

Most macOS players hide what happens between the source file and the USB DAC. These tools make that path observable, keep their limitations explicit, and keep analysis outside the real-time playback pipeline.

## Currently Exploring

- Cross-platform Hi-Fi audio architecture for iPadOS / iOS (USB-C DAC and DoP v1.1)
- Lossless NAS / WebDAV / OpenSubsonic original-stream playback with zero-underrun pre-caching

## Contact

- Support and feedback: [support@hifixplayer.com](mailto:support@hifixplayer.com)
- Website: [www.hifixplayer.com](https://www.hifixplayer.com/)
