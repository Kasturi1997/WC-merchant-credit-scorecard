# 💳 Working-Capital Credit Scorecard for Merchants

A fully interactive fintech dashboard that simulates how lenders assess working-capital eligibility for SMBs using synthetic cashflow and payments data.

## 🔗 Live Demo
[View Dashboard](https://yourusername.github.io/merchant-credit-scorecard/)

## 📊 Features
- **500 Synthetic Merchants** across Retail, F&B, E-commerce, Services, Manufacturing, and Healthcare
- **Risk Grading Engine** (A–E) based on weighted scoring of:
  - Payment volume & transaction history
  - Refund & chargeback ratios
  - Bank statement health (inflows, balances, NSF events)
  - Repayment capacity (DSCR, existing debt)
  - Business stability & seasonality
- **Credit Limit Calculator** with grade-based multipliers and penalty adjustments
- **Approval Logic** incorporating DSCR thresholds, chargeback limits, and NSF history
- **Interactive Dashboard** with real-time filtering, sorting, pagination, and CSV export
- **Merchant Detail View** with 12-month volume trends, component score breakdowns, and risk flags

## 🧠 Scorecard Methodology

| Component | Weight | Key Inputs |
|-----------|--------|------------|
| Payment Volume | 25% | Monthly GMV, transaction count, growth trajectory |
| Refund & Chargeback | 20% | Refund ratio, chargeback ratio, dispute patterns |
| Bank Statement Health | 25% | Inflow consistency, avg balance, NSF events, seasonality |
| Repayment Capacity | 30% | Existing debt, DSCR, cashflow coverage |

**Credit Limit Formula:**
```
Base Limit = (Monthly Volume × 0.3) + (Bank Inflow × 0.2)
             − (Chargeback Penalty) − (Refund Penalty)

Final Limit = Base Limit × Grade Multiplier

Grade Multipliers: A = 1.5× | B = 1.2× | C = 1.0× | D = 0.5× | E = 0×
```

**Approval Criteria:**
- Grade A/B: DSCR ≥ 1.2x, Chargeback < 1.5%, NSF ≤ 2
- Grade C: DSCR ≥ 1.5x, Chargeback < 1.0%, NSF = 0
- Grade D/E: Rejected

## 🛠 Tech Stack
- HTML5, Tailwind CSS, Chart.js, Font Awesome
- Zero dependencies, zero build step — runs entirely client-side

## 🚀 Run Locally
Simply open `index.html` in any modern browser.

## 📁 Project Structure
```
merchant-credit-scorecard/
├── index.html          # Complete single-file application
└── README.md           # Project documentation
```

## 🎯 Use Cases
- Fintech lending portfolio monitoring
- SMB credit risk assessment simulation
- Cashflow-based underwriting model demonstration
- Interview/portfolio project for credit risk & data science roles

---
*Built with synthetic data for demonstration purposes.*
