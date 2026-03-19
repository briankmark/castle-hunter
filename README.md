# VC Job Scanner — Setup Guide (Mac + Google Sheets)

Follow these steps in order. Should take about 20 minutes total.

---

## STEP 1 — Install Python

Open Terminal (Cmd+Space → type "Terminal") and run these one at a time:

```bash
# Install Homebrew (Mac's package manager)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python

# Verify
python3 --version
# Should show: Python 3.13.x or similar
```

---

## STEP 2 — Install Python dependencies

```bash
pip3 install requests google-auth google-api-python-client
```

---

## STEP 3 — Set up Google Sheets

### 3a. Create your tracking spreadsheet
1. Go to sheets.google.com → create a new blank spreadsheet
2. Rename it "Job Search Tracker"
3. Rename the first tab to **Roles** (important — the script writes here)
4. Add these headers in row 1:
   `Date Found | Role Title | Company | Source | URL | Location | Fit Score | Status | Notes`
5. Copy the Sheet ID from the URL:
   docs.google.com/spreadsheets/d/**THIS_IS_YOUR_SHEET_ID**/edit

### 3b. Create a Google Service Account
1. Go to: console.cloud.google.com
2. Create a new project — name it "Job Scanner"
3. Search for **Google Sheets API** → Enable it
4. Left sidebar: **APIs & Services → Credentials**
5. **+ Create Credentials → Service Account** → name it "job-scanner" → Done
6. Click the service account → **Keys tab → Add Key → Create new key → JSON**
7. Rename the downloaded file to `credentials.json` → move it into your job_scanner folder

### 3c. Share your sheet with the service account
1. Open `credentials.json` in TextEdit
2. Copy the `client_email` value (e.g. job-scanner@your-project.iam.gserviceaccount.com)
3. Open your Google Sheet → Share → paste that email → Editor → Send

---

## STEP 4 — Configure the script

Open `job_scanner.py` in TextEdit and set:
```python
GOOGLE_SHEET_ID = "paste-your-sheet-id-here"
```

---

## STEP 5 — Test it

```bash
cd ~/Documents/job_scanner
python3 job_scanner.py
```

Check your Google Sheet — matching roles should appear as new rows.

---

## STEP 6 — Schedule for Monday 8am

```bash
crontab -e
```
Press `i`, paste this line, then press Escape → type `:wq` → Enter:
```
0 8 * * 1 cd ~/Documents/job_scanner && python3 job_scanner.py >> scan_log.txt 2>&1
```

Verify with `crontab -l`. Mac must be awake at 8am Monday for this to fire.

---

## STEP 7 — Monday workflow

1. 8am auto-run → new roles in Google Sheet
2. Review, score, update Status
3. Paste `cowork_prompt.md` into Cowork → I scan 6 manual boards
4. Apply to 4-5 roles within 72 hours

---

## Files

| File | Purpose |
|---|---|
| `job_scanner.py` | Main script |
| `credentials.json` | Google service account key (you create this) |
| `seen_ids.json` | Auto-created — deduplication log |
| `scan_log.txt` | Auto-created — run history |
| `cowork_prompt.md` | Monday Cowork prompt |
# castle-hunter
