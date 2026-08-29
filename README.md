# 🏥 Project Sentinel — Doctor Gemma

**An all-in-one AI health & emergency response assistant, built on Google's Gemma model.**

Doctor Gemma is a single Gradio web app that combines disease prediction, emergency response, mental‑health crisis detection, first‑aid guidance, hospital location, medication‑interaction checking, live outbreak tracking, and voice input/output — all behind one natural‑language chat interface.

Built for the **Kaggle Gemma Hackathon 2025**.

> ⚠️ **Medical Disclaimer:** Doctor Gemma is an AI-assisted guidance tool. It is **not** a replacement for professional medical advice, diagnosis, or treatment. In a life-threatening emergency, call your local emergency number immediately (e.g. **112** in India, **911** in the US).

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🔬 Disease Prediction | Suggests likely conditions from symptoms, age, gender, and history |
| 🚨 Emergency Response | Classifies emergencies and gives step-by-step immediate action, with auto-detected location |
| ❤️ Vital Signs Interpreter | Analyzes heart rate, blood pressure, SpO2, temperature, glucose, etc. |
| 🚑 Triage Scoring | Assigns hospital-style priority levels (P1–P5) |
| 🧠 Mental Health Crisis Detection | Detects distress signals and responds with a calming, structured support plan + helplines |
| 🩹 First Aid Guidance | WHO/Red-Cross-style step-by-step first aid instructions |
| 🏥 Nearest Hospital Locator | Finds nearby hospitals/clinics via OpenStreetMap and plots them on a map |
| 💊 Medication Interaction Checker | Flags dangerous drug combinations and safer alternatives |
| 🦠 Live Outbreak Tracker | Pulls WHO/CDC health alerts and assesses regional risk |
| 📋 Session History & PDF Export | Saves past sessions and exports them as a PDF for doctor visits |
| 🎤 Voice Input & Output | Speech-to-text (Whisper) in, spoken responses (gTTS) out |
| 📍 Auto Location Detection | IP-based geolocation with reverse-geocoded address |

A built-in **feature router** (`route_query`) reads what you type or say and automatically sends it to the right module above — so the whole app can be used through one chat box.

---

## 🔧 Tech Stack

- **Core AI:** Google Gemma (`gemma-4-e4b-it`), 4-bit NF4 quantized
- **ML Framework:** HuggingFace Transformers, BitsAndBytes, Accelerate
- **Voice:** OpenAI Whisper (speech-to-text), Google TTS (text-to-speech)
- **Location:** IP geolocation + OpenStreetMap Nominatim (reverse geocoding)
- **Hospitals:** OpenStreetMap Overpass API + Folium maps
- **Outbreak data:** WHO & CDC RSS feeds
- **UI:** Gradio with custom CSS
- **Reports:** fpdf2 for PDF export
- **Platform:** Built and tested on Kaggle (T4 GPU)

---

## 🚀 How to Run

This project needs a **GPU** (Kaggle/Colab T4 or better) and access to the gated `google/gemma-4-e4b-it` model on HuggingFace.

### Option A — Run on Kaggle (recommended, matches how it was built)

1. Upload `notebook/Project_Sentinel.ipynb` to Kaggle as a new notebook, or open it directly in Kaggle's notebook editor.
2. Under **Settings → Accelerator**, select **GPU T4 x2** (or similar).
3. Request access to [`google/gemma-4-e4b-it`](https://huggingface.co/google/gemma-4-e4b-it) on HuggingFace if you haven't already (it's a gated model).
4. Add your HuggingFace token as a **Kaggle Secret** named `HF_TOKEN` (Add-ons → Secrets), so it's never exposed in the notebook itself.
5. Run all cells. The final cell launches the Gradio app and prints a public shareable link.

### Option B — Run on Google Colab

1. Open `notebook/Project_Sentinel.ipynb` in Colab.
2. Set **Runtime → Change runtime type → GPU**.
3. Add your HuggingFace token as a **Colab Secret** named `HF_TOKEN` (key icon in the left sidebar), or set it as an environment variable before running the login cell:
   ```python
   import os
   os.environ["HF_TOKEN"] = "your_token_here"  # don't commit this anywhere
   ```
4. Run all cells top to bottom.

### ⚠️ About the HuggingFace token

An earlier version of this notebook had a real HuggingFace token hardcoded in it. **That token has been removed and should be treated as compromised — regenerate a new one at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) if you haven't already.** The cleaned notebook in this repo reads the token from an environment variable (`HF_TOKEN`) instead. Never commit a token directly into a notebook or script.

---

## 📁 Repo Structure

```
project-sentinel/
├── notebook/
│   └── Project_Sentinel.ipynb   # the full annotated notebook — model loading, all features, Gradio UI
├── requirements.txt              # Python dependencies used across the notebook
├── LICENSE
└── README.md
```

---

## 🐛 Known Fixes Applied

- Removed a hardcoded HuggingFace API token from the model-login cell (replaced with an environment-variable-based login).
- Fixed a typo (`identify_and_responnd_emergency` → `identify_and_respond_emergency`) that would have crashed voice-based emergency reporting.
- Cleared stale execution outputs and widget metadata to keep the notebook file lightweight for GitHub.

---

## 🙋 About

Built for the Kaggle Gemma Hackathon 2025, exploring how a single open-weight model like Gemma can power a broad, accessible health and emergency-response tool — from disease triage to mental health support to first aid — all in natural language, with voice support for accessibility.

Contributions, issues, and forks are welcome.
