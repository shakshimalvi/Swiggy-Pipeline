# 🍔 Swiggy Customer Churn Pipeline

An end-to-end data pipeline for Swiggy customer churn analysis using **YData Profiling**, **Great Expectations**, **Flask**, and **n8n**.

---

## 📁 Repo Structure

```
swiggy-pipeline/
│
├── 01_profiling.py          # YData Profiling — auto data quality report
├── 02_validation.py         # Great Expectations — rule-based validation
├── server.py                # Flask server — n8n calls /run-pipeline
├── swiggy_customer_data.csv # Dataset (500 customers, 9 features)
├── validation_result.json   # GX validation output (auto-generated)
├── gx/                      # Great Expectations config folder
└── .gitignore
```

---

## 🔄 Pipeline Flow

```
n8n Trigger
    ↓
GET /run-pipeline  (Flask server.py)
    ↓
01_profiling.py   → swiggy_profile_report.html  (YData Profiling)
    ↓
02_validation.py  → validation_result.json       (Great Expectations)
    ↓
IF status == PASSED → proceed to segmentation & ML
IF status == FAILED → n8n sends Slack/email alert to team
```

---

## ⚙️ How to Run Locally

### 1. Install dependencies
```bash
pip install pandas ydata-profiling great-expectations flask
```

### 2. Run profiling
```bash
python 01_profiling.py
```

### 3. Run GX validation
```bash
python 02_validation.py
```

### 4. Start Flask server (for n8n integration)
```bash
python server.py
```
Server runs at: `http://localhost:5050`

### 5. Trigger pipeline via n8n
Point your n8n HTTP Request node to:
```
GET http://localhost:5050/run-pipeline
```

---

## ✅ Great Expectations — Data Rules

| Column | Rule |
|---|---|
| customer_id | Unique + Not Null |
| age | Between 18 – 60 |
| avg_order_value | Between 100 – 1500 |
| orders_last_30_days | Between 0 – 20 |
| days_since_last_order | Between 0 – 90 |
| churn | Only 0 or 1 |
| coupon_used_last_month | Only 0 or 1 |
| city | Bangalore / Hyderabad / Chennai / Mumbai |

---

## 🛠️ Tech Stack

`Python` · `Pandas` · `YData Profiling` · `Great Expectations` · `Flask` · `n8n`

---

## 👩‍💻 Author
**Shakshi Malvi** — Data Science Intern
