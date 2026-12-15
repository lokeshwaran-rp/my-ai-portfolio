# 3. Productivity Samples (AI-Generated & Human-Verified)

All three productivity artefacts below were drafted using Groq (`openai/gpt-oss-20b`) and manually verified/corrected against actual project data before inclusion.

---

## Sample 1: AI-Made Project Summary (Final Verified Version)

> AI-07 Personal Expense Budget Advisor is a Python web application built with Streamlit, Pandas, and Plotly for interactive financial tracking. It ingests 115 synthetic Indian monthly transaction records, automatically categorises 86 blank rows into six allowed categories using Groq's `openai/gpt-oss-20b` model, and computes all financial totals deterministically in Pandas—separating ₹64,537.00 in gross spending, ₹969.00 in negative refunds, and ₹63,568.00 in net spending. Reliability is backed by 14 executed test cases (CSV validation, error handling, Streamlit `AppTest` UI checks, and live Groq API verification).

### What I Verified
- Checked all figures against live Pandas output (`115` rows, `86` blank categorised, `₹64,537.00` gross, `₹969.00` refunds, `₹63,568.00` net, `14` test cases).
- **Correction made from raw AI draft:** The raw AI output described `₹63,568` as `"a ₹63,568 net balance"`, which was imprecise—corrected to **`₹63,568.00 in net spending`** so it is not confused with a bank balance.

---

## Sample 2: AI-Made Submission Email

**Subject:** Submission of AI-07 Personal Expense Budget Advisor Mini-Project – Lokeshwaran R P  

Dear `[Trainer Name]`,

I hope you are doing well. I am writing to submit my AI-07 Personal Expense Budget Advisor mini-project and portfolio for the T.I.M.E. Generative AI module (`Batch: [Add Batch]`).

- **GitHub Portfolio & Mini-Project Repository:** https://github.com/lokeshwaran-rp/my-ai-portfolio  
- **Live Demo (Streamlit App):** https://lokeshwaran-rp-expense-budget-advisor-ai-app-yvw3r7.streamlit.app/  

The repository contains the full source code (`app.py`, `generate_data.py`), documented system/user prompts, synthetic Indian transaction dataset (`data/monthly_expenses.csv`), test log with prompt improvement evidence, and setup instructions.

Please let me know if you need any additional details. Thank you for your guidance.

Best regards,  
Lokeshwaran R P  
`[Email]` | `[Phone]`

### What I Verified
- Verified both URLs point to the exact existing GitHub repository and live Streamlit Cloud deployment (no invented links).
- Verified no personal API keys, fake batch codes, or unverified claims were included; kept `[Trainer Name]`, `[Add Batch]`, `[Email]`, and `[Phone]` as explicit placeholders.

---

## Sample 3: AI-Made 6-Slide Presentation Outline (Corrected After Verification)

**Slide 1 – Problem Statement**  
- Students track UPI, card, and cash expenses across apps without unified categories.  
- Manual categorisation is slow, while relying on LLMs for rupee arithmetic risks hallucinations.  
- Solution goal: combine Groq NLP categorisation with 100% deterministic Pandas calculations.

**Slide 2 – Architecture & Workflow**  
- **CSV Upload & Validation:** Checks 5 required columns, dates, and numeric amounts without dropping rows.  
- **Groq Categorisation:** Sends only `{id, description}` for blank rows to `openai/gpt-oss-20b`.  
- **Pandas & Plotly Dashboard:** Computes totals/refunds/budget gaps and renders interactive charts + CSV export.

**Slide 3 – Pandas vs AI Separation**  
- **Pandas owns all math:** Gross spending, refunds (`amount < 0`), net spending, averages, shares, and budget status.  
- **Groq owns language tasks:** Expense classification, 3 saving opportunities, and ≤ 120-word friendly summary.  
- Strict JSON schema validation rejects malformed responses or unrecognised categories.

**Slide 4 – Live Demo & Observed Results**  
- Loaded 115 synthetic Indian monthly transactions (`86` blank categories, `4` refunds = `-₹969.00`).  
- Groq classified **86/86** blank rows (`0` remaining); Pandas computed `₹63,568.00` net spending vs budget.  
- Generated 3 actionable saving opportunities and an 86-word summary + `categorised_expenses.csv`.

**Slide 5 – Prompt Improvement & Testing**  
- **14 test cases passed:** Empty/invalid CSVs, missing columns, exact/overspent budgets, `401`/`429` API errors, and `AppTest` UI checks.  
- **Live prompt fix:** `SAVINGS_SYSTEM_PROMPT` v1 mislabelled `share_percent` of gross spending (`25.49%` Food) as `% of total budget`.  
- Adding Rule 6 fixed all 3 recommendations to cite `"% of total spending"` accurately.

**Slide 6 – Responsible AI & Security**  
- **Privacy & Data Minimisation:** Synthetic data only; no bank/UPI IDs; only `{id, description}` sent for categorisation.  
- **Secrets Hygiene:** `GROQ_API_KEY` stored in Streamlit Cloud Secrets / gitignored `.streamlit/secrets.toml` (never in Git).  
- **Transparency:** Explicit disclaimer that AI tips are general budgeting guidance, not financial advice.

### What I Verified (Crucial Corrections Applied!)
When `openai/gpt-oss-20b` first drafted Slide 1–6 without all project constraints, it hallucinated **four false claims** that I caught and removed:
1. Raw AI wrote *"pull transaction history from bank APIs"* → **Corrected** to CSV upload/sample CSV (our app explicitly avoids bank APIs/credentials).
2. Raw AI wrote *"3-month statement → 12 spend categories"* → **Corrected** to 1-month 115-row dataset and strictly 6 categories (`Food`, `Travel`, `Bills`, `Shopping`, `Health`, `Other`).
3. Raw AI invented fake impact stats (*"15% reduction in discretionary spend, 20% increase in savings rate"*) → **Replaced** with actual observed test results (`86/86` rows, `₹63,568.00` net, `86-word` summary).
4. Raw AI claimed *"local model inference"* → **Corrected** to Groq cloud API (`openai/gpt-oss-20b`) with data minimisation.
