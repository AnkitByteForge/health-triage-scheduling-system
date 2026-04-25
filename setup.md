# Setup Instructions â€” Health Triage System

This guide helps you run the **Health Triage System** locally (Streamlit UI + SQLite DB + triage engine).

---

## 1) Prerequisites

- **Python 3.10+** (3.11 recommended)
- **pip** (comes with Python)

> **Windows users:** run commands in **PowerShell** (recommended) or CMD.

---

## 2) Project Structure (whatâ€™s where)

```
Health Triage System/
  data/                 # Local DB + generated artifacts (if any)
  src/
    app_streamlit.py    # Streamlit UI app
    triage_engine.py    # Core triage logic (LLM wrapper / rules)
    code_utils/         # DB, scheduler, config, PII utilities, etc.
  README.md
  requirements.txt
  test_cases.md
```

---

## 3) Create a Virtual Environment

### Windows (PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Confirm:
```bash
python --version
pip --version
```

---

## 4) Install Dependencies

```bash
pip install -r requirements.txt
```

If you hit build errors, upgrade pip tooling:
```bash
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

---

## 5) Configure Environment (recommended)

This project reads config via `src/code_utils/config.py` (typically from environment variables).

Create a **.env** file in the project root (optional but recommended):

```
# Example values â€” adjust as needed
OPENAI_API_KEY=YOUR_KEY_HERE
DB_PATH=./data/triage.db
```

Then make sure your app loads env vars (common options):

- If your code already uses **python-dotenv**, you're done.
- If not, you can export variables in your shell:

### Windows (PowerShell)
```powershell
$env:OPENAI_API_KEY="YOUR_KEY_HERE"
$env:DB_PATH="./data/triage.db"
```

### macOS / Linux
```bash
export OPENAI_API_KEY="YOUR_KEY_HERE"
export DB_PATH="./data/triage.db"
```

> If your project runs without an API key (rule-based mode), you can skip `OPENAI_API_KEY`.

---

## 6) Initialize / Reset the Database

Most versions of this project auto-initialize the DB on first run (via `init_db()`).
If you have a dedicated init script, run it. Otherwise, you can trigger initialization by starting the app.

**Clean reset (safe local dev):**
- Delete the DB file (if present): `data/triage.db`
- Restart the app (it will recreate tables)

Seed Initial Slots - under code_utils folder, it includes a seed.py script to populate the database with Time slots:
`python src/seed.py`
---

## 7) Run the Streamlit App

From the project root:

```bash
streamlit run src/app_streamlit.py
```

Streamlit will print a local URL, typically:
- `http://localhost:8501`

---

## 8) Quick Smoke Test

Once the app loads:

1. Create / enter a patient message in the triage input
2. Confirm the system returns:
   - urgency
   - red flags
   - recommended department
   - booking/routing decision (auto-book / pre-empt / human review)
3. Check that the UI updates the **queue** and **history** as expected

---

## 9) Running Test Cases (manual)

`test_cases.md` contains scenarios you can paste into the UI to validate:
- ROUTINE / SOON / URGENT / EMERGENCY
- Pre-emption behavior
- Human-in-the-loop routing
---

## 10) Troubleshooting

### A) `streamlit: command not found`
Reinstall deps inside venv:
```bash
pip install -r requirements.txt
```
Or run:
```bash
python -m streamlit run src/app_streamlit.py
```

### B) `ModuleNotFoundError: code_utils ...`
Youâ€™re probably running from the wrong working directory.
Run from the **project root**:
```bash
streamlit run src/app_streamlit.py
```

### C) Windows PowerShell blocks venv activation
Enable scripts for current user:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Then re-activate:
```powershell
.\.venv\Scripts\Activate.ps1
```

### D) OpenAI / API errors
- Verify `OPENAI_API_KEY` is set
- Confirm youâ€™re using the correct model in code
- Check rate limits / billing on your provider account

### E) DB / queue state looks â€œstuckâ€
If youâ€™re iterating quickly, reset the DB:
- delete `data/triage.db`
- restart the app

---