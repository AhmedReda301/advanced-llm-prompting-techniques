# 🧠 AI Content Studio — Prompt Engineering Pipeline

> A full 6-stage LLM prompting pipeline that generates a complete marketing content package using advanced prompt engineering techniques.

---

## 📌 Overview

This project demonstrates a **structured cognitive pipeline** built on top of a HuggingFace LLM (Llama 3.2 3B Instruct). Instead of a simple one-shot prompt, the notebook chains 6 purpose-built prompting techniques together — each stage improving the quality and reliability of the final output.

The pipeline takes a product description as input and automatically produces a **publication-ready marketing content package** including a tagline, marketing email, LinkedIn post, and paid ad copy.

---

## 🎯 What I Built

| Stage | Technique | Purpose |
|-------|-----------|---------|
| 1 | **Cognitive Verifier Pattern** | Ask clarifying questions before acting |
| 2 | **Plan-and-Solve Strategy** | Build a strategy blueprint before writing |
| 3 | **Decomposition Prompting** | Break work into isolated subtasks |
| 4 | **Chain-of-Thought Reasoning** | Show reasoning before producing content |
| 5 | **Critique Pattern** | Evaluate output against 5 QA criteria |
| 6 | **Refine Pattern** | Polish based on critique + verify all fixes |

---

## 🚀 Key Skills Demonstrated

- **Prompt Engineering** — Cognitive Verifier, Chain-of-Thought, Critique & Refine patterns
- **LLM Pipeline Design** — Multi-turn conversation management with growing context history
- **Role-Based Prompting** — System / User / Assistant roles used intentionally across all stages
- **Temperature Control** — Analytical stages use `0.2`, creative stages use `0.7`
- **Token Usage Tracking** — Estimated token cost logged per stage with grand total summary
- **Baseline Comparison** — Side-by-side evaluation of one-shot vs. pipeline output quality

---

## 🗂️ Project Structure

```
advanced-llm-prompting-techniques/
│
├── llm_prompting_pipeline_marketing_studio.ipynb   # Main notebook (all 9 cells)
└── README.md                                  # This file
```

---

## 🔧 Setup & Usage

### 1. Open in Google Colab
Upload the `.ipynb` file to [Google Colab](https://colab.research.google.com/) and make sure you select a **GPU runtime** (Runtime → Change runtime type → T4 GPU).

### 2. Add your HuggingFace Token
Go to **Secrets** (🔑 icon in the left sidebar) and add:
```
Name:  HF_TOKEN
Value: your_huggingface_token_here
```
> You need a HuggingFace account with access to `meta-llama/Llama-3.2-3B-Instruct`.

### 3. Run All Cells in Order
Each stage builds on the previous one. **Do not skip cells.**

```
Cell 0  → Setup & model loading
Cell 1  → System prompt & product definition
Cell 2  → Stage 1: Cognitive Verifier
Cell 3  → Stage 2: Plan-and-Solve Blueprint
Cell 4  → Stage 3: Decomposition
Cell 5  → Stage 4: Chain-of-Thought Generation
Cell 6  → Stage 5: Critique (separate call)
Cell 7  → Stage 6: Refine & Polish
Cell 8  → Baseline comparison + token summary
Cell 9  → Reflection (Markdown)
```

---

## 📊 Pipeline vs. One-Shot: Why It Matters

| Dimension | Basic One-Shot | This Pipeline |
|-----------|---------------|---------------|
| Audience specificity | Generic | Named persona with defined pain points |
| Tone consistency | Varies across pieces | Enforced by blueprint tone rules |
| Reasoning visible | ❌ | ✅ Chain-of-Thought before each piece |
| Quality review | ❌ | ✅ 5-criteria critique by QA Reviewer role |
| Verified output | ❌ | ✅ Verification checklist confirms all fixes |
| Constraint adherence | May include vague claims | Locked in at Stage 1 |

---

## 🧪 Sample Product Used

**ResumeAI** — An AI-powered resume builder for job seekers and career changers. Analyzes job descriptions, rewrites resume bullets to match, scores ATS compatibility, and suggests missing keywords — all in under 2 minutes.

---

## 💡 What I Learned

Working through this project, I discovered that **the order of prompting techniques matters as much as the techniques themselves**. Separating the critique step (Stage 5) from the rewrite step (Stage 6) into two independent API calls was the single most impactful design decision — it forced the model to evaluate honestly instead of biasing its own review.

I also learned that **Chain-of-Thought reasoning acts as a debugging tool** before content is even written. Seeing the model's logic exposed whether it was using the right emotional trigger for the right channel — something invisible in a one-shot prompt.

---

## 📚 Techniques Referenced

- [Chain-of-Thought Prompting (Wei et al., 2022)](https://arxiv.org/abs/2201.11903)
- [Plan-and-Solve Prompting (Wang et al., 2023)](https://arxiv.org/abs/2305.04091)
- Cognitive Verifier, Critique & Refine Patterns — Jules White et al., Prompt Engineering course

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow?logo=huggingface)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)

- **Model:** `meta-llama/Llama-3.2-3B-Instruct`
- **Framework:** HuggingFace Transformers
- **Environment:** Google Colab (GPU)
- **Language:** Python 3.10

---

## 📄 License

This project is for educational purposes.