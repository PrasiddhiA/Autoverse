# Autoverse
# Autoverse: AI Expense Reporting and Fraud Detection

Autoverse automates corporate expense claims from receipt to manager approval. An employee photographs or uploads receipts. A multimodal LLM reads them into structured expense records, and each claim is checked by three independent layers: a **policy rules engine**, a **duplicate detector** that works across all employees, and a **machine-learning anomaly model** that compares the claim with that employee's own spending history. The result is a verdict (APPROVED, NEEDS REVIEW or REJECTED) with stated reasons, an automatic email to the employee, and a manager dashboard for review and analytics.

Built with **Streamlit**, **Google Gemini 2.5 Flash**, **scikit-learn**, **XGBoost** and **MongoDB Atlas**.

---

## The problem

Manual expense auditing is slow, and the fraud that matters (padded amounts, the same receipt claimed twice or by two colleagues, personal spending disguised as business) is easy to miss when a reviewer checks claims one by one. Real fraud labels are also rare, so a useful system can't rely on supervised learning alone. Autoverse combines transparent rules, cross-claim checks and behavioural anomaly detection, and keeps a human manager in control of every uncertain case.

---

## How it works

```mermaid
flowchart LR
    A["Employee uploads<br/>up to 3 receipts<br/>JPG / PNG / PDF"] --> B["Gemini 2.5 Flash<br/>extracts vendor, invoice no.,<br/>date, city, amount, tax,<br/>category, payment method<br/>+ price-reasonableness check"]
    B --> C["Editable review table"]
    C --> D1["Policy rules engine"]
    C --> D2["Duplicate detection<br/>batch + all employees"]
    C --> D3["Isolation Forest<br/>behavioural anomaly score"]
    D1 --> E{"Verdict"}
    D2 --> E
    D3 --> E
    E --> F1["APPROVED"]
    E --> F2["NEEDS REVIEW"]
    E --> F3["REJECTED<br/>duplicate"]
    F1 --> G["MongoDB Atlas<br/>+ email to employee"]
    F2 --> G
    F3 --> G
    G --> H["Manager dashboard<br/>filters, KPIs, charts,<br/>PDF export, approve/reject"]
```

### Employee portal

1. **Upload:** up to three receipts per batch. PDFs are converted to images with PyMuPDF.
2. **AI extraction:** Gemini returns a strict JSON record for each receipt. It also judges whether the price is reasonable for that city and gives its reasoning, which is shown to the user.
3. **Human correction:** extracted fields appear in an editable table. If the employee changes the amount the AI read, that edit is itself flagged as a **tamper alert**.
4. **Validation**, three layers per receipt:
   - **Policy rules:** AI-flagged unusual price for the location; "Other" category needs justification; exact round-number amounts; missing tax on meals or office supplies; restricted vendor keywords (for example casino, spa, pub); weekend expenses; receipts older than 30 days; invalid dates.
   - **Duplicate detection:** the same receipt twice in one batch, or a receipt already claimed by *any* employee, matched by invoice number and vendor, or by date, amount and vendor when there is no invoice number. Duplicates are auto-rejected and the original claimant is named.
   - **ML anomaly check:** Isolation Forest risk score, 0–1 (details below).
5. **Verdict and notification:** the record is saved to MongoDB and the employee gets an email with the verdict and reasons.

### Manager dashboard

- Login-protected view of all claims, filterable by **department**, **employee** and **timeframe**.
- KPIs: total claims, total spend, pending reviews, approved.
- Charts: spend by department and spending trend over time (Plotly).
- **PDF export** of the filtered report.
- **Action centre:** a manager can approve or reject any NEEDS REVIEW claim after seeing every flag behind it. The employee is emailed automatically.

---

## Machine learning

### Deployed model: behavioural anomaly detection (unsupervised)

`train_ml_model.py` builds a scikit-learn pipeline (StandardScaler + OneHotEncoder → **Isolation Forest**, 100 trees, contamination 0.15). It needs **no fraud labels**, because it learns what each employee's normal spending looks like.

| Feature | Why it matters |
|---|---|
| `total_amount` | Size of the claim |
| `is_weekend` | Weekend business expenses are a classic red flag |
| `emp_avg_amount` | This employee's historical average spend |
| `amount_deviation` | How far this claim is from their average |
| `amount_z_score` | The same deviation in units of their own standard deviation |
| `category`, `payment_method` | One-hot encoded context |

In the app, the raw anomaly score goes through a sigmoid to give a 0–1 risk score.

### Experiment: supervised fraud classifier

`XGB.ipynb` trains an **XGBoost** classifier on the labelled data to measure how much labels add. It uses frequency features (how often an employee, vendor or project appears), date parts, a log-transformed amount, text length, ordinal-encoded categoricals, and class weighting for the 9:1 imbalance. `eda.ipynb` contains the exploratory analysis.

### Results (2,000 labelled receipts, 10% fraud)

| Model | Fraud precision | Fraud recall | ROC-AUC | Notes |
|---|---|---|---|---|
| Isolation Forest (deployed, unsupervised) | 0.24 | 0.37 | 0.66 | Labels never used in training; scored against them afterwards |
| XGBoost (supervised experiment) | 0.51 | 0.38 | 0.78 | 30% stratified hold-out; PR-AUC 0.45 |

**How to read this:** the ML layer alone catches roughly a third of fraudulent claims. That's why it is one layer of three and never the only gate: duplicates and policy violations are caught deterministically by the rules. Supervision roughly doubles precision, which shows the value of collecting manager decisions as labels over time. One caveat: the XGBoost notebook uses its test split for early stopping, so its numbers are slightly optimistic. A separate validation split is the fix.

---

## Dataset

The project uses a **synthetic** dataset generated for this work, so no real employee data is involved:

| File | Contents |
|---|---|
| `expense_receipts_fraud_detection_2000.csv` | 2,000 receipts, ~200 employees, 136 vendors (Uber, Ola, Starbucks, MakeMyTrip, Taj Hotels, …), 10 Indian cities, Jan 2025 to Feb 2026, amounts in INR, 10% labelled fraud. Used for training and evaluation |
| `employee_historical_stats.csv` | Per-employee mean and standard deviation of spend, used by the live model (generated by `fix_data.py`) |
| `expenses_dataset.csv` | 500 demo records to populate the manager dashboard (`upload_to_mongo.py`) |
| `expense_reports_with_predictions.csv` | XGBoost predictions exported from the notebook |

---

## Tech stack

| Area | Technology |
|---|---|
| Interface | Streamlit (employee portal and manager dashboard), Plotly |
| Document AI | Google Gemini 2.5 Flash (`google-generativeai`): multimodal receipt extraction and price reasoning |
| Machine learning | scikit-learn (Isolation Forest pipeline), XGBoost, pandas, NumPy, joblib |
| Data and storage | MongoDB Atlas (`pymongo`) |
| Documents | PyMuPDF (PDF → image), FPDF (report export), Pillow |
| Notifications | Gmail SMTP over TLS (`smtplib`) |
| Analysis | Jupyter, Matplotlib, Seaborn |

---

## Running it locally

**Prerequisites:** Python 3.10+, a Gemini API key, a MongoDB Atlas cluster (the free tier works), and a Gmail account with an [app password](https://support.google.com/accounts/answer/185833) for notifications.

```bash
git clone https://github.com/PrasiddhiA/Autoverse.git
cd Autoverse

python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Secrets (this file is git-ignored)
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
#   fill in GEMINI_API_KEY, MONGO_URI, SENDER_EMAIL, EMAIL_PASSWORD

python upload_to_mongo.py              # optional: load demo records for the dashboard
streamlit run user_st5.py
```

The trained model (`expense_fraud_model.pkl`) is included. To retrain it, run `python fix_data.py` then `python train_ml_model.py`. The notebooks also need `pip install xgboost matplotlib seaborn jupyter`.

---

## Project structure

```
Autoverse/
├── user_st5.py                  # Main Streamlit app: batch upload, validation, manager dashboard
├── user_st4.py                  # Earlier single-receipt version (kept for comparison)
├── backend.py                   # MongoDB connection, email notifications, demo employee directory
├── train_ml_model.py            # Feature engineering + Isolation Forest training
├── fix_data.py                  # Builds per-employee spending statistics
├── upload_to_mongo.py           # Loads demo records into MongoDB
├── update_email.py              # Points demo employees at real inboxes for testing
├── clean.py                     # Wipes the expense collection (use with care)
├── XGB.ipynb                    # Supervised XGBoost experiment
├── eda.ipynb                    # Exploratory data analysis
├── expense_fraud_model.pkl      # Trained anomaly-detection pipeline
└── *.csv                        # Synthetic datasets (see Dataset)
```

---

## Limitations and next steps

- **Synthetic data:** results need to be confirmed on real (anonymised) expense data.
- **Prototype authentication:** employees identify themselves by ID, and the manager view uses a simple demo login. A real deployment would use single sign-on and role-based access.
- **Learning from managers:** every manager approve/reject is a label. Feeding those back to retrain the supervised model is the natural next step.
- **Production hardening:** strict TLS certificate validation for the database connection (relaxed during development to get past a restrictive Wi-Fi network), and secrets management beyond Streamlit secrets.

---

## Team

- **Prasiddhi Agarwal**: [GitHub](https://github.com/PrasiddhiA)
- **Aryan Satam**: [GitHub](https://github.com/AryanSatam10)
