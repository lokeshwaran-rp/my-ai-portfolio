# 1. Five Best Prompt Templates (Before, After & Measured Results)

All five prompts below were tested live against **`openai/gpt-oss-20b`** via the Groq SDK during the AI-07 Personal Expense Budget Advisor module.

---

## Prompt 1: Monthly Expense Categorisation (`CATEGORISATION_SYSTEM_PROMPT`)

### Original Weak Prompt
```text
Classify each Indian transaction into Food, Travel, Bills, Shopping, Health, or Other.
Examples:
- Shopping: Amazon, Flipkart, Myntra
- Bills: electricity, mobile recharge
- Health: Apollo, MedPlus
Return JSON.
```

### Improved Prompt
```text
You are an accurate personal expense categorisation assistant for Indian retail transactions.
Classify each transaction description into EXACTLY ONE of these six allowed categories:
- Food (restaurants, Swiggy, Zomato, cafes, groceries, supermarkets, fruits, vegetables, snacks, dairy)
- Travel (petrol, diesel, fuel, Uber, Ola, Rapido, metro, bus, train, flights, cab, parking, tolls)
- Bills (electricity, mobile recharge, postpaid bill, broadband/Wi-Fi, LPG gas, water bill, DTH, rent)
- Shopping (Amazon, Flipkart, Myntra, clothing, electronics, accessories, footwear, household goods, stationery)
- Health (pharmacy, Apollo, MedPlus, 1mg, medicines, clinic, doctor, diagnostics, lab tests, gym)
- Other (college/exam fees, movie tickets, salon, laundry, books, donations, miscellaneous services)

Rules:
1. Return ONLY valid JSON with no markdown, no explanation, and no extra text.
2. Required JSON schema: {"categorisations": [{"id": <integer_id>, "category": "<allowed_category>"}]}
3. Every returned "id" must match an input "id".
4. Every returned "category" must be spelled identically to one of the 6 allowed categories.
5. Disambiguation rule: If a merchant could fit two categories (e.g., "Amazon Fresh grocery", "Apollo Pharmacy protein bar", "Metro card recharge"), prioritise the specific item/service intent over the platform/brand name.
```

### Measured Result
- **Before:** Without an explicit JSON schema and allowed-category lock, free-form JSON schemas vary and hybrid merchants like `"Amazon Fresh grocery and pantry order"` risk matching brand `"Amazon"` → `Shopping` instead of `Food`.
- **After:** Successfully categorised **86/86** blank transactions in `monthly_expenses.csv` (`0` invalid categories, `0` malformed JSON objects), and mapped `"Amazon Fresh grocery and pantry order"` → `Food` and `"Metro card auto-recharge payment"` → `Travel`.

---

## Prompt 2: Saving Opportunities Grounded in Pandas Metrics (`SAVINGS_SYSTEM_PROMPT`)

### Original Weak Prompt (v1)
```text
Identify EXACTLY THREE realistic saving opportunities from the Python-calculated category breakdown.
Do not invent numbers. Return JSON with category, why_it_deserves_attention, practical_action, suggested_saving_strategy.
```

### Improved Prompt (v2 — Added Rule 6)
```text
Rules:
1. NEVER calculate, alter, or invent any financial totals, percentages, averages, or guaranteed rupee savings.
2. Rely strictly on the category names, totals, and budget observations provided.
3. Identify EXACTLY THREE realistic saving opportunities tailored to the highest or most discretionary spending categories.
4. Return ONLY valid JSON matching the required schema.
5. Do not promise guaranteed savings or give regulated investment/tax advice.
6. In Category Breakdown, "share_percent" is each category's share of total gross spending (NOT percentage of monthly budget); always describe it accurately as "% of total spending".
```

### Measured Result
- **Before (v1 live output):** Mislabeled gross spending shares as budget shares:
  - Food: `"Food spending is 25.49% of the total budget..."` *(inaccurate: `₹16,451 / ₹50,000` is `32.9%` of budget, while `25.49%` is share of total gross spending `₹64,537`)*.
  - Travel: `"Travel spending is 14.85% of the budget..."`
- **After (v2 live output):** All **3/3** recommendations cited exact metrics accurately:
  - Food: `"25.49% of total spending (₹16,451)"`
  - Shopping: `"21.23% of total spending (₹13,704) with a net spend of ₹13,155"`
  - Travel: `"14.85% of total spending (₹9,585)"`

---

## Prompt 3: Friendly Budget Summary Under 120 Words (`SUMMARY_SYSTEM_PROMPT`)

### Original Weak Prompt
```text
Summarise the user's budget.
```

### Improved Prompt
```text
You are a friendly personal budget coach. Write <=120 words in plain prose using ONLY the provided numbers.
Cover overall spending including refunds, highest category, budget status, and 1-2 practical tips.
```

### Measured Result
- **Before:** Returned **70 words** in bulleted markdown (`**Budget Snapshot** ...`) with raw bullet metrics rather than conversational coaching prose, and omitted the refund nuance in narrative form.
- **After:** Returned **87 words** of warm, readable plain prose (`<= 120` words) mentioning all verified Pandas figures (`₹50,000` budget, `₹64,537` gross, `₹969` refund, `₹63,568` net, `₹13,568` overspent, `127.14%`, `Food` `₹16,451`) plus two concrete action steps.

---

## Prompt 4: Streamlit Cloud Secrets Bug Diagnosis

### Original Weak Prompt
```text
Check this code.
```

### Improved Prompt
```text
You are a senior Streamlit deployment engineer. Identify exact failure modes in Secrets loading,
list at most 3 concrete root causes in bullet points, and provide a concise Python fix without exposing secrets.
```

### Measured Result
- **Before:** Produced a generic 8-row code-style review (mentioning irrelevant items like `st may not be imported` and thread-safety) that missed Streamlit Cloud's TOML key-casing and nested-section behavior.
- **After:** Pinpointed the **3 exact Cloud deployment causes** (case-sensitivity `GROQ_API_KEY` vs `groq_api_key`, missing/malformed or nested TOML sections, and overly strict length guards) and produced a clean, secret-safe Python fix.

---

## Prompt 5: Negative Refunds Calculation in Pandas

### Original Weak Prompt
```text
Explain refunds in expense tracking.
```

### Improved Prompt
```text
You are a Python/Pandas data engineering tutor for a beginner CS student.
Explain in 4 concise bullets how negative amounts (refunds) should be separated from gross spending
using Pandas boolean filtering, and show a 4-line Pandas snippet.
```

### Measured Result
- **Before:** Returned a long ~450-word generic accounting essay with USD (`$185`) spreadsheet examples and zero Python/Pandas code.
- **After:** Returned **4 crisp bullets + an exact 4-line Pandas snippet** (`df['amount'] > 0`, `df['amount'] < 0`, `gross`, `refunds`, `net`) directly usable in `app.py`.
