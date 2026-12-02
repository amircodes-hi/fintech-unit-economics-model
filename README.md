# 📊 SaaS & Fintech Unit-Economics & Pricing Sensitivity Model

**A formula-driven Excel financial model quantifying payment-rail margin protection (Stripe EEA vs. Stripe Global vs. 26%–30% App Store IAP), minimum price-floor solvency, and 36-month contribution break-even sensitivity.**

📥 **Download Full Workbook:** [`Fintech_Unit_Economics_Pricing_Sensitivity_Model.xlsx`](./Fintech_Unit_Economics_Pricing_Sensitivity_Model.xlsx)

---

## 1. Business Objective
Subscription marketplaces and consumer Fintech platforms frequently misprice tiers or lose unit profitability to payment clearing fees and mobile app-store commissions. This 4-tab Excel model provides an auditable financial framework to test:
1. **Payment-Rail Margin Protection:** Direct Web PWA (Stripe EEA `1.5% + €0.25` and Stripe Global `2.9% + €0.30`) vs. EU DMA (`26%`) and Standard (`30%`) mobile app-store commissions.
2. **Minimum Price-Floor Solvency:** Stress-testing subscription tiers from `€2.00` to `€95.00/mo` to prove mathematically why `€5.00/mo` is the minimum viable price floor after card clearing and cloud/AI costs.
3. **2D Scenario Sensitivity:** Dynamic Excel matrices measuring **Unit Gross Margin (%)** (Take-Rate × Blended ARPU) and **True Contribution Break-Even Accounts** (Take-Rate × Monthly Fixed OpEx).
4. **36-Month Bottom-Up Forecast:** Scaling trajectory from pilot launch (5 accounts) to global scale (199 accounts / `~€1.79M` ARR run-rate).

---

## 2. Key Model Highlights (Base Case: €25.00 Blended ARPU · 20% Take-Rate)

| Channel / Payment Rail | Platform Gross Rev | Direct Variable Cost | Unit Gross Profit | Unit Gross Margin | LTV:CAC (Organic) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Direct PWA (Stripe EEA)** | €5.00 | €1.00 | **€4.00** | **80.0%** | **14.8x** |
| **Direct PWA (Stripe Global)** | €5.00 | €1.40 | **€3.60** | **72.0%** | **13.3x** |
| **Native App (EU DMA 26%)** | €5.00 | €6.88 | -€1.88 | -37.5% | Unprofitable |
| **Native App (Standard 30%)** | €5.00 | €7.88 | -€2.88 | -57.5% | Unprofitable |

*(Model uses editable blue-font input cells in Tab 1 so every assumption recalculates dynamically across all sheets.)*

---

## 3. Model Previews

### Channel Unit Economics & €5.00 Price-Floor Proof
![Channel Unit Economics](./screenshots/channel-economics.png)

### 2D Pricing & Break-Even Sensitivity Matrices
![Sensitivity Matrices](./screenshots/sensitivity-matrices.png)

---

## 4. Workbook Architecture
- **`1_Assumptions_&_Rails`** — Centralized editable inputs (ARPU, take-rates, card fees, AWS/Connect variable costs, churn, CAC, fixed OpEx)
- **`2_Channel_Unit_Economics`** — 4-rail profitability comparison + €2–€95 price-floor stress test
- **`3_Sensitivity_Matrices`** — Dynamic 2D Excel sensitivity tables for gross margin and break-even accounts
- **`4_36M_Forecast_Model`** — Bottom-up GTV, net revenue, gross profit, and EBITDA trajectory

---

## 5. Author
**Amir Hesam Inanloo** — B.Sc. Business Administration (University of Naples Parthenope) · Co-Founder & CEO @ Refluenz  
🔗 [LinkedIn](https://www.linkedin.com/in/amirhesaminanloo/) | 🛡️ [FinGuard AI Live Demo](https://finguard-ai-openbanking.vercel.app)
