# Productivity Sample 1: AI-Made Project Summary

**Generated Using:** Groq (`openai/gpt-oss-20b`)  
**Topic:** AI-07 Personal Expense Budget Advisor — Portfolio Overview  

---

## AI-Generated & Verified Summary

> AI-07 Personal Expense Budget Advisor is a Python web application built with Streamlit, Pandas, and Plotly for interactive financial tracking. It ingests 115 synthetic Indian monthly transaction records, automatically categorises 86 blank rows into six allowed categories using Groq's `openai/gpt-oss-20b` model, and computes all financial totals deterministically in Pandas—separating ₹64,537.00 in gross spending, ₹969.00 in negative refunds, and ₹63,568.00 in net spending. Reliability is backed by 14 executed test cases covering CSV validation, error handling, Streamlit `AppTest` UI checks, and live Groq API verification.

---

## What I Verified

1. **Numbers Checked Against Pandas Output:** Verified `115` total rows, `86` blank categories, `₹64,537.00` gross spending, `₹969.00` negative refunds, `₹63,568.00` net spending, and `14` test cases directly against `generate_data.py` and `test-log.md`.
2. **Terminology Correction Applied:** The raw AI draft originally wrote *"a ₹63,568 net balance"*, which could be mistaken for a bank account balance. I corrected this to **`₹63,568.00 in net spending`**.
3. **Model & Word-Count Check:** Confirmed the model name matches `openai/gpt-oss-20b` in `app.py` and the summary stays concise (`95` words).
