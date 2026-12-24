# 🎧 TubeFetch

### A simple web app for downloading video and audio from supported links

Paste a link, choose MP3 or MP4, and download one item or a batch. YouTube playlists can be downloaded as a ZIP. Spotify track and playlist links are used to find matching audio on YouTube.

> **Project status:** Personal project. Instagram video downloads are experimental and may fail when Instagram blocks media access.

---

## ✨ Features

- 🔗 Read supported YouTube, Spotify, Instagram, Reddit, Vimeo, SoundCloud, Dailymotion, and TikTok links
- 🎵 Save audio as MP3
- 🎬 Save video as MP4 with a selectable quality
- 📚 Download selected playlist items together as a ZIP
- 📈 Show download progress and report failed items
- 🐳 Run locally or deploy the included Docker image

## 🧭 How It Works

```mermaid
flowchart LR
    A[Paste a link] --> B[Read media details]
    B --> C[Choose audio, video, or playlist items]
    C --> D[yt-dlp downloads media]
    D --> E[FFmpeg converts or packages files]
    E --> F[Download the result]
    S[Spotify track or playlist] --> T[Find matching YouTube videos]
    T --> D
```

Spotify links provide track metadata. The app searches YouTube for matching videos and downloads those results. It does not fetch audio files directly from Spotify.

## 🚀 Run on Windows

1. Install Python 3.12 or later and FFmpeg.
2. Make sure `ffmpeg` and `ffprobe` are available from Command Prompt.
3. Run `start.bat` from the project folder. It creates a virtual environment, installs Python dependencies, installs Chromium for Playwright, and starts the app.
4. Open [http://localhost:5000](http://localhost:5000).

To start the app after setup, run:

```bat
venv\Scripts\python.exe app.py
```

## 🐳 Run with Docker

Build and start the included Docker image:

```bash
docker build -t tubefetch .
docker run --rm -p 8000:8000 tubefetch
```

Open [http://localhost:8000](http://localhost:8000).

## ☁️ Deploy

The repository includes a `Dockerfile` and `render.yaml` for a Docker-based web service. Connect the repository to a container hosting provider and deploy from the Dockerfile. Long-running playlist jobs work best on a persistent container service.

## 🧰 Main Technologies

- Python and Flask
- yt-dlp
- FFmpeg
- Playwright and Chromium
- HTML, CSS, and JavaScript

## 🔒 Cookies and Configuration

The app can use a YouTube Netscape-format `cookies.txt` file. Keep it private and never commit it to GitHub. The repository’s `.gitignore` excludes `cookies.txt`.

To provide a different cookie file, set `YOUTUBE_COOKIES` to its path before starting the app.

## 🗂️ Project Structure

```text
app.py             Flask routes, media extraction, downloads, and job handling
static/            Browser-side JavaScript and styles
templates/         Flask HTML template
Dockerfile         Linux image with FFmpeg and Playwright Chromium
render.yaml        Render Docker service configuration
requirements.txt   Python dependencies
start.bat          Windows setup and launch script
start-warp.sh      Container launch script with optional WARP proxy
```

## ⚠️ Notes

- Media availability depends on the source platform, network, and video settings.
- Some platforms may require cookies or may block automated media access.
- Instagram downloads are currently experimental.
- Use the app only for media you have permission to download.
