# Meridian Card Solutions — Transaction Analysis Dashboard
### Card & Payments Domain | Excel & Power BI | 2024–2025

---

## Project Overview
A end-to-end data analytics project analyzing two years of card payment 
transaction data (2024–2025) for a UAE-based payment processing company. 
The goal was to identify business growth trends, fraud patterns, 
decline reasons, and channel performance across ATM, POS, and E-Commerce.

---

## Tools Used
- Microsoft Excel 365 — Data Cleaning, Pivot Tables, Dashboard
- Power BI Desktop — Interactive Dashboard, Drill-Through, Mobile Layout
- Power Query — Data Transformation

---

## Dataset
- ~40,000 transaction records across 2024 and 2025
- Fields include: Channel, Scheme, Card Type, Issuer, Region, 
  Country, Amount, Response Code, Settlement Status, Fraud Flag

---

## Data Cleaning Steps
- Removed fully blank rows (export artifacts)
- Standardized inconsistent channel labels (ATM/atm/ATM )
- Normalized date formats (3 mixed formats → unified DD/MM/YYYY)
- Derived Year and Month from Date_Time where null
- Replaced negative and zero amounts with null and removed rows
- Standardized Is_Fraud_Flagged values (Yes/No/0 → Yes/No)
- Tagged null categorical fields as Unknown rather than dropping

---

## Excel Dashboard Features
- 8 KPI Cards — Transaction Count, Amount, Approval Rate, 
  Fraud Rate, Fee Revenue, YoY Fee Revenue, Success, Decline
- Monthly Transaction Trend — 2024 vs 2025
- Channel Wise Performance — ATM, POS, ECOM
- Domestic vs International Distribution
- Region Wise Performance — Count and Amount
- Scheme Performance — Visa, Mastercard, UnionPay, Hayya
- Decline & Response Breakdown
- Merchant Category — Top 5
- Issuer Wise Performance
- Card Type Distribution
- Settlement Status Report
- Fraud Analysis — YoY Count and Amount
- Key Business Insights Panel

---

## Power BI Dashboard Features
- All Excel visuals rebuilt as interactive Power BI visuals
- 4 Slicers — Year, Channel, Scheme, Region
- Drill-Through Page — Region Detail (click any region 
  to see full breakdown by Channel, Scheme, Card Type, 
  Issuer, Monthly Trend, Fraud, and Decline reasons)
- Mobile Layout — Optimized vertical layout for phone viewing

---

## Key Findings
- Transaction volume grew 18% YoY from 2024 to 2025
- Fee revenue increased 22% YoY
- Approval rate of 38% is significantly below the 
  industry benchmark of 85–90% — warrants investigation
- 71% of transactions are International — key strategic insight 
  for acquiring business focus
- Fraud transactions increased 45% YoY (136 → 197 cases)
- Insufficient Funds and Do Not Honor are the top decline reasons
- Abu Dhabi and Dubai are the highest volume regions
- All four card schemes (Visa, Mastercard, UnionPay, Hayya) 
  show near-equal distribution at ~22% each

---

## Domain Knowledge Applied
- ISO 8583 response code interpretation
- ATM / POS / ECOM channel classification
- Card scheme understanding (Visa, Mastercard, UnionPay, Hayya)
- Issuer vs Acquirer vs Processor distinction
- Settlement lifecycle — Settled, Pending, Failed, N/A
- PCI-DSS data handling awareness

---

## Author
**Ritik**
Manual Tester & Payments Domain Specialist
Abu Dhabi, UAE