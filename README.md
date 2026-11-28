# COLM LBO Model (educational)

Leveraged buyout model of Columbia Sportswear (NASDAQ: COLM), built in Excel.

## Structure
Income statement, cash flow, balance sheet, working capital, debt schedule (cash sweep), D&A, sources & uses, purchase price allocation, covenant ratios, returns, sensitivity tables. See the "Notes" sheet for all assumptions.

## Base case
- Close: 31-Dec-2026 (30-Sep-2026 balance sheet rolled forward through a Q4 stub)
- Entry: $100.94/share (25% premium), EV 4,423 (14.1x FY2026E EBITDA)
- Financing: 5.0x EBITDA debt, ~66% sponsor equity
- Exit: end of 2031 at the entry multiple (14.1x)
- Result: IRR 6.5%, MOIC 1.4x

## Findings
1. At a 25% premium, a 20% IRR would require an exit multiple of ~23.8x.
2. At a 14.1x exit, a 20% IRR would require an entry price of ~$74.77/share (~7% below the unaffected price, 9.9x EBITDA), which is not realistic for a take-private.
3. Conclusion: at a normal take-private premium this deal does not meet typical sponsor return targets.

## Limitations
No deferred tax liability on the intangible step-up, exit multiple is hard-coded.
