<div align="center">

<img src="logo.svg" alt="Downly logo" width="140" />

# Downly

### Free Video &amp; Photo Downloader for Windows

Download videos and photos from YouTube, Instagram, Facebook and TikTok —<br/>
in the quality you choose, or audio only — and cut any video into publish-ready Shorts.

<br/>

**Version v1.1.4** &nbsp;·&nbsp; **Windows** &nbsp;·&nbsp; **Free** &nbsp;·&nbsp; **Auto-update**

<br/>

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-v1.1.4-F26922?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/elsaeedammer2006-ops/Downly/releases/download/v1.1.4/Downly-Setup-1.1.4.exe)
[![Project Page](https://img.shields.io/badge/Project_Page-Visit-1b2a4a?style=for-the-badge&logo=githubpages&logoColor=white)](https://elsaeedammer2006-ops.github.io/Downly/)

<br/>

<table align="center">
  <tr>
    <td align="center" width="120">
      <img src="https://cdn.simpleicons.org/youtube/FF0000" alt="YouTube" width="48" height="48" />
      <br/>
      <strong>YouTube</strong>
    </td>
    <td align="center" width="120">
      <img src="https://cdn.simpleicons.org/instagram/E4405F" alt="Instagram" width="48" height="48" />
      <br/>
      <strong>Instagram</strong>
    </td>
    <td align="center" width="120">
      <img src="https://cdn.simpleicons.org/facebook/1877F2" alt="Facebook" width="48" height="48" />
      <br/>
      <strong>Facebook</strong>
    </td>
    <td align="center" width="120">
      <img src="https://cdn.simpleicons.org/tiktok/000000" alt="TikTok" width="48" height="48" />
      <br/>
      <strong>TikTok</strong>
    </td>
  </tr>
</table>

</div>

---

## About the Developer

<table>
  <tr>
    <td width="120" align="center">
      <img src="logo.svg" alt="Downly" width="84" />
    </td>
    <td>
      <h3>Elsaeed Ahmed Amer</h3>
      <p><strong>Software Engineer / Full Stack Developer</strong></p>
      <p>
        Elsaeed Ahmed Amer is a software engineer and full stack developer who builds complete
        products end to end — from user interface and application logic to backend services,
        packaging and distribution. His work focuses on practical, fast tools that solve
        everyday problems with a clean, thoughtful user experience.
      </p>
      <p>
        Downly is one of his flagship projects: a Windows desktop application designed,
        engineered and maintained entirely by him, combining a modern React and TypeScript
        frontend, a Node.js backend powered by yt-dlp and FFmpeg, and an Electron shell
        with automatic updates — a full product lifecycle, from the first line of code to
        the installer on your machine.
      </p>
    </td>
  </tr>
</table>

## About the Project

Downly is a free Windows desktop application for downloading videos and photos from
**YouTube, Instagram, Facebook and TikTok**. Paste any link and Downly detects the
platform automatically, shows a preview, and lets you pick exactly what to save — no
accounts, no clutter, no waiting around.

Choose from the available qualities (360p up to 1080p and beyond), grab the audio track
on its own, and pick the destination folder. Downloads run with parallel fragments and
live speed and time-remaining indicators, so large files arrive as fast as your
connection allows.

Downly also includes a built-in **Shorts cutter**: turn any long video into 30-second,
1-minute or 3-minute parts at your chosen quality, either in the original dimensions or
reframed to vertical 9:16 for mobile — with drag-to-position cropping or a
blurred-background fill. Parts are cut in parallel and saved ready to publish.

The app keeps itself up to date automatically, so you always have the latest version
without reinstalling anything by hand.

## Features

| Feature | Description |
|---|---|
| **Multiple Qualities**<br/>360p to 1080p+ | Download video and photos from 360p up to 1080p and higher, exactly at the quality that suits you. |
| **Audio Only** | Save the sound track on its own, without the video. |
| **Shorts Cutter**<br/>30s / 1min / 3min | Split any video into ready-to-publish parts, in the original size or vertical 9:16 with crop or blurred background. |
| **Fast Downloads** | Parallel fragments and parallel cutting, with live speed and estimated time remaining. |
| **No Sign-Up** | Open the app, paste the link, download. No accounts and no extra steps. |
| **Windows App**<br/>auto-update | A complete Windows desktop application that runs on your device and updates itself automatically. |

## Tech Stack

<table align="center">
<tr>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/react/61DAFB" alt="React" width="40" height="40" /><br/><strong>React</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/typescript/3178C6" alt="TypeScript" width="40" height="40" /><br/><strong>TypeScript</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/tailwindcss/38BDF8" alt="Tailwind CSS" width="40" height="40" /><br/><strong>Tailwind CSS</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/vite/646CFF" alt="Vite" width="40" height="40" /><br/><strong>Vite</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/nodedotjs/5FA04E" alt="Node.js" width="40" height="40" /><br/><strong>Node.js</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/electron/47848F" alt="Electron" width="40" height="40" /><br/><strong>Electron</strong></td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/ffmpeg/007808" alt="FFmpeg" width="40" height="40" /><br/><strong>FFmpeg</strong></td>
<td align="center" width="100"><strong>yt-dlp</strong><br/>media engine</td>
</tr>
</table>

```text
Downly
├── Frontend ─── React · TypeScript · Tailwind CSS · Vite
├── Backend ──── Node.js · TypeScript · yt-dlp · FFmpeg
├── Desktop ──── Electron · electron-builder · electron-updater · NSIS
└── Infra ────── GitHub Releases · GitHub Pages · npm
```

| Layer | Technologies |
|---|---|
| **Frontend** | React, TypeScript, Tailwind CSS, Vite |
| **Backend** | Node.js, TypeScript, yt-dlp, FFmpeg |
| **Desktop** | Electron, electron-builder, electron-updater, NSIS |
| **Tools &amp; Infra** | GitHub Releases, GitHub Pages, npm |

## Languages Used

<table align="center">
<tr>
<td align="center" width="140"><img src="https://cdn.simpleicons.org/typescript/3178C6" alt="TypeScript" width="44" height="44" /><br/><strong>TypeScript</strong></td>
<td align="center" width="140"><img src="https://cdn.simpleicons.org/html5/E34F26" alt="HTML" width="44" height="44" /><br/><strong>HTML</strong></td>
<td align="center" width="140"><img src="https://cdn.simpleicons.org/tailwindcss/38BDF8" alt="Tailwind CSS" width="44" height="44" /><br/><strong>Tailwind CSS</strong></td>
</tr>
</table>

| Language | Used for |
|---|---|
| **TypeScript** | Frontend, backend and desktop — the core language of the project |
| **HTML** | Interface markup |
| **Tailwind CSS** | Interface styling |

## How It Works

| Step | What you do |
|---|---|
| **Step 1 — Paste the Link** | Copy a video or photo link from any supported platform and paste it into Downly. The platform is detected automatically. |
| **Step 2 — Choose Quality** | Preview the media and pick the quality and size you want, or open the Shorts tab to cut the video into parts. |
| **Step 3 — Download** | The file lands in the folder you chose, fast, with live progress, speed and time remaining. |

## Download

<div align="center">

### Get Downly for Windows — free, no sign-up

[![Download Downly Setup](https://img.shields.io/badge/Download_Downly_Setup-v1.1.4_for_Windows-F26922?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/elsaeedammer2006-ops/Downly/releases/download/v1.1.4/Downly-Setup-1.1.4.exe)

<br/>

[![Project Page](https://img.shields.io/badge/Project_Page-elsaeedammer2006--ops.github.io%2FDownly-1b2a4a?style=flat-square&logo=githubpages&logoColor=white)](https://elsaeedammer2006-ops.github.io/Downly/)
[All Releases](https://github.com/elsaeedammer2006-ops/Downly/releases)

</div>

---

<div align="center">

<img src="logo.svg" alt="Downly logo" width="44" />

**Downly** — designed and developed by **Elsaeed Ahmed Amer**<br/>
Software Engineer / Full Stack Developer

© Downly. All rights reserved.

</div>
