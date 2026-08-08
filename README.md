<p align="center">
  <img src="https://raw.githubusercontent.com/yt-dlp/yt-dlp/master/devscripts/logo.svg" alt="yt-dlp Logo" width="120" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CLI-Tool-black.svg" alt="CLI Tool" />
  <img src="https://img.shields.io/badge/FFmpeg-Bundled-red.svg" alt="FFmpeg Bundled" />
  <img src="https://img.shields.io/badge/Platform-Windows-blue.svg" alt="Platform Windows" />
</p>

<h1 align="center">yt-dlp Downloader Suite</h1>

<p align="center">
  <strong>Open Source Video & Music Downloader Utility Suite</strong>
</p>

<p align="center">
  A pre-configured Windows executable package bundled with <code>yt-dlp</code>, <code>FFmpeg</code> binaries, configuration files, and custom helper scripts for seamless video/audio downloading and streaming extraction.
</p>

<p align="center">
  <a href="https://blog.baralaayush.com.np/2026/06/yt-dlp-downloader.html"><strong>📖 Detailed Command Guide & Usage Blog</strong></a>
</p>

---

## 📌 Included Components

* ⚡ **`yt-dlp.exe`:** Core open-source command-line media downloader tool.
* 🎬 **`ffmpeg.exe` / `ffprobe.exe` / `ffplay.exe`:** Multimedia framework binaries for merging, converting, and probing streams.
* 🚀 **`UltimateVideo.exe`:** Custom executable script for streamlined video downloading and `.m3u8` link processing.
* 🔄 **`Updater.exe`:** Quick update utility script to keep binaries up to date.
* ⚙️ **`yt-dlp.conf`:** Custom configuration file for preset download settings.

---

## 📖 Command Documentation & Tutorials

For full usage instructions, command-line flags, batch processing methods, and `.m3u8` streaming extraction tutorials, check out the official guide:

👉 **[Read Full Usage Guide & Commands on Blogger](https://blog.baralaayush.com.np/2026/06/yt-dlp-downloader.html)**

---

## 🚀 Basic Usage Examples

### 1. Download Single Video (`.m4a` / `.m3u8` Stream)
1. Launch `UltimateVideo.exe`.
2. Paste the target `.m3u8` or video URL and press **Enter**.

### 2. Batch Download Multiple Videos via `links.txt`
To process multiple links sequentially and avoid overwriting file names:

1. Create a `links.txt` file in the same directory containing your target URLs (one per line).
2. Open Command Prompt (`cmd`) in this folder.
3. Execute:
   ```cmd
   yt-dlp --no-playlist -a links.txt -o "D:\Downloads\yt dlp\stream video\video_%(autonumber)s.%(ext)s"
