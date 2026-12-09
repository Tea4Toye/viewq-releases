<img src="icon.svg" width="72" height="72" alt="ViewQ">

# ViewQ

A desktop viewfinder and teleprompter for creators who film themselves. Free for 64-bit Windows 10 and 11.

This repository only hosts the Windows downloads. Website: https://viewq.vercel.app

## Download

- **Installer (recommended):** [ViewQ-Setup.exe](https://github.com/Tea4Toye/viewq-releases/releases/latest/download/ViewQ-Setup.exe). Installs for your Windows account, adds Desktop and Start-menu shortcuts, and uninstalls from Settings → Apps.
- **Portable:** [ViewQ-Portable.exe](https://github.com/Tea4Toye/viewq-releases/releases/latest/download/ViewQ-Portable.exe). Runs without installing.

Older versions are on the [Releases](https://github.com/Tea4Toye/viewq-releases/releases) page. ViewQ was called Tele Slate up to version 0.5.2; installing ViewQ replaces it and keeps your script, settings and takes.

## First run

ViewQ isn't code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**.

## Support

ViewQ is free for everyone. If it helps you film, you can [buy the creator a coffee](https://ko-fi.com/teastudio). To ask for a feature, use **Help → Request a feature** in the app.

## Open-source components

ViewQ includes FFmpeg 6.1.1 (a 64-bit static build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)), licensed under the GNU GPL v3. Its license and build information ship inside the app under `resources/licenses`, and the matching FFmpeg source code is attached to every release as `ffmpeg-6.1.1.tar.xz`.
