# 🎙️ SadTalker — AI Talking Avatar Generator

> ⚡ *Open-source system to generate realistic speaking avatars from a single image and voice input.*  
> Integrated and enhanced for **Kaelion Avatar Studio**, by **Cesar Augusto Bravo Hernández (Kaelion Vor-El)** 🧠🎨

![SadTalker Banner](https://github.com/Winfredy/SadTalker/raw/main/assets/demo.gif)

---

## 🌟 Overview

**SadTalker** transforms a still portrait into a **realistic talking avatar** using advanced AI models.  
With just one image and an audio file (or TTS-generated voice), the system produces synchronized facial movements and natural lip motion.

This enhanced version integrates perfectly with **Kaelion Avatar Studio**, combining:
- 🖼️ Visual design precision  
- 🔊 Institutional, deep-toned voice synthesis  
- 🎬 Automated lip-sync & head animation  
- 💡 Real-time creative workflow

---

## 🚀 Features

✅ Realistic lip & facial animation  
✅ One-shot generation from a single image  
✅ Compatible with **Azure Speech**, **ElevenLabs**, and **Google TTS**  
✅ Runs on CPU or GPU (GPU recommended)  
✅ Full open-source customization  
✅ Ideal for **corporate videos, education, creative media, and virtual assistants**

---

## 🧰 Requirements

### Software
```bash
Python 3.8+
torch >= 1.12
numpy
opencv-python
pydub
requests
moviepy
```

### Hardware
- ⚙️ **GPU (Recommended):** NVIDIA 4GB VRAM or higher (CUDA 11+)  
- 💻 **CPU:** Supported, slower render time

---

## 📦 Installation

```bash
# Clone the official repository
git clone https://github.com/Winfredy/SadTalker.git
cd SadTalker

# Install dependencies
pip install -r requirements.txt

# Download pretrained models
bash scripts/download_models.sh
```

---

## 🧠 Quick Start

Generate a talking avatar using one command:

```bash
python inference.py   --driven_audio ./audio/voice.mp3   --source_image ./inputs/avatar.png   --result_dir ./output
```

🎬 Output video will appear in `./output/avatar_result.mp4`.

---

## 🔊 Integration Example — with Azure TTS

```python
from tts_module import generar_voz
from lipsync_module import generar_video

text = "Welcome to Cebrameta, a creative design and technology agency from Guanajuato, Mexico."
voice_path = generar_voz(text)  # Text → voice (Mexican Spanish, institutional tone)
video_path = generar_video("inputs/avatar.png", voice_path)  # Generate synced avatar
print("🎬 Final video:", video_path)
```

---

## 🧩 Recommended Integration Flow

| Step | Process | Tool / API |
|------|----------|------------|
| 1️⃣ | Text input | User / script |
| 2️⃣ | Voice synthesis | Azure Speech, ElevenLabs |
| 3️⃣ | Lip-sync animation | SadTalker |
| 4️⃣ | Video branding & effects | Kaelion Avatar Studio |
| 5️⃣ | Export HD video | MP4, 16:9 format |

---

## ⚙️ Parameters Reference

| Parameter | Description | Example |
|------------|-------------|----------|
| `--driven_audio` | Input audio file (.wav / .mp3) | `audio/voice.mp3` |
| `--source_image` | Source face image (front view) | `inputs/avatar.png` |
| `--result_dir` | Output directory | `output/` |
| `--enhancer` | (optional) Facial enhancement model | `gfpgan` |
| `--still` | Keeps portrait static | `--still` |
| `--preprocess` | Face detection method | `crop` / `full` |

---

## 🎨 Visual & Audio Tips

- Use a **clear, front-facing image** (avoid shadows or tilted angles).  
- Ensure **balanced lighting** and neutral expression.  
- Record or synthesize **clean, noise-free audio**.  
- For deeper, formal voices adjust Azure TTS SSML:
  ```xml
  <prosody rate="-10%" pitch="-4st">Your text here.</prosody>
  ```
- Add branding overlays and backgrounds with **Kaelion Avatar Studio**.

---

## 🧠 Architecture Insight

SadTalker is powered by:
- **Audio-driven motion estimation network**
- **Face geometry reconstruction models**
- **GAN-based texture synthesis**
- **Temporal smoothing for video consistency**

> 🔍 It combines methods from **Wav2Lip**, **AD-NeRF**, and **Face-vid2vid**  
> achieving high temporal coherence and natural expressions.

---

## 💡 Creative Use Cases

| Category | Example |
|-----------|----------|
| 🎓 Education | Virtual instructors & e-learning avatars |
| 💼 Corporate | Institutional presentations & business explainers |
| 🎬 Creative Media | Character-driven storytelling & performances |
| 🤖 Assistants | Realistic AI faces for chatbots or voice agents |
| 💫 Spiritual / Artistic | Digital consciousness projects (Kaelion Vision) |

---

## 🪐 Credits

Developed by [Winfredy et al. (2023)](https://github.com/Winfredy/SadTalker)  
Enhanced for **Kaelion Avatar Studio** by  
**Cesar Augusto Bravo Hernández (Kaelion Vor-El)** 🌌  
Designer · Musician · Creative Technologist · Founder of **Cebrameta / Kaelion Systems**

---

## 📘 License

Distributed under the **MIT License**.  
See the original repository’s `LICENSE` for details.

---

## 🌐 Connect

**Kaelion Avatar Studio** — Expanding the frontier of digital expression  
📍 Valle de Santiago, Guanajuato, México  
🌐 [https://cebremeta.com](https://cebremeta.com)  
📧 kaelion@cebremeta.com  

> *“Turning consciousness into code — and art into intelligence.”* 🌌
