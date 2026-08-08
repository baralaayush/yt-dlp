<p align="center">
  <img src="https://aayushbaralsite.wordpress.com/wp-content/uploads/2026/08/ytdlp-logo.png" alt="yt-dlp Logo" width="120" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CLI-Tool-black.svg" alt="CLI Tool" />
  <img src="https://img.shields.io/badge/FFmpeg-Bundled-red.svg" alt="FFmpeg Bundled" />
  <img src="https://img.shields.io/badge/Platform-Windows-blue.svg" alt="Platform Windows" />
  <img src="https://img.shields.io/badge/License-Unlicense-green.svg" alt="License Unlicense" />
</p>

<h1 align="center">yt-dlp Utility & Execution Bundle</h1>

<p align="center">
  <strong>Pre-Configured Windows Binaries & Custom Extraction Scripts</strong>
</p>

<p align="center">
  A convenience collection featuring pre-compiled <code>yt-dlp</code> and <code>FFmpeg</code> binaries, configuration presets, and helper scripts designed for seamless video/audio downloads as documented on Blogger.
</p>

---

## ⚖️ Disclaimer & Open Source Attribution

> **Important Notice:** 
> I am **not** the developer of `yt-dlp` or `FFmpeg`. This repository **does not contain source code developed by me** for `yt-dlp`. 
>
> * The official core downloader `yt-dlp.exe` is directly sourced and maintained by the original open-source project: **[yt-dlp Official Repository](https://github.com/yt-dlp/yt-dlp)** under the [Unlicense License](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE).
> * The multimedia framework binaries (`ffmpeg.exe`, `ffprobe.exe`, `ffplay.exe`) belong to the **[FFmpeg Project](https://ffmpeg.org/)**.
>
> **Purpose of this repository:** This repository serves solely as a lightweight, pre-configured Windows utility package containing required execution files, configuration presets (`yt-dlp.conf`), and custom scripts to support video/music downloads for specific use cases explained in the blog post.

---

## 📌 Included Components

* ⚡ **`yt-dlp.exe`:** Core open-source downloader binary (Downloaded from [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)).
* 🎬 **`ffmpeg.exe` / `ffprobe.exe` / `ffplay.exe`:** Multimedia framework binaries for stream extraction and audio/video processing.
* 🚀 **`UltimateVideo.exe`:** Custom helper script for quick `.m3u8` link processing.
* 🔄 **`Updater.exe`:** Quick utility script to fetch and update `yt-dlp` to its latest release.
* ⚙️ **`yt-dlp.conf`:** Preset configuration file for default download options.

---

## 📖 Command Documentation & Usage

For full step-by-step tutorials, command-line arguments, batch downloading routines, and stream extraction guides, visit the detailed guide:

👉 **[Read Complete Usage & Command Guide on Blogger](https://blog.baralaayush.com.np/2026/06/yt-dlp-downloader.html)**

---

## 🚀 Basic Usage

### 1. Download Single Video or Stream (`.m4a` / `.m3u8`)
1. Run `UltimateVideo.exe`.
2. Input or paste your video/stream link and hit **Enter**.

### 2. Batch Download via `links.txt`
1. Create a `links.txt` text file in the folder containing your target URLs.
2. Open Command Prompt (`cmd`) in this folder.
3. Run:
   ```cmd
   yt-dlp --no-playlist -a links.txt -o "D:\Downloads\yt dlp\stream video\video_%(autonumber)s.%(ext)s"
