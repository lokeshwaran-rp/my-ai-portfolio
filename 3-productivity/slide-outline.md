# Productivity Sample 3: AI-Made Presentation Slide Outline

**Generated Using:** Groq (`openai/gpt-oss-20b`)  
**Purpose:** 6-slide project demonstration deck for AI-07 Personal Expense Budget Advisor  

---

## AI-Generated & Verified 6-Slide Outline

### Slide 1 – Problem Statement
- Students track UPI, card, and cash expenses across multiple apps without unified categories.
- Manual categorisation is tedious, while trusting an LLM with rupee arithmetic risks calculation errors.
- **Goal:** Combine Groq NLP categorisation with 100% deterministic Pandas financial calculations.

### Slide 2 – Architecture & Workflow
- **CSV Upload & Validation:** Verifies 5 required columns, valid dates, and numeric amounts without silently dropping rows.
- **Groq Categorisation:** Sends only `{id, description}` for blank rows to `openai/gpt-oss-20b`.
- **Pandas & Plotly Dashboard:** Computes totals, refunds, and budget gaps; renders charts and exports `categorised_expenses.csv`.

### Slide 3 – Pandas vs AI Separation
- **Pandas owns all math:** Gross spending, negative refunds (`amount < 0`), net spending, shares, averages, and budget alerts.
- **Groq owns language tasks:** Expense classification, 3 saving opportunities, and ≤ 120-word friendly summary.
- Strict JSON schema validation rejects malformed outputs or unrecognised categories.

### Slide 4 – Live Demo & Observed Results
- Loaded 115 synthetic Indian monthly transactions (`86` blank categories, `4` refunds totalling `-₹969.00`).
- Groq classified **86/86** blank rows (`0` remaining); Pandas computed `₹63,568.00` net spending against budget.
- Generated 3 saving opportunities, a concise friendly summary, and downloadable `categorised_expenses.csv`.

### Slide 5 – Prompt Improvement & Testing
- **14 test cases passed:** Empty/invalid CSVs, missing columns, exact/overspent budgets, `401`/`429` API errors, and `AppTest` UI checks.
- **Live prompt fix:** `SAVINGS_SYSTEM_PROMPT` v1 mislabelled `share_percent` of gross spending (`25.49%` Food) as `% of the total budget`.
- Adding Rule 6 fixed all 3 recommendations to report `"% of total spending"` accurately.

### Slide 6 – Responsible AI & Security
- **Privacy & Data Minimisation:** Synthetic data only; no bank/UPI IDs; only `{id, description}` sent for categorisation.
- **Secrets Hygiene:** `GROQ_API_KEY` stored in Streamlit Cloud Secrets / gitignored `.streamlit/secrets.toml` (never committed).
- **Transparency:** Explicit disclaimer that AI tips are general budgeting guidance, not professional financial advice.

---

## What I Verified (4 AI Hallucinations Caught & Corrected)

When `openai/gpt-oss-20b` drafted the first version of this slide outline without strict constraints, it invented **four inaccurate claims** that I identified and fixed during verification:
1. **Raw AI claim:** *"Pull transaction history from bank APIs."* → **Fixed:** App uses CSV upload / synthetic CSV and explicitly prohibits bank credentials or APIs.
2. **Raw AI claim:** *"3-month statement → 12 spend categories."* → **Fixed:** Dataset is 1 month (`115` rows) and strictly 6 allowed categories (`Food`, `Travel`, `Bills`, `Shopping`, `Health`, `Other`).
3. **Raw AI claim:** *"15% reduction in discretionary spend, 20% increase in savings rate."* → **Fixed:** Removed fabricated impact numbers and replaced with verified test metrics (`86/86` rows categorised, `₹63,568.00` net spending).
4. **Raw AI claim:** *"Local model inference."* → **Fixed:** App uses Groq cloud API (`openai/gpt-oss-20b`) with minimal payload (`{id, description}` only).
