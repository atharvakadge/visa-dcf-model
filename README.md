
# Visa Inc. — DCF Valuation Model

## Overview
A bottom-up Discounted Cash Flow (DCF) model built from scratch to estimate 
the intrinsic value of Visa Inc. (NYSE: V)

## Model Structure
- **Historical Data:** FY2024–FY2025 actuals (Revenue, EBIT, D&A, Capex, FCF)
- **Projections:** 5-year FCF forecast (FY2026–FY2030)
- **WACC:** Built using CAPM for cost of equity + after-tax cost of debt
- **Terminal Value:** Gordon Growth Model with 3% perpetual growth rate
- **Sensitivity Analysis:** 5×5 matrix across WACC and terminal growth rate

## Key Outputs
| Metric | Value |
|--------|-------|
| Implied Share Price (Base Case) | $294 |
| Enterprise Value | $620B |
| WACC | 7.17% |
| Terminal Growth Rate | 3.0% |
| Visa Market Price (Jun 2026) | ~$350 |

## Assumptions
- Revenue growth decelerating from 10% → 7% over 5 years
- EBIT margins stable at 60–62% (asset-light business model)
- Tax rate: 17% (Visa effective rate)
- D&A: 1.5% of revenue | Capex: 3.7% of revenue

## Tools
Microsoft Excel — built with cross-sheet formula references, 
CAPM-based WACC, Gordon Growth Model terminal value, and 
conditional formatting sensitivity table
