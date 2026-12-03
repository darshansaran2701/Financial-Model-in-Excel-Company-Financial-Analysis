# 📊 Business Financial Model (Excel)

A formula-driven Excel financial model for a real local business, built as part of the **DSA Assignment**. It covers a monthly income statement, a 12-month growth forecast under three scenarios, a Goal Seek analysis for a target profit, and profitability recommendations.

## 📁 Repository Structure
.
├── DSA_Financial_Model.xlsx     # Main workbook (all formulas live)
├── README.md                    # You are here
├── media/
│   ├── selfie_1.jpg             # Selfie in front of the business
│   ├── selfie_2.jpg             # Selfie in front of the business
│   └── owner_interview.mp4      # Interview video with the owner
└── docs/
    └── business_summary.pdf     # One-page business summary


## 🎯 Objective

Build a financial model for a real business near the university using actual (or approximate) figures collected from the owner, then use Excel to:

1. Build a monthly Income Statement
2. Forecast the next 12 months at 5%, 10% and 15% sales growth
3. Use Goal Seek to find the minimum monthly sales needed for a ₹50,000 profit
4. Recommend two strategies to improve profitability

## 🧾 Input Data (from the owner)

| Item | Value |
|---|---|
| Daily customers | 50 |
| Average bill value | ₹10,00,000 |
| Monthly rent | ₹40,000 |
| Number of employees | 10 |
| Salary per employee | ₹20,000 / month |
| Monthly electricity expense | ₹40,000 |
| Other operating expenses | ₹1,50,000 / month |

## 📑 Workbook Sheets

| Sheet | What it does |
|---|---|
| **Assumptions** | All inputs in one place (blue cells). Change a value here and the whole model updates. |
| **Income Statement** | Monthly revenue, operating expenses, net profit and net profit margin. |
| **12-Month Forecast** | Revenue and profit for months 1–12 under 5%, 10% and 15% growth scenarios. |
| **Goal Seek Analysis** | Required monthly revenue (and equivalent daily customers / bill value) to earn ₹50,000 profit. |
| **Summary & Recommendations** | One-page business summary and two profitability strategies. |

### Colour code

- 🔵 **Blue text**: hardcoded inputs
- ⚫ **Black text**: calculations
- 🟢 **Green text**: links pulled from another sheet

## 🧮 Key Formulas

Monthly Revenue        = Daily customers × Average bill value × Days in month
Salaries               = Number of employees × Salary per employee
Total Operating Exp.   = Rent + Salaries + Electricity + Other operating expenses
Net Profit             = Monthly Revenue − Total Operating Expenses
Net Profit Margin      = Net Profit ÷ Monthly Revenue
Forecast Revenue (n)   = Base Revenue × (1 + growth rate) ^ n
Required Revenue       = Total Operating Expenses + Target Profit

## 📈 Results at a Glance

| Metric | Value |
|---|---|
| Monthly revenue | ₹1,50,00,00,000 |
| Total operating expenses | ₹4,30,000 |
| Net profit | ₹1,49,95,70,000 |
| Revenue required for ₹50,000 profit | ₹4,80,000 |

> ⚠️ With a ₹10,00,000 average bill value, the business is already far above the ₹50,000 profit target, so the Goal Seek result is *below* current sales. If your bill value changes, edit it in the **Assumptions** sheet and everything recalculates.

## 🚀 How to Use

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Open `DSA_Financial_Model.xlsx` in Microsoft Excel (or LibreOffice Calc).
3. Edit the blue cells in the **Assumptions** sheet to test different scenarios.
4. To reproduce Goal Seek manually in Excel:
   `Data → What-If Analysis → Goal Seek`
   - **Set cell:** `Income Statement!B23` (Net Profit)
   - **To value:** `50000`
   - **By changing cell:** `Assumptions!B7` (Daily customers)

## 📌 Assumptions & Limitations

- A 30-day month is used to convert daily figures into monthly figures.
- No cost-of-goods-sold figure was collected, so Net Profit = Revenue − operating expenses only.
- The forecast applies growth as compounding month-over-month revenue growth; operating expenses are held constant.
- Figures are approximate values provided by the business owner.

## 💡 Recommended Strategies

1. **Grow average bill value**: upsell, bundle and shift customers toward higher-value purchases.
2. **Control fixed costs**: audit electricity usage and itemise the "other operating expenses" bucket to lower the breakeven point.

## 🛠️ Built With

- Microsoft Excel (formulas, What-If Analysis / Goal Seek)

## 👤 Author

**Darshan**
Finance student

## 📄 License

This project was created for academic purposes. 
