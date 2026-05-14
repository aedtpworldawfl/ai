# ai
Artificial Intelligence at AEDTP WORLD | AEDTP WORLD FREE LICENSE (AWFL), #1 AI system
# 🤖 AEDTP WORLD AI – Free Local AI Assistant

**Live at:** [https://aedtpworldawfl.github.io/ai/](https://aedtpworldawfl.github.io/ai/)

A fully private, no‑API‑key, offline‑capable AI chat assistant that runs entirely inside your browser.  
Part of the **AEDTP WORLD** ecosystem, released under the **AEDTP WORLD FREE LICENSE (AWFL)**.

---

## ✨ Features

- **100% Free** – No API keys, no credit cards, no sign‑up.
- **Runs Locally** – The AI model is downloaded once (30–50 MB) and runs inside your browser using **WebAssembly**.
- **Offline Capable** – After the first load, you can disconnect from the internet and still chat.
- **Private** – Your conversations never leave your device. No server logs, no tracking.
- **Fast & Responsive** – Optimized tiny model (`llama2.c-stories15M`) that works even on mobile devices.
- **Modern UI** – Dark theme, markdown formatting (bold, code blocks, inline code), and smooth typing experience.

---

## 🚀 How to Use

1. **Open the AI** – Go to [https://aedtpworldawfl.github.io/ai/](https://aedtpworldawfl.github.io/ai/)
2. **Wait for the model to download** (first time only) – You'll see a status indicator: `📦 Downloading AI model...`
3. **Start chatting** – Type your question and press `Enter` (or click **Send**).
4. **Optional**: Clear the chat with the **🗑 Clear chat** button.

> **Note**: The model size is about 30 MB. It downloads once and caches in your browser. Subsequent loads are instant.

---

## 🛠️ How It Works

| Component | Technology |
|-----------|------------|
| AI Engine | [Transformers.js](https://huggingface.co/docs/transformers.js) – a port of Hugging Face Transformers to WebAssembly |
| Model | `Xenova/llama2.c-stories15M` – a tiny 15M‑parameter LLM (optimized for speed and size) |
| Runtime | Runs 100% client‑side in JavaScript, using your device's CPU |
| Storage | Model is cached via browser Cache API (no repeated downloads) |

The system prompt is set to:
> *"You are AWFL AI, a helpful, friendly, and concise assistant created by AEDTP WORLD."*

---

## 📁 Deployment on GitHub Pages

This AI is designed to be hosted on **GitHub Pages** without any backend. Follow these steps:

1. In your repository (e.g., `aedtpworldawfl/wiki` or a dedicated repo), create a folder named `ai`.
2. Place the `index.html` file (the full AI code) inside that folder.
3. Also place this `README.md` in the same folder (optional but recommended).
4. Commit and push to the `main` branch (or `gh-pages` branch if you use one).
5. Visit `https://aedtpworldawfl.github.io/ai/`



Built with ❤️ by AEDTP WORLD – Free AI for everyone.
