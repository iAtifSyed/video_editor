# 🎬 PyQt5 Video Editor (Cut, Join, Add Music) with Progress Bar

A lightweight **Python + PyQt5** desktop application for quick video editing:
- ✂️ Cut video without re-encoding (super fast for formats like MKV)
- 🔗 Join videos together
- 🎵 Add background music
- 📊 Progress bar for FFmpeg operations

---

## 📦 Requirements
- Python 3.8+ installed
- FFmpeg installed ([Download here](https://ffmpeg.org/download.html)) and added to system PATH

---

## 🛠 Installation

```bash
# 1. Clone repository
git clone https://github.com/YOUR_USERNAME/video-editor-gui.git
cd video-editor-gui

# 2. Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
# OR
source venv/bin/activate  # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt
