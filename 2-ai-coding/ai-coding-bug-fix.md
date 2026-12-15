# 2. AI Coding Bug & Fix Log

## Overview
During development and cloud deployment of **AI-07 Personal Expense Budget Advisor** (`app.py`), several issues occurred in AI-generated code. Below is the critical production bug discovered after deploying to Streamlit Community Cloud, how it was diagnosed, and the exact fix implemented.

---

## Bug Found: Silent `st.secrets` Failure & False "Connected" Status

### Original AI-Written Code (`app.py`)
```python
def get_groq_api_key() -> tuple[str | None, str]:
    load_dotenv(dotenv_path=PROJECT_ROOT / ".env", override=False)

    # 1. Try Streamlit secrets first
    try:
        secret_val = st.secrets.get("GROQ_API_KEY") if hasattr(st, "secrets") else None
        if isinstance(secret_val, str) and _is_valid_key(secret_val):
            return secret_val.strip(), "Streamlit Secrets"
    except Exception:
        # st.secrets raises if secrets.toml does not exist or cannot be parsed
        pass

    # 2. Fallback to environment variable
    env_val = os.getenv("GROQ_API_KEY", "").strip()
    if _is_valid_key(env_val):
        return env_val, "Environment Variable"

    return None, "Not Configured"
```
And in `main()` sidebar:
```python
if api_key:
    st.success(f"Connected ({key_source})")
else:
    st.error("API Key Missing")
```

### How the Bug Was Found
1. After deploying to Streamlit Community Cloud (`https://lokeshwaran-rp-expense-budget-advisor-ai-app-yvw3r7.streamlit.app/`), the sidebar displayed **`API Key Missing`** with no diagnostic reason.
2. Inspecting the code revealed two flaws:
   - **Silent failure & rigid lookup:** `except Exception: pass` hid whether `st.secrets` was empty, contained a TOML parse error, used a placeholder (`YOUR_NEW_GROQ_API_KEY`), used lowercase (`groq_api_key`), or nested the key under a TOML section (`[secrets]`).
   - **False positive connection badge:** The sidebar displayed `Connected` merely because a non-empty string existed—never verifying with Groq whether the key was valid, expired (`401`), or rate-limited (`429`).

---

## The Fix Implemented (`app.py`)

1. Added `_clean_key_value()`, `_lookup_secret_case_insensitive()`, and `inspect_groq_api_key()` to:
   - Check direct `GROQ_API_KEY`, case-insensitive keys, and 1-level TOML sections safely.
   - Surface safe non-secret diagnostics (key names only—never key values) distinguishing missing keys, placeholders, and TOML parse errors.
2. Added `verify_groq_connection()` using `openai/gpt-oss-20b` + a sidebar **Test Groq Connection** button, distinguishing all 6 real states:
   - `API Key Missing`
   - `API Key Detected`
   - `API Connected` *(shown only after a real API response succeeds)*
   - `Invalid API Key` (`401`)
   - `API Rate Limit` (`429`)
   - `Network/Connection Error`

```python
def verify_groq_connection(client: Any, model: str = GROQ_MODEL) -> dict[str, str]:
    try:
        response = client.chat.completions.create(
            model=model,
            temperature=0.0,
            max_tokens=5,
            messages=[{"role": "user", "content": "Reply with OK"}],
        )
        if getattr(response, "choices", None):
            return {"state": "API Connected", "message": f"Verified live connection to `{model}`."}
    except Exception as exc:
        lower = str(exc).lower()
        if "401" in lower or "invalid api key" in lower or "authentication" in lower:
            return {"state": "Invalid API Key", "message": "Groq rejected the key (401)."}
        if "429" in lower or "rate limit" in lower:
            return {"state": "API Rate Limit", "message": "Rate limit (429) reached."}
        return {"state": "Network/Connection Error", "message": "Could not reach Groq API."}
```

### Verification After Fix
- **Valid key live test:** Returned `{'state': 'API Connected', ...}` against `openai/gpt-oss-20b`.
- **Invalid key live test:** Returned `{'state': 'Invalid API Key', ...}` on `401`.
- **Deployed Streamlit Cloud check:** Reloading the live URL confirmed the new `Test Groq Connection` button and diagnostic message (`GROQ_API_KEY was not found in Streamlit Secrets or environment variables.`), proving Cloud Secrets on that app instance needed to be saved and rebooted.

---

## Secondary UI Bug Found & Fixed (`st.data_editor` & `use_container_width`)
- **How found:** Running Streamlit `AppTest` against `app.py` on Streamlit `1.68.0`.
- **Bug:** Fixed widget key `"manual_category_editor"` risked retaining stale edits after AI categorisation updated `st.session_state["expenses_df"]`, and `use_container_width=True` emitted deprecation warnings.
- **Fix:** Added a `data_version` counter in `st.session_state` (`key=f"manual_category_editor_{st.session_state['data_version']}"`) and replaced `use_container_width=True` with `width="stretch"`. Re-running `AppTest` passed with zero warnings and zero exceptions.
