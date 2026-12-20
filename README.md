# GlobalTech Retail — Multi-Lingual Chatbot Strategy & Gemini Prototype

This repository contains the deliverables for the **GlobalTech Retail** pitch: an executive strategy memo recommending the transition from a legacy rule-based (discriminative) system to a Google Gemini–powered Generative AI assistant, and a working Python prototype demonstrating negative prompting guardrails.

## Project Structure

```text
project/
├── src/
│   └── gemini_bot_prototype.py   # Gemini API prototype with negative prompting
├── docs/
│   └── strategy_memo.md          # Executive strategy memo (Architecture, Safety, Evaluation)
├── data/
│   └── sample_translations.csv   # 20 English-to-French retail support translation pairs
├── .env.example                  # Template for environment variables
└── README.md                     # Setup and usage instructions
```

## Deliverables Overview

- **`docs/strategy_memo.md`**: Client-facing memo covering:
  - **Section 1: Architecture** — Generative vs. discriminative models and why Gemini is required for multi-lingual retail support.
  - **Section 2: Prompting Strategy & Risk Mitigation** — How negative prompting and layered guardrails protect brand safety and reduce liability.
  - **Section 3: Evaluation Plan** — Corpus BLEU-4 evaluation results on `data/sample_translations.csv` (**31.45 / 100**) and why open-ended chat requires Human-in-the-Loop (HITL) review and A/B testing instead of BLEU.
- **`src/gemini_bot_prototype.py`**: Securely loads `GEMINI_API_KEY` from the environment, configures `google-generativeai`, applies strict negative prompting rules, invokes `model.generate_content(...)` on `gemini-pro`, prints `response.text`, and handles errors gracefully with `try-except`.

## Setup & Usage

1. **Install dependencies:**
   ```bash
   pip install google-generativeai python-dotenv
   ```

2. **Configure your API key:**
   Copy `.env.example` to `.env` and insert your Gemini API key:
   ```bash
   cp .env.example .env
   ```
   Or export it directly in your terminal:
   ```bash
   export GEMINI_API_KEY="your_actual_api_key"
   ```

3. **Run the prototype:**
   ```bash
   python3 src/gemini_bot_prototype.py
   ```
