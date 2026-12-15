# 🎓 Study Assistant — One Question, Two Teachers

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![Gradio](https://img.shields.io/badge/UI-Gradio-FF7C00?logo=gradio&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Gemini_2.5_Flash-4285F4?logo=google&logoColor=white)

> **Ask a question, pick a voice, get an answer.**  
> A small Gradio app that answers study questions as either a friendly tutor or a strict academic professor, both running on Gemini 2.5 Flash.

---

## 🌟 Key Features

- 🧑‍🏫 **Friendly persona**: enthusiastic, beginner-friendly explanations with analogies and real-world examples, then a follow-up question to check you actually understood.
- 🎓 **Academic persona**: formal, precise terminology, structured answers, the tone of a university professor.
- 🌡️ **Tuned for studying**: temperature `0.4` and a 2,000-token cap, so answers stay focused instead of rambling.
- 🖥️ **Minimal interface**: a question box, a personality switch and the answer. Nothing else in the way.

---

## 🧠 How It Works

Each persona is a system prompt in `app (1).py`. The app sends your question to **Gemini 2.5 Flash** with the chosen persona's instructions, then shows the response.

```python
personalities = {"Friendly": "...", "Academic": "..."}
```

---

## 🚀 Run It Locally

1. Install the dependencies:
   ```bash
   pip install -r "requirements (1).txt"
   ```
2. Set your key:
   ```bash
   export GEMINI_API_KEY=your_gemini_key
   ```
3. Start it:
   ```bash
   python "app (1).py"
   ```

Gradio prints a local URL. Open it, type a question, and switch between **Friendly** and **Academic**.

The files kept the `(1)` suffix from the original download, so the entry point is `app (1).py`, not `app.py`.
