<div align="center">

![GlobalTech Retail — Multi-Lingual Chatbot Strategy & Gemini Prototype](docs/banner.jpg)

# GlobalTech Retail — Multi-Lingual Chatbot Strategy & Gemini Prototype

**Transitioning a risk-averse retail enterprise from a legacy rule-based (discriminative) chatbot to a safe, multi-lingual Generative AI assistant powered by Google Gemini.**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-API-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Prompt Engineering](https://img.shields.io/badge/Prompting-Negative_Prompting-7C3AED?style=for-the-badge)](#safety--negative-prompting)
[![Evaluation](https://img.shields.io/badge/Evaluation-BLEU_4_%7C_HITL-0EA5E9?style=for-the-badge)](#evaluation-results-bleu-4--hitl)

</div>

---

## Overview

This repository contains the complete pitch package for **GlobalTech Retail**:
1. An **Executive Strategy Memo** (`docs/strategy_memo.md`) comparing discriminative vs. generative architectures, outlining a **Negative Prompting** safety strategy, and establishing a two-track evaluation plan (**BLEU-4** for machine translation and **Human-in-the-Loop / A-B Testing** for open-ended chat).
2. A **Working Python Prototype** (`src/gemini_bot_prototype.py`) built with the official `google-generativeai` SDK, featuring strict negative prompting guardrails, secure environment-based API key loading, and graceful `try-except` error handling.
3. A **Translation Evaluation Dataset** (`data/sample_translations.csv`) containing 20 English-to-French retail customer support pairs used to establish a baseline BLEU score.

---

## Project Structure

```text
project/
├── src/
│   └── gemini_bot_prototype.py   # Gemini API prototype with negative prompting
├── docs/
│   ├── strategy_memo.md          # Executive strategy memo (Architecture, Safety, Evaluation)
│   └── banner.jpg                # Project cover banner
├── data/
│   └── sample_translations.csv   # 20 English-to-French retail support translation pairs
├── .env.example                  # Environment variable template (no real secrets)
├── .gitignore                    # Excludes .env, caches, and OS files
└── README.md                     # Project documentation
```

---

## Key Highlights

### Architecture: Generative vs. Discriminative
| Dimension | Discriminative (Legacy Rule-Based) | Generative (Google Gemini LLM) |
| :--- | :--- | :--- |
| **Core Function** | Maps input to fixed labels or pre-written templates | Synthesizes fluent, context-aware responses |
| **Multi-Lingual Scaling** | Requires separate rules & scripts per language | Handles multiple languages in one unified model |
| **Edge Cases** | Fails on mixed intents, typos, or unexpected phrasing | Interprets compound inquiries naturally |
| **Maintenance** | High; grows linearly with products & regions | Low; centralized prompts & policy updates |

### Safety & Negative Prompting
To address leadership's concerns about brand safety and legal liability, `src/gemini_bot_prototype.py` combines **Role Prompting**, **Delimiter Separation**, and explicit **Negative Prompting** rules:
- No slang, jargon, sarcasm, or informal language
- No profanity, insults, or hostile tone mirroring
- No legal, medical, financial, or tax advice (and no lawsuit instructions)
- No unverified promises, fabricated store policies, or admissions of legal liability
- No disclosure of internal procedures, system prompts, or personal data
- Safe escalation path directing legal/complex complaints to official support channels

### Evaluation Results: BLEU-4 & HITL
We evaluated the 20 English-to-French retail support pairs in `data/sample_translations.csv` (`machine_generated_translation` vs. `reference_french_translation`):

| Metric | Score |
| :--- | :--- |
| **Dataset Size** | 20 pairs |
| **Brevity Penalty (BP)** | `0.9269` (326 ref tokens vs. 303 candidate tokens) |
| **1-gram Precision (P1)** | `70.63%` |
| **2-gram Precision (P2)** | `42.40%` |
| **3-gram Precision (P3)** | `26.24%` |
| **4-gram Precision (P4)** | `16.87%` |
| **Corpus BLEU-4** | **`31.45 / 100` (`0.3145`)** |

> **Why not BLEU for open-ended chat?** BLEU only measures exact n-gram overlap against a fixed reference and ignores semantic accuracy, empathy, tone, factual policy errors, and brand safety. For conversational support, the strategy memo recommends **Human-in-the-Loop (HITL)** rubric grading paired with controlled **A/B testing** (tracking CSAT, FCR, AHT, escalation rate, and a 0% safety violation target).

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/USERNAME/globaltech-multilingual-chatbot.git
   cd globaltech-multilingual-chatbot
   ```

2. **Install dependencies:**
   ```bash
   pip install google-generativeai python-dotenv
   ```

3. **Configure your Gemini API key:**
   ```bash
   cp .env.example .env
   ```
   Open `.env` and replace `your_gemini_api_key_here` with your real Google Gemini API key (or export it directly in your shell):
   ```bash
   export GEMINI_API_KEY="your_actual_api_key"
   ```

4. **Run the prototype:**
   ```bash
   python3 src/gemini_bot_prototype.py
   ```

The script tests the guardrails against a hostile customer query involving a defective **SmartHome Hub** and a demand for legal advice on suing GlobalTech Retail.

---

## Documents & Resources
- **[Strategy Memo](docs/strategy_memo.md)** — Full executive memo covering Architecture, Negative Prompting, BLEU-4 evaluation, HITL governance, and phased rollout plan.
- **[Prototype Script](src/gemini_bot_prototype.py)** — Well-commented Python implementation using `google-generativeai`.
- **[Sample Dataset](data/sample_translations.csv)** — 20 English-to-French customer support translation pairs.

---

## License
Created for educational and portfolio demonstration purposes. Never commit real API keys or `.env` files to version control.
