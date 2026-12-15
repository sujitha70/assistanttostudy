# Study Assistant

A small Gradio app that answers study questions in one of two voices: a friendly tutor that explains with analogies and asks a follow-up question to check you understood, or a strict academic professor that stays formal and detailed. Both run on Gemini 2.5 Flash.

## Run it

1. Install dependencies:
   ```bash
   pip install -r "requirements (1).txt"
   ```
2. Set your API key:
   ```bash
   export GEMINI_API_KEY=your_key
   ```
3. Start it:
   ```bash
   python "app (1).py"
   ```

Gradio prints a local URL. Open it, type a question, and pick Friendly or Academic.

The files kept the `(1)` suffix from the original download, so the entry point is `app (1).py`, not `app.py`.
