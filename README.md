# EMI-calculator-page
Build a simple EMI calculator page (amount, rate, tenure → monthly EMI). 

# EMI Calculator

A simple page that turns loan amount, annual interest rate and tenure into a monthly EMI, with total interest, total payment and a yearly repayment schedule.

## Formula
EMI = P × r × (1+r)^n / ((1+r)^n − 1)
P = principal, r = annual rate ÷ 12 ÷ 100, n = tenure in months.
At 0% interest, EMI = P / n.

## Run
Open index.html in a browser. No build step.

## Notes
- Validates inputs and shows a message instead of a wrong result.
- Works in light and dark mode and on mobile.
