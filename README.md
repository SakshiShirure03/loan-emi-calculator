# Loan EMI Calculator

A small responsive React app that estimates a borrower's monthly loan EMI, total interest, and total repayment.

## Features
- Inputs for loan amount, annual interest rate, and tenure in years
- Input validation with inline error messages
- EMI calculation using the standard reducing-balance formula
- Handles a 0% interest rate
- Responsive layout and principal/interest visual breakdown
- Indian Rupee formatting

## Run locally
1. Install [Node.js](https://nodejs.org/) (18 or newer).
2. Download or clone this repository.
3. In the project folder, run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local URL printed by Vite (usually `http://localhost:5173`).

To create a production build:

```bash
npm run build
```

## Calculation
For principal `P`, monthly interest rate `r` (annual rate divided by 12 and 100), and number of monthly payments `n`:

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

When the interest rate is zero, EMI is `P / n`.

## Validation rules
- Loan amount: greater than ₹0 and at most ₹10 crore
- Annual interest rate: 0%–50%
- Tenure: greater than 0 and at most 30 years

## Tech stack
React, Vite, JavaScript, CSS.

## Notes
This calculator provides an estimate for demonstration purposes only. It is not a loan offer or financial advice; actual repayment schedules may differ by lender, fees, rounding, and disbursement terms.
