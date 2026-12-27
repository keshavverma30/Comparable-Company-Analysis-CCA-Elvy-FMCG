# Comparable Company Analysis (CCA) — Elvy FMCG

A relative valuation model benchmarking **Elvy FMCG** against five listed Indian FMCG peers in Microsoft Excel (amounts in **₹ lakhs** unless noted), backed by a dedicated **Source Data** audit tab using Screener.in market and TTM financial data (as of Nov 2–3, 2026).

## Peer Set & Trading Multiples

| Company | Share Price (₹) | Enterprise Value (₹ L) | EV/Revenue | EV/EBITDA | P/E |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Elvy FMCG** *(Target)* | ₹125 | ₹199 | 0.24x | 0.65x | 0.93x |
| Hindustan Unilever (HUL) | ₹1,963 | ₹4,55,89,600 | 6.67x | 29.12x | 41.20x |
| Godrej Consumer Products | ₹830 | ₹87,59,800 | 5.30x | 26.20x | 43.18x |
| Colgate-Palmolive (India) | ₹1,575 | ₹42,88,700 | 6.71x | 22.48x | 31.45x |
| Dabur India | ₹374 | ₹58,59,600 | 4.32x | 23.22x | 34.03x |
| P&G Hygiene & Health Care | ₹6,885 | ₹22,33,600 | 5.26x | 20.78x | 28.24x |
| **Peer Average** | — | — | **5.65x** | **24.36x** | **35.62x** |
| **Peer Median** | — | — | **5.30x** | **23.22x** | **34.03x** |

## Implied Valuation Summary (Elvy FMCG)

| Metric | EV/Revenue | EV/EBITDA | P/E |
| :--- | :---: | :---: | :---: |
| **Implied Enterprise Value (₹ L)** | ₹4,476.04 | ₹7,080.74 | ₹4,668.02 |
| **Less: Net Debt (₹ L)** | ₹74.00 | ₹74.00 | ₹74.00 |
| **Implied Market Value (₹ L)** | ₹4,402.04 | ₹7,006.74 | ₹4,594.02 |
| **Implied Value / Share (₹)** | ₹4,402.04 | ₹7,006.74 | ₹4,594.02 |

## Workbook Structure
- **`CCA`** — Market data, financials, trading multiples, peer averages/medians, and implied valuation bridge for Elvy FMCG.
- **`Source Data`** — Raw Screener.in inputs, price dates, balance sheet dates, consolidated vs. standalone bases, and normalization notes.

## Key Methodology & Adjustments
- **HUL Earnings Normalization:** Adjusted HUL's TTM net profit to exclude a one-off Dec-2025 gain (other income of ₹4,048 Cr), applying Screener's normalized P/E of 41.2x so peer P/E benchmarks are not distorted.
- **Net Debt Proxy:** Modeled as `Borrowings − Investments` (cash balances are not separately netted where Screener does not disclose them).
- **Scale & Basis Notes:** Conversion uses `₹1 Crore = 100 Lakhs`; Colgate-Palmolive and P&G Hygiene & Health Care reflect standalone bases as reported, while HUL, Godrej, and Dabur reflect consolidated bases.

## Files Included
- [`Comparable Company Analysis project.xlsx`](./Comparable%20Company%20Analysis%20project.xlsx) — Excel valuation workbook
- [`elvy_fmcg_cca_summary.pdf`](./elvy_fmcg_cca_summary.pdf) — One-page executive summary with Elvy FMCG header logo
