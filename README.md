# Part 2 — RFM Segmentation & Retention Strategy

## Project Objective

The objective of this project is to segment D2C customers using RFM (Recency, Frequency, Monetary) analysis and recommend targeted retention strategies without relying on machine-learning models.

The project combines transactional behavior with additional customer signals such as support activity, return behavior, and web engagement.

---

## Files Included

* `rfm_segmentation.ipynb` → Main notebook for segmentation analysis
* `segments.csv` → Final customer segmentation output
* `retention_strategy.md` → Recommended retention strategy for each segment
* `manual_review_cases.md` → Manual CRM review recommendations
* `requirements.txt` → Required Python libraries

---

## Methodology

### Step 1: Data Loading

Loaded:

* customers
* orders
* support tickets
* web activity
* intervention history

### Step 2: Leakage Prevention

Only orders on or before **2025-09-30** were used for feature generation.

### Step 3: RFM Feature Engineering

Created:

* **Recency** → Days since last purchase
* **Frequency** → Total purchase count
* **Monetary** → Total spending

### Step 4: Additional Behavioral Signals

Included:

* Return rate
* Support-ticket count
* Website engagement
* Campaign activity

### Step 5: Customer Segmentation

Customer segments created:

* Champions
* Loyal Customers
* Potential Loyalists
* At Risk
* Discount Sensitive

### Step 6: Retention Strategy

Recommended targeted actions for each customer segment based on customer value and churn risk.

---

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

Open:

```bash
rfm_segmentation.ipynb
```
