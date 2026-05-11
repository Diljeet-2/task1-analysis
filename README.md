# SaaS Funnel & Churn Analysis — Task DA-1

## Project Structure

```
Task 1/
├── data_generator.py             # Step 1 – Generate synthetic SaaS dataset
├── data_cleaning.py              # Step 2 – Clean raw event data
├── funnel_analysis.py            # Step 3 – Funnel analysis + static charts
├── churn_model.py                # Step 4 – Predictive churn model (ML)
├── dashboard.py                  # Step 5 – Interactive Streamlit dashboard
├── requirements.txt              # Python dependencies
├── insights_report.md            # 2-page insight report
├── README.md                     # This file
│
├── raw_events.csv                # Generated: event-level data (20 cols)
├── users.csv                     # Generated: user-level data (30 cols)
├── cleaned_events.csv            # Generated: cleaned events (21 cols)
├── cleaning_report.txt           # Generated: data cleaning stats
├── users_with_churn_score.csv    # Generated: users + ML churn scores
│
└── outputs/                      # Generated charts and reports
    ├── funnel_chart.png
    ├── dropoff_chart.png
    ├── channel_funnel.png
    ├── cohort_heatmap.png
    ├── device_funnel.png
    ├── churn_feature_importance.png
    ├── churn_roc_curve.png
    ├── churn_confusion_matrix.png
    ├── churn_by_segment.png
    ├── funnel_summary.csv
    └── churn_model_report.txt
```

---

## How to Run (Step by Step)

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Generate the Dataset

```bash
python data_generator.py
```

Produces:
- `raw_events.csv` — 6,700+ event-level rows with 20 columns
- `users.csv` — 2,500 user rows with 30+ SaaS churn features

### 3. Clean the Data

```bash
python data_cleaning.py
```

Produces:
- `cleaned_events.csv` — after removing missing/duplicate records
- `cleaning_report.txt` — summary of cleaning steps

### 4. Run Funnel Analysis (static charts)

```bash
python funnel_analysis.py
```

Produces: PNG charts in `outputs/` folder + `funnel_summary.csv`

### 5. Train Churn Prediction Model

```bash
python churn_model.py
```

Produces:
- Churn model charts in `outputs/`
- `users_with_churn_score.csv` — each user scored with churn probability
- `outputs/churn_model_report.txt` — full model performance report

### 6. Launch the Interactive Dashboard

```bash
streamlit run dashboard.py
```

Opens in browser at **http://localhost:8501**

---

## Dataset — Key Features

### Event-Level (raw_events.csv / cleaned_events.csv)
| Column | Description |
|--------|-------------|
| `event_type` | landing / signup / onboarding / first_feature_use / upgrade |
| `acquisition_channel` | Organic / Paid / Referral |
| `session_duration_sec` | Length of user session |
| `pages_viewed` | Pages visited in session |
| `feature_clicked` | Which feature was used |
| `device_type` | Desktop / Mobile / Tablet |

### User-Level / Churn Features (users.csv)
| Column | Description |
|--------|-------------|
| `login_frequency_per_week` | Average weekly logins |
| `feature_usage_score` | 0–100 composite engagement score |
| `support_tickets_last_30d` | Support interactions (churn signal) |
| `payment_failures` | Failed payment count (churn signal) |
| `days_since_last_login` | Recency of engagement |
| `subscription_months` | Customer tenure |
| `num_integrations` | Product depth / stickiness |
| `api_calls_last_month` | Developer/power user signal |
| `nps_score` | Net Promoter Score (0–10) |
| `onboarding_completed` | Whether onboarding was finished |
| `monthly_spend_usd` | Revenue per user |
| `churned` | Target variable (True/False) |
| `churn_reason` | Why user churned |

---

## Dashboard Tabs

| Tab | Contents |
|-----|----------|
| Funnel View | Funnel chart, drop-off rates, metrics table |
| Channel Analysis | Conversion + churn by Organic/Paid/Referral |
| Cohort Analysis | Monthly heatmap, upgrade rate trend |
| Churn Analysis | Churn by segment, reasons pie chart, risk tiers, critical users |
| Data Table | Filtered event data with CSV download |

### Sidebar Filters
- Acquisition Channel
- Acquisition Cohort (month)
- Churn Risk Tier (Low / Medium / High / Critical)

---

## ML Churn Model Summary

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | 75.7% | 0.687 |
| **Random Forest** ← Best | **75.7%** | **0.722** |
| Gradient Boosting | 75.8% | 0.690 |

**Top 3 churn predictors:**
1. `login_frequency_per_week` (0.106)
2. `days_since_last_login` (0.100)
3. `feature_usage_score` (0.093)

---

## Deliverables Checklist

- [x] Cleaned dataset (`cleaned_events.csv`, `users_with_churn_score.csv`)
- [x] Python analysis scripts (4 scripts)
- [x] Interactive Streamlit dashboard (5 tabs)
- [x] 2-page insight report (`insights_report.md`)
- [x] Static chart exports (9 PNG files in `outputs/`)
- [x] Predictive churn model with risk scoring
- [x] Cleaning report (`cleaning_report.txt`)
- [x] Model performance report (`outputs/churn_model_report.txt`)
