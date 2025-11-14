# Video Slow Motion — PharmApp

A lightweight, offline **batch video speed converter** for Windows/macOS.  
Convert a whole folder of normal-speed videos (1x) to **0.5x**, **2x**, or any custom speed — with optional audio matching or mute — using a simple, compact Tkinter GUI.

![App Screenshot](images/screenshot.2025-11-14%2008.33.14.png)

> **Privacy-first:** Everything runs **locally** on your machine. No cloud upload.

---

## ✨ Features

- **Batch convert** all videos in a folder (configurable extensions).
- **Speed factor**: 0.25x → 4.0x (e.g., 0.5x for slow motion).
- **Audio options**: match video speed (pitch-preserving via `atempo` chain) or **mute**.
- **Quality control**: CRF slider (H.264) + **x264 preset** selection.
- **Safe overwrite**: **skip** existing outputs or **overwrite**.
- **Smart filenames**: append `_{speed}x` or your **custom suffix**.
- **Resizable, compact UI** (PharmApp theme) with status log & progress bar.
- **Works offline**; can bundle **FFmpeg** for portable use.

---

## ⬇️ Download

- **Windows (.exe)**: Get the latest build from the **[Releases](https://github.com/nghiencuuthuoc/Video_Slow_Motion_PharmApp/releases)** page.  
  (Copy the whole folder if the build includes a `ffmpeg/` subfolder.)
- **macOS (.app)**: Build from source (instructions below).

> If your Windows build does not include FFmpeg, install FFmpeg or place `ffmpeg.exe` and `ffprobe.exe` under `./ffmpeg/` next to the `.exe`.

---

## 🧰 System Requirements

- **Windows 10/11** (x64) or **macOS** (Intel/Apple Silicon)
- **FFmpeg 4.4+** available either:
  - bundled with the app under `./ffmpeg/`, or
  - installed on your system `PATH`.

---

## 🚀 Quick Start (Windows)

1. Download the `.zip` from **Releases** and extract.
2. Double‑click the `.exe` to launch.
3. **Input**: choose the source folder with your videos.  
   *(Optionally tick “Use input folder as output”)*
4. Set **Speed** (e.g., `0.5` for slow motion), **Audio** (Match/Mute), **CRF**, **Preset**, **Naming**, and **Extensions**.
5. Click **Start** → progress appears in the **Files** table and **Log** window.
6. Outputs are written to the **Output** folder.

---

## ⚙️ Options (What they mean)

| Option | What it does | Tip |
|---|---|---|
| **Speed factor** | Adjusts video speed via `setpts=(1/speed)*PTS`. | `0.5` = half speed (slow‑mo); `2.0` = double speed. |
| **Audio** | `Match` uses `atempo` chain to time‑scale audio; `Mute` removes audio. | `atempo` supports 0.5–2.0 per stage; the app auto‑chains safely. |
| **If output exists** | `skip` keeps existing result; `overwrite` replaces it. | Keep `skip` to avoid unwanted re‑encoding. |
| **CRF** | Quality (H.264): lower = better & larger files. | 18–24 is common. Try 20–22 for balance. |
| **Preset** | x264 speed/efficiency trade‑off. | `fast/medium` = good default; slower = smaller file, longer time. |
| **Output filename** | Append `_{speed}x` or your **custom** suffix. | Example: `clip_0_5x.mp4` or `clip_slowmo.mp4`. |
| **Extensions** | Which files to include in the batch. | Default: `.mp4, .mkv, .mov, .avi, .flv, .wmv`. |

**Example output name**  
If input is `demo.mp4` and you set `Speed=0.5` & `Append _{speed}x` → `demo_0_5x.mp4`

---

## ❗ Troubleshooting

- **“ffmpeg not found”**:  
  Put `ffmpeg.exe` and `ffprobe.exe` in `./ffmpeg/` (Windows), or install FFmpeg and make sure it’s on your `PATH`.
- **No audio in output** (when `Match` is selected):  
  Some inputs have no audio track. The app detects this and will render video‑only if needed.
- **Stuck at 0% or errors writing file**:  
  Check permissions to the Output folder, and ensure the file isn’t open elsewhere.
- **Unicode paths**:  
  If a path contains unusual characters and FFmpeg fails, try moving the files to a simpler path to test.

---

## 🔒 Privacy & Security

- The app processes your videos **locally**; nothing is uploaded.
- No network calls; logs stay on your machine.

---

## 🛠️ Build From Source (Optional)

> Requires Python 3.11/3.12 and `pyinstaller`.

```bash
pip install pyinstaller
```

### Windows (.exe, one‑file)
```bash
pyinstaller app.py ^
  --name "VideoBatchSpeedApp" ^
  --noconsole --onefile ^
  --icon nct_logo.ico ^
  --add-binary "ffmpeg/windows/ffmpeg.exe;ffmpeg" ^
  --add-binary "ffmpeg/windows/ffprobe.exe;ffmpeg" ^
  --add-data "nct_logo.png;."
```

### macOS (.app)
Convert `nct_logo.png` → `nct_logo.icns` (using `iconutil`), then:
```bash
pyinstaller app.py \
  --name "VideoBatchSpeedApp" \
  --windowed \
  --icon nct_logo.icns \
  --add-binary "ffmpeg/mac/ffmpeg:ffmpeg" \
  --add-binary "ffmpeg/mac/ffprobe:ffmpeg" \
  --add-data "nct_logo.png:."
```

**Note:** If macOS warns about unidentified developer, you may need to `codesign` locally or allow the app in System Settings.

---

## 🧩 Tech Notes

- Encoder: **H.264 (libx264)** + **AAC** audio (when `Match` is selected).
- Video timing via `setpts`; audio timing via chained `atempo` filters respecting 0.5–2.0 per stage.
- Bundled **FFmpeg** takes priority if available; otherwise falls back to system `PATH`.
- Window icon uses `nct_logo.png`; Windows file icon uses `nct_logo.ico`.

---

## 🤝 Support & Contact

- Website: **[www.nghiencuuthuoc.com](https://www.nghiencuuthuoc.com)**
- PharmApp: **[www.pharmapp.vn](https://www.pharmapp.vn)**
- Zalo: **+84 888 999 311**
- Donate to support development:  
  - 💝 **NCT**: https://www.nghiencuuthuoc.com/p/donate.html  
  - 💙 **PharmApp**: https://www.pharmapp.vn/Donate

---

## 📄 License

© 2025 Nghiên Cứu Thuốc — PharmApp. All rights reserved.  
If you plan to redistribute modified binaries, please include proper FFmpeg notices per their license.

