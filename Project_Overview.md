# Project Overview — ER Command Centre (AI Edition)

## 1. Project Aim
The project is a web-based Emergency Room (ER) dashboard prototype designed to help organize patient records, triage categories, risk indicators, and operational analytics in one interface.

## 2. Main Modules
- **Patient Management:** register, view, edit, update status, and delete patient records.
- **Triage:** classify patients into five priority levels (T1–T5).
- **Risk Scoring:** calculate a risk score using programmed rules and patient vitals/attributes.
- **Analytics Dashboard:** visualize arrivals, waiting time, demographics, triage distribution, complaints/diagnoses, and risk categories.
- **Forecasting/Indicators:** show wait-time projections and flag abnormal vital signs using the logic implemented in the prototype.
- **Export:** export records/reports to Excel or CSV.

## 3. Technology
| Technology | Purpose |
|---|---|
| HTML | Structure of the web page |
| CSS | Styling and responsive interface |
| JavaScript | Application logic, events, data processing |
| Chart.js | Charts and visual analytics |
| SheetJS / XLSX | Spreadsheet support |
| localStorage | Browser-local persistence for the prototype |

## 4. Risk Score Logic (Rule-Based)
The prototype adds points for selected conditions:
- Triage T1/T2: +40; T3: +20
- Age above 70: +20; age below 5: +15
- SpO₂ below 94: +25
- Heart rate above 120 or below 50: +15
- Systolic blood pressure above 180 or below 80: +20
- GCS below 13: +30
- Temperature above 39°C or below 35°C: +10

The score is capped at 100. Categories: High (60+), Medium (30–59), Low (below 30).

**This is a programmed rule-based indicator, not a trained ML model and not clinically validated.**

## 5. Data & Persistence
Patient records are stored in the browser using `localStorage` in this prototype. This is convenient for a demo but is not a secure central database and does not provide multi-user synchronization.

## 6. Limitations
- Front-end-only prototype; no production backend/database.
- Browser-local data can be lost or accessed by someone using the same browser profile.
- Demo access control is not suitable for real security.
- Rule-based risk indicators and forecasts require validation before any real-world use.
- No real hospital integration is included.

## 7. Future Scope
- Backend API (e.g., Flask, FastAPI, or Node.js)
- Secure database (PostgreSQL/MySQL)
- Authentication, roles, and permissions
- Encryption, audit trails, backups, and privacy safeguards
- Validated clinical decision-support rules
- Integration with hospital systems
- Model training and evaluation on approved, de-identified historical data (if an ML feature is pursued)
