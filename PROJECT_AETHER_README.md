# ✦ Project Aether — Setup Guide ✦

## Files needed in the same folder
```
kaoru.py         ← main app (this file)
kaoru.env        ← your API key
kaoru.png        ← Kaoru character image (your finalized art)
kaoru_happy.png  ← (optional) happy expression
kaoru_shy.png    ← (optional) shy/blushing expression
kaoru_surprised.png ← (optional) surprised expression
```

---

## kaoru.env contents
```
NVIDIA_API_KEY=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
```

---

## Install dependencies (once)
```bash
pip install gradio requests python-dotenv edge-tts
```

---

## Run
```bash
python kaoru.py
```
Then open: http://localhost:7860

---

## Model options (edit MODEL in kaoru.py)
| Model                        | Speed  | Quality | Notes                  |
|------------------------------|--------|---------|------------------------|
| google/gemma-3-27b-it        | Fast   | Great   | ✅ Recommended default |
| google/gemma-4-31b-it        | Medium | Best    | Use if available       |
| meta/llama-3.3-70b-instruct  | Medium | Great   | Good fallback          |
| mistralai/mistral-7b-instruct| Fastest| Good    | Lightest option        |

---

## Voice options (edit TTS_VOICE in kaoru.py)
| Voice name                | Style             |
|---------------------------|-------------------|
| ja-JP-NanamiNeural        | ✅ Soft Japanese  |
| ja-JP-ShioriNeural        | Warm Japanese     |
| en-US-AriaNeural          | Soft English      |
| en-US-JennyNeural         | Friendly English  |

---

## Expression system
Kaoru auto-switches her image based on her reply content:
- **Shy/blushing** → kaoru_shy.png   (triggers on: blush, flustered, ehehe, w-well~)
- **Happy/excited** → kaoru_happy.png (triggers on: yay, wonderful, love, beams ♡♡)
- **Surprised** → kaoru_surprised.png (triggers on: ara~, oh!, really?!)
- **Default** → kaoru.png (everything else)

All extra expression images are optional — falls back to kaoru.png if missing.

---

## Future upgrades planned
- [ ] Animated sprite sheets (CSS keyframe swap between frames)
- [ ] Emotion-colored UI glow (pink blush overlay, golden happy glow)
- [ ] Whisper mic input (speak to Kaoru)
- [ ] Long-term memory (save conversations to JSON)
- [ ] Desktop widget mode (transparent floating window)
