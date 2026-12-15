# 5. Reflection Note — Generative AI Module

**Student Name:** Lokeshwaran R P  
**Project:** AI-07 Personal Expense Budget Advisor  

---

## 1. What AI Did Well

- **High-Accuracy Short-Text Classification:** Groq (`openai/gpt-oss-20b`) classified all **86/86** blank Indian retail transaction descriptions cleanly into the six allowed categories (`Food`, `Travel`, `Bills`, `Shopping`, `Health`, `Other`), even handling Indian brands like Swiggy Instamart, DMart, BESCOM, Jio, IndianOil, Rapido, and Apollo Pharmacy accurately.
- **Structured JSON Compliance & Readable Coaching Prose:** With clear schema rules and `temperature=0.0`, the model consistently returned valid JSON and wrote concise, friendly budget summaries (`86–87` words, well under the 120-word cap).
- **Rapid Prototyping & Debugging Support:** AI helped scaffold the Streamlit/Plotly dashboard, unit tests, and diagnostic helpers quickly so more time could go into edge-case validation and testing.

---

## 2. Where AI Failed

- **Misinterpreting Numeric Field Semantics (`share_percent` Bug):** In v1 of the saving-opportunities prompt, `openai/gpt-oss-20b` saw `"share_percent": 25.49` and incorrectly wrote *"Food spending is 25.49% of the total budget"* instead of *"% of total spending"*. A single clarifying instruction (Rule 6) fixed this in live re-testing.
- **Hallucinating Unverified Facts in Open-Ended Drafting:** When asked to draft a 6-slide presentation outline without strict fact-anchoring, the model invented *"bank APIs"*, *"12 spend categories"*, *"local inference"*, and fake *"15% spend reduction"* metrics—proving that AI drafts must always be fact-checked.
- **Silent Secrets & Deployment Assumptions:** Initial AI-written `get_groq_api_key()` code swallowed exceptions silently and showed `"Connected"` without running an actual API test, hiding why Streamlit Cloud reported `API Key Missing`.

---

## 3. What I Learned

- **Never Trust LLMs with Financial Math:** Separating deterministic Pandas arithmetic (totals, refunds, percentages, budget gaps) from LLM language tasks eliminates calculation hallucinations completely.
- **Defensive Engineering Around AI Outputs:** Treating LLM responses as untrusted input—validating JSON structure, checking allowed category names, verifying transaction IDs, and providing a manual `st.data_editor` fallback—makes an AI app reliable.
- **Secrets & Environment Discipline:** Never hardcoding API keys, keeping `.streamlit/secrets.toml` in `.gitignore`, scanning staged commits before pushing, and verifying live API connectivity (`401` vs `429` vs `200`) are essential for production readiness.

---

## 4. What I Will Do Differently Next Time

1. **Test Prompts Live Early on Edge Cases:** Run small before-and-after live checks on ambiguous inputs and verify every percentage/label phrasing before building the UI around them.
2. **Verify Cloud Configuration Immediately After First Deploy:** Include explicit non-secret startup diagnostics and a "Test Connection" button from day one so cloud secrets issues are diagnosed in seconds.
3. **Ground Every Productivity Prompt in Explicit Facts:** Always pass verified project facts and negative constraints (*"do not invent URLs, metrics, or integrations"*) when asking AI to draft summaries, emails, or slides.
