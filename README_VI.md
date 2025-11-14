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
2. Double-click the `.exe` to launch.
3. **Input**: choose the source folder with your videos.  
   *(Optionally tick “Use input folder as output”)*
4. Set **Speed** (e.g., `0.5` for slow motion), **Audio** (Match/Mute), **CRF**, **Preset**, **Naming**, and **Extensions**.
5. Click **Start** → progress appears in the **Files** table and **Log** window.
6. Outputs are written to the **Output** folder.

---

## ⚙️ Options (What they mean)

| Option | What it does | Tip |
|---|---|---|
| **Speed factor** | Adjusts video speed via `setpts=(1/speed)*PTS`. | `0.5` = half speed (slow-mo); `2.0` = double speed. |
| **Audio** | `Match` uses `atempo` chain to time-scale audio; `Mute` removes audio. | `atempo` supports 0.5–2.0 per stage; the app auto-chains safely. |
| **If output exists** | `skip` keeps existing result; `overwrite` replaces it. | Keep `skip` to avoid unwanted re-encoding. |
| **CRF** | Quality (H.264): lower = better & larger files. | 18–24 is common. Try 20–22 for balance. |
| **Preset** | x264 speed/efficiency trade-off. | `fast/medium` = good default; slower = smaller file, longer time. |
| **Output filename** | Append `_{speed}x` or your **custom** suffix. | Example: `clip_0_5x.mp4` or `clip_slowmo.mp4`. |
| **Extensions** | Which files to include in the batch. | Default: `.mp4, .mkv, .mov, .avi, .flv, .wmv`. |

**Example output name**  
If input is `demo.mp4` and you set `Speed=0.5` & `Append _{speed}x` → `demo_0_5x.mp4`

---

## ❗ Troubleshooting

- **“ffmpeg not found”**:  
  Put `ffmpeg.exe` and `ffprobe.exe` in `./ffmpeg/` (Windows), or install FFmpeg and make sure it’s on your `PATH`.
- **No audio in output** (when `Match` is selected):  
  Some inputs have no audio track. The app detects this and will render video-only if needed.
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

### Windows (.exe, one-file)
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

---

# 🇻🇳 Hướng dẫn tiếng Việt

**Video Slow Motion — PharmApp** là công cụ **chuyển tốc độ video theo lô (batch)**, chạy **offline**, giao diện gọn gàng. Bạn có thể đổi 1x → **0.5x** (slow motion), **2x** (nhanh hơn) hoặc tốc độ tùy chọn; âm thanh có thể **theo kịp** video (giữ cao độ nhờ chuỗi `atempo`) hoặc **tắt** hoàn toàn.

![Ảnh màn hình](images/screenshot.2025-11-14%2008.33.14.png)

> **Bảo mật:** Ứng dụng chạy **hoàn toàn trên máy bạn**; không tải dữ liệu lên cloud.

---

## ✨ Tính năng

- Quét **toàn bộ folder** và chuyển đổi hàng loạt (có thể tùy biến phần mở rộng).
- **Tốc độ**: 0.25x → 4.0x (ví dụ 0.5x cho quay chậm).
- **Âm thanh**: theo tốc độ video (giữ cao độ bằng chuỗi `atempo`) hoặc **Mute**.
- **Chất lượng**: điều chỉnh **CRF (H.264)** và **x264 preset**.
- **Ghi đè an toàn**: **skip** (bỏ qua nếu file đã tồn tại) hoặc **overwrite**.
- **Đặt tên thông minh**: tự động thêm `_{speed}x` hoặc hậu tố **tùy chọn**.
- **UI co giãn, gọn nhẹ** (theme PharmApp), có log trạng thái & progress bar.
- **Hoạt động offline**; có thể **đóng gói FFmpeg** kèm ứng dụng.

---

## ⬇️ Tải về

- **Windows (.exe)**: tải bản mới nhất trong tab **[Releases](https://github.com/nghiencuuthuoc/Video_Slow_Motion_PharmApp/releases)**.  
  (Nếu gói phát hành có thư mục `ffmpeg/`, hãy **giải nén nguyên thư mục** đi kèm `.exe`.)
- **macOS (.app)**: vui lòng **build từ mã nguồn** theo hướng dẫn bên dưới.

> Nếu bản Windows **không kèm FFmpeg**, bạn cần cài FFmpeg hoặc đặt `ffmpeg.exe` và `ffprobe.exe` trong thư mục `./ffmpeg/` cạnh file `.exe`.

---

## 🧰 Yêu cầu hệ thống

- **Windows 10/11** (x64) hoặc **macOS** (Intel/Apple Silicon).
- **FFmpeg 4.4+** ở một trong hai dạng:
  - Đóng gói kèm app tại `./ffmpeg/`, **hoặc**
  - Đã cài và có trong biến môi trường `PATH` của hệ thống.

---

## 🚀 Bắt đầu nhanh (Windows)

1. Tải `.zip` tại **Releases** và giải nén.
2. Mở file `.exe` để chạy ứng dụng.
3. **Input**: chọn thư mục chứa video nguồn.  
   *(Có thể tick “Use input folder as output” nếu muốn xuất ngay tại thư mục nguồn)*
4. Chọn **Speed** (ví dụ `0.5`), **Audio** (Match/Mute), **CRF**, **Preset**, **Naming**, **Extensions**.
5. Nhấn **Start** → tiến trình hiển thị trong bảng **Files** và cửa sổ **Log**.
6. File kết quả sẽ nằm trong thư mục **Output** đã chọn.

---

## ⚙️ Giải thích các tùy chọn

| Tùy chọn | Chức năng | Gợi ý |
|---|---|---|
| **Speed factor** | Đổi tốc độ video bằng `setpts=(1/speed)*PTS`. | `0.5` = chậm 1/2; `2.0` = nhanh gấp đôi. |
| **Audio** | `Match`: dùng chuỗi `atempo` để co giãn thời gian âm thanh; `Mute`: tắt tiếng. | `atempo` chỉ nhận 0.5–2.0 mỗi lần; app sẽ tự **chain** an toàn. |
| **If output exists** | `skip`: giữ nguyên file đã có; `overwrite`: ghi đè. | Khuyến nghị `skip` để tránh encode lại ngoài ý muốn. |
| **CRF** | Chất lượng H.264: số càng **thấp** càng **đẹp** (file to hơn). | Nên dùng 18–24; 20–22 cân bằng. |
| **Preset** | Tốc độ/hiệu quả của x264. | `fast/medium` là mặc định tốt; chậm hơn = file nhỏ hơn nhưng lâu hơn. |
| **Output filename** | Thêm đuôi `_{speed}x` hoặc hậu tố **tùy chọn**. | Ví dụ: `clip_0_5x.mp4` hoặc `clip_slowmo.mp4`. |
| **Extensions** | Chọn đuôi video sẽ xử lý theo lô. | Mặc định: `.mp4, .mkv, .mov, .avi, .flv, .wmv`. |

**Ví dụ đặt tên**  
Input `demo.mp4` + `Speed=0.5` + `Append _{speed}x` → Output `demo_0_5x.mp4`

---

## ❗ Lỗi thường gặp

- **“ffmpeg not found”**:  
  Chép `ffmpeg.exe` và `ffprobe.exe` vào `./ffmpeg/` (Windows), hoặc cài FFmpeg và đảm bảo có trong `PATH`.
- **Không có âm thanh đầu ra** (dù chọn `Match`):  
  Một số video **không có** track audio; app sẽ xuất video-only nếu cần.
- **Dừng ở 0% hoặc báo lỗi ghi file**:  
  Kiểm tra quyền ghi thư mục Output và chắc chắn file không đang mở bởi chương trình khác.
- **Đường dẫn Unicode phức tạp**:  
  Nếu FFmpeg lỗi, thử chuyển video sang đường dẫn ngắn/gọn để kiểm tra.

---

## 🛠️ Build từ mã nguồn (tùy chọn)

> Cần Python 3.11/3.12 và `pyinstaller`.

```bash
pip install pyinstaller
```

### Windows (.exe, one-file)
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
Chuyển `nct_logo.png` → `nct_logo.icns` (dùng `iconutil`), sau đó:
```bash
pyinstaller app.py \
  --name "VideoBatchSpeedApp" \
  --windowed \
  --icon nct_logo.icns \
  --add-binary "ffmpeg/mac/ffmpeg:ffmpeg" \
  --add-binary "ffmpeg/mac/ffprobe:ffmpeg" \
  --add-data "nct_logo.png:."
```
**Lưu ý:** Nếu macOS cảnh báo app từ “nhà phát triển không xác định”, hãy `codesign` cục bộ hoặc cho phép chạy trong System Settings.

---

## 🧩 Ghi chú kỹ thuật

- Encoder: **H.264 (libx264)** + **AAC** (khi chọn `Match`).
- Video dùng `setpts`; Audio dùng **chuỗi `atempo`** (mỗi node 0.5–2.0).
- Nếu có thư mục `./ffmpeg/` trong cùng folder ứng dụng, app sẽ **ưu tiên** dùng bản đó; nếu không sẽ dùng FFmpeg trên `PATH`.
- Icon cửa sổ dùng `nct_logo.png`; icon file `.exe` dùng `nct_logo.ico`.

---

## 🤝 Hỗ trợ & Liên hệ

- Website: **[www.nghiencuuthuoc.com](https://www.nghiencuuthuoc.com)**
- PharmApp: **[www.pharmapp.vn](https://www.pharmapp.vn)**
- Zalo: **+84 888 999 311**
- Ủng hộ phát triển:  
  - 💝 **NCT**: https://www.nghiencuuthuoc.com/p/donate.html  
  - 💙 **PharmApp**: https://www.pharmapp.vn/Donate

---

## 📄 Bản quyền

© 2025 Nghiên Cứu Thuốc — PharmApp. Mọi quyền được bảo lưu.  
Khi phân phối binary có sửa đổi, vui lòng kèm ghi nhận bản quyền FFmpeg theo giấy phép của họ.
