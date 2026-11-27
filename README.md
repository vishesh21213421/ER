# ER Command Centre — AI Edition

A front-end prototype for emergency-room patient management and clinical intelligence. It provides patient registration and management, triage classification, a rule-based risk score, analytics dashboards, and data export.

## Features
- Patient registration, viewing, editing, status updates, and deletion (CRUD)
- Five-level triage classification (T1–T5)
- Rule-based patient risk scoring
- Dashboard analytics and charts
- Wait-time trend/forecast visualization
- Vitals anomaly indicators
- Excel and CSV export
- Demo data for trying the dashboard

## Tech Stack
- HTML5
- CSS3
- JavaScript
- Chart.js (charts)
- SheetJS / XLSX (Excel export/import functionality)
- Browser `localStorage` (prototype persistence)

## Run Locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. For a local server, use VS Code Live Server or run:
   ```bash
   python -m http.server 8000
   ```
4. Open `http://localhost:8000`.

## Important Disclaimer
This is an academic/demo prototype, **not a production medical system**. The risk score is rule-based and is not a clinically validated diagnosis or a trained machine-learning model. Do not use it to make real patient-care decisions. Production deployment would require a secure backend, database, authentication/authorization, privacy protections, clinical validation, audit logs, and appropriate regulatory review.

## Repository Structure
```text
ER_Command_Centre_GitHub/
├── index.html
├── README.md
└── docs/
    ├── Project_Overview.md
    └── Viva_Questions.md
```

## Author
Add your name, college, course, and project-team details here before publishing.
