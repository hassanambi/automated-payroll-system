# 🧾 Automated Payroll & Attendance Management System

> Built by **Hassan Ambi Isaac** — Data Analyst  
> 📧 hassanambi29@gmail.com | 📞 08146149884 | 🔗 [linkedin.com/in/hassanambi](https://www.linkedin.com/in/hassanambi)

---

## 📌 Project Overview

> ⚠️ **This is a spreadsheet-based project** — built entirely in **Microsoft Excel and Google Sheets**. No programming language or code is required to run it. All logic is implemented using spreadsheet formulas, IMPORTRANGE live data connections, and multi-sheet architecture.

A fully automated, end-to-end payroll management system built in **Microsoft Excel + Google Sheets** for Yodelt Limited, an Abuja-based technology company.

The system eliminates manual monthly payroll calculations by pulling live attendance data, applying Nigerian labour and tax rules, tracking vacation entitlement, and generating professional payslips — all from a single employee name and pay month input.

---

## ✨ Features

### 💰 Net Pay Calculator
- Prorates base salary, lunch allowance, transport, vacation accrual and pension based on actual days worked
- Distinguishes between **Unpaid (U)**, **Paid (P)**, **Sick (S)** and **Public Holiday (H)** absences
- P-days and H-days do **not** reduce pay — only U and excess S days deduct salary
- Calculates **Nigerian PAYE progressive income tax** (7% to 24% brackets)
- Employer pension (8%) and Employee pension (10%) auto-calculated from base salary

### 📅 Live Attendance Integration
- Pulls attendance data live from a **Google Sheets** source via `IMPORTRANGE`
- 12 hidden monthly sheets (`Att_Jan` → `Att_Dec`) each permanently import their fixed month
- Each sheet calculates **U count**, **S count**, **P count** and **Payable Absences** per employee
- Hiding sheets does not affect calculations — everything runs in the background

### 🏖️ Vacation Accrual Tracker
- Tracks **Paid Leave (P) days** across all 12 months per employee
- 22 P-days = full vacation entitlement earned
- Running accrual balance = Monthly Rate × Months Worked, **capped at ₦95,000**
- Excess above the cap shown separately as **Excess Payout Due**
- Balance **automatically resets** to zero once 22 P-days are recorded

### 🧾 Automated Payslip
- **Simple Payslip** — clean earnings, deductions and net take-home pay
- **Full Breakdown** — every package component and deduction with notes
- **Vacation Status Summary** — P-days used, days remaining, accrual balance, payout status
- Entire payslip auto-populates when employee name and pay month are changed

---

## 🗂️ File Structure

```
Yodelt_Final_Fixed.xlsx
│
├── Net Pay Calculator       ← Main calculator (change B5 + B7 here)
├── Pay Slip                 ← Auto-generated payslip
├── Salary Package           ← Employee base salaries and job titles
├── Attendance               ← Dynamic sheet (current pay month)
│
├── Att_Jan  (hidden)        ┐
├── Att_Feb  (hidden)        │
├── Att_Mar  (hidden)        │
├── Att_Apr  (hidden)        │  12 fixed monthly attendance sheets
├── Att_May  (hidden)        │  Each imports its month from Google Sheets
├── Att_Jun  (hidden)        │  Each has U, S, P count + Payable Absences
├── Att_Jul  (hidden)        │
├── Att_Aug  (hidden)        │
├── Att_Sep  (hidden)        │
├── Att_Oct  (hidden)        │
├── Att_Nov  (hidden)        │
└── Att_Dec  (hidden)        ┘
```

---

## 🚀 How To Use

### Step 1 — Set Up Google Sheets Connection
1. Open `Yodelt_Final_Fixed.xlsx` in **Google Sheets** (upload via Google Drive)
2. Open each hidden `Att_` sheet and allow the `IMPORTRANGE` connection when prompted
3. This only needs to be done once

### Step 2 — Run Payroll Each Month
| Cell | What to do |
|------|------------|
| **B5** | Type the employee name (must match attendance sheet exactly) |
| **B7** | Select the pay month from the dropdown (jan, feb, mar... dec) |

That's it — everything else updates automatically:
- ✅ Base salary prorated by actual days worked
- ✅ Lunch and transport calculated by office days
- ✅ Pension and PAYE tax recalculated
- ✅ Vacation P-days counted across all 12 months
- ✅ Accrual balance updated
- ✅ Payslip fully populated

### Step 3 — Print / Share Payslip
- Go to the **Pay Slip** sheet
- Print or export as PDF for the employee

---

## 📐 Absence Rules Applied

| Type | Description | Affects Pay? |
|------|-------------|-------------|
| **U** — Unpaid Leave | Employee absent without pay | ✅ Yes — full deduction |
| **P** — Paid Leave | Authorised paid leave | ❌ No — treated as present |
| **S** — Sick Leave | First day free, extra days deducted | ✅ Only days beyond the first |
| **H** — Public Holiday | National holiday | ❌ No — treated as present |

---

## 🧮 Salary Package Logic

All components are part of the **Total Package** (max ₦219,439/month at full attendance):

| Component | Amount | Prorated? |
|-----------|--------|-----------|
| Base Salary | ₦80,000 | ✅ Yes |
| Lunch Allowance | ₦2,000/day | ✅ Yes (office days only) |
| Transport Allowance | ₦2,000/day | ✅ Yes (office days only) |
| Vacation Accrual | Base ÷ 11 | ✅ Yes |
| Revenue Bonus | ₦20,000 | ❌ No (tied to revenue) |
| Health Insurance | ₦6,166 | ❌ No (fixed premium) |
| Employer Pension (8%) | 8% of base | ✅ Auto (via base) |
| Employee Pension (10%) | 10% of base | ✅ Auto (via base) |

---

## 🏖️ Vacation Entitlement Logic

```
Monthly Accrual = Base Salary ÷ 11
Accrual Balance = Monthly Accrual × Months Worked  (capped at ₦95,000)
Vacation Earned = When employee accumulates 22 P-days across the year
Excess Payout   = Any accrual above ₦95,000 is paid out separately
Reset           = Automatic once 22 P-days are recorded
```

---

## 🇳🇬 Nigerian Tax Brackets Applied (PAYE)

| Annual Income | Tax Rate |
|--------------|----------|
| First ₦300,000 | 7% |
| Next ₦300,000 | 11% |
| Next ₦500,000 | 15% |
| Next ₦500,000 | 19% |
| Next ₦1,600,000 | 21% |
| Above ₦3,200,000 | 24% |

---

## 🛠️ Technologies Used

- **Microsoft Excel** — workbook design, formulas, formatting
- **Google Sheets** — live attendance data source
- `IMPORTRANGE` — cross-file live data connection
- `VLOOKUP` — employee lookup across sheets
- `COUNTIF` — absence type counting (U, S, P, H)
- `IFERROR`, `MAX`, `MIN`, `MATCH`, `IF`, `SUM` — business logic formulas

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Yodelt_Final_Fixed.xlsx` | The complete working payroll system |
| `Hassan_Ambi_Isaac_Portfolio_Payroll_Project.docx` | Full project portfolio write-up |
| `README.md` | This file |

---

## 👤 Author

**Hassan Ambi Isaac**  
Data Analyst — Spreadsheet & Data Systems  
📧 hassanambi29@gmail.com  
📞 08146149884  
🔗 [linkedin.com/in/hassanambi](https://www.linkedin.com/in/hassanambi)

---

*This project was built as a real-world HR automation tool for Yodelt Limited, Abuja.*
