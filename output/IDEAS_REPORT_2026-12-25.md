# IDEAS REPORT — 2026-12-25

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.55% | < 21d MA (3.67) and < p75 of 252d (3.18) | FAIL |
| Yield curve (10y-2y) | +0.19% (positive, flattening) | informational only in v1 | — |
| Volatility (VIX) | 15.7 | < 22 and < 50d MA (21.4) | PASS |
| Financial conditions (NFCI) | -0.44 | < 0.0 (loose) | PASS |
| SPY trend | 734 vs 200DMA 732 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.9% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLC | Communication Services (breadth 77%) | +10.92% | +6.59% | 108.8 | +10.26% | Leading | #1 |
| XLRE | Real Estate (breadth 79%) | +3.06% | +12.18% | 105.4 | +2.40% | Leading | #2 |
| XLU | Utilities | -1.12% | +15.00% | 103.4 | -1.35% | Weakening |  |
| XLY | Consumer Discretionary | -0.53% | +11.52% | 104.7 | -1.18% | Weakening |  |
| XLP | Consumer Staples | -3.25% | +13.21% | 105.5 | -5.10% | Weakening |  |
| XBI | Biotech (breadth 62%) | +4.77% | +4.65% | 102.6 | +1.60% | Leading | #3 |
| XLV | Health Care (breadth 62%) | -1.42% | +10.20% | 106.6 | -4.86% | Weakening |  |
| IGV | Software | +6.72% | +0.62% | 104.3 | +5.01% | Leading |  |
| XLI | Industrials | +2.08% | +4.13% | 99.8 | +2.55% | Improving |  |
| XLE | Energy | +1.46% | +2.92% | 102.4 | -0.51% | Weakening |  |
| XLF | Financials | -1.86% | +6.17% | 101.2 | -3.24% | Weakening |  |
| XLB | Materials | -2.38% | +4.03% | 99.3 | -2.61% | Lagging |  |
| XLK | Information Technology | +0.87% | -10.24% | 95.0 | +2.91% | Improving |  |
| SMH | Semiconductors | -3.60% | -20.63% | 85.6 | +1.42% | Improving |  |
| AI_INFRA | AI Infrastructure (breadth 73%) | +9.39% | -4.56% | 98.6 | +11.87% | Improving | #4 |

## ③ Ranked ideas (5)

### 1. EXR — Pullback to value (score 43.3)

Extra Space Storage — pullback to value in Real Estate (sector rank #2), relative strength top 23% of candidates, flow neutral.

- **Entry:** 157.73 (At market (price at high-volume node))
- **Stop:** 150.99 (below anchored VWAP, 4.3% risk)
- **Target:** 180.73 (measured move (value-area width projected))
- **R:R:** 3.41  |  **Free-flow (+1R):** 164.47
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 4.3% below entry (~2.5 ATR), below anchored VWAP.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 2. RMD — Pullback to value (score 15.5)

ResMed — pullback to value in Health Care (sector rank #3), relative strength top 68% of candidates, flow neutral.

- **Entry:** 241.81 (At market (price at high-volume node))
- **Stop:** 229.95 (below anchored VWAP, 4.9% risk)
- **Target:** 272.96 (52-week high)
- **R:R:** 2.63  |  **Free-flow (+1R):** 253.67
- **Risks:**
  - (medium) Trading 5% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 4.9% below entry (~2.0 ATR), below anchored VWAP.
  - (info) Reward/risk of 2.63 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 3. MDT — Pullback to value (score 13.4)

Medtronic — pullback to value in Health Care (sector rank #3), relative strength top 74% of candidates, flow neutral.

- **Entry:** 93.34 (At market (price at high-volume node))
- **Stop:** 89.97 (below anchored VWAP, 3.6% risk)
- **Target:** 104.15 (52-week high)
- **R:R:** 3.21  |  **Free-flow (+1R):** 96.71
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.6% below entry (~1.6 ATR), below anchored VWAP.

### 4. WAT — Pullback to value (score 12.9)

Waters Corporation — pullback to value in Health Care (sector rank #3), relative strength top 60% of candidates, flow diverging.

- **Entry:** 473.07 (Limit at high-volume node (473.07))
- **Stop:** 435.7 (below anchored VWAP, 7.9% risk)
- **Target:** 577.41 (measured move (value-area width projected))
- **R:R:** 2.79  |  **Free-flow (+1R):** 510.43
- **Risks:**
  - (high) Extended 11% above anchored VWAP — heavy chase risk; wait for the limit level, do not buy at market.
  - (high) Volume-flow divergence: price made new highs that the flow line did not confirm — demand may be thinning.
  - (info) Stop sits 7.9% below entry (~3.3 ATR), below anchored VWAP.
  - (info) Reward/risk of 2.79 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 5. VTR — Pullback to value (score 8.7)

Ventas — pullback to value in Real Estate (sector rank #2), relative strength top 77% of candidates, flow diverging.

- **Entry:** 90.08 (Limit at high-volume node (90.08))
- **Stop:** 87.98 (below anchored VWAP, 2.3% risk)
- **Target:** 99.93 (52-week high)
- **R:R:** 4.68  |  **Free-flow (+1R):** 92.19
- **Risks:**
  - (high) Volume-flow divergence: price made new highs that the flow line did not confirm — demand may be thinning.
  - (info) Stop sits 2.3% below entry (~1.1 ATR), below anchored VWAP.

## ④ Appendix

**Watch — no valid trade yet:**

- SOLV (Health Care, score 89.5): pullback to value but R:R 2.17 below 2.5 floor
- IDXX (Health Care, score 80.0): pullback to value but R:R 1.51 below 2.5 floor
- CCI (Real Estate, score 80.0): acceptance breakout but R:R 1.71 below 2.5 floor
- MCK (Health Care, score 80.0): pullback to value but R:R 0.22 below 2.5 floor
- CSCO (AI Infrastructure, score 80.0): acceptance breakout but R:R 1.37 below 2.5 floor
- HCA (Health Care, score 80.0): acceptance breakout but R:R 0.81 below 2.5 floor
- WELL (Real Estate, score 80.0): acceptance breakout but R:R 1.13 below 2.5 floor
- VZ (Communication Services, score 79.4): acceptance breakout but R:R 1.42 below 2.5 floor
- HSIC (Health Care, score 77.9): pullback to value but R:R 1.79 below 2.5 floor
- SPG (Real Estate, score 75.7): pullback to value but R:R 2.1 below 2.5 floor
- KIM (Real Estate, score 75.0): pullback to value but R:R 1.15 below 2.5 floor
- HST (Real Estate, score 75.0): pullback to value but R:R 1.89 below 2.5 floor
- BXP (Real Estate, score 75.0): pullback to value but R:R 2.34 below 2.5 floor
- ESS (Real Estate, score 69.5): pullback to value but R:R 1.67 below 2.5 floor
- PSA (Real Estate, score 69.0): pullback to value but R:R 1.59 below 2.5 floor
- ELV (Health Care, score 64.6): pullback to value but R:R 2.18 below 2.5 floor
- STE (Health Care, score 60.5): pullback to value but R:R 1.3 below 2.5 floor
- BIIB (Health Care, score 60.0): pullback to value but R:R 1.86 below 2.5 floor
- REGN (Health Care, score 60.0): pullback to value but R:R 1.38 below 2.5 floor
- MRNA (Health Care, score 60.0): pullback to value but R:R 1.54 below 2.5 floor
- EW (Health Care, score 60.0): pullback to value but R:R 1.38 below 2.5 floor
- LH (Health Care, score 60.0): pullback to value but R:R 1.47 below 2.5 floor
- CRL (Health Care, score 60.0): pullback to value but R:R 0.57 below 2.5 floor
- BDX (Health Care, score 60.0): pullback to value but R:R 0.44 below 2.5 floor
- AMGN (Health Care, score 60.0): pullback to value but R:R 2.29 below 2.5 floor
- ABBV (Health Care, score 60.0): pullback to value but R:R 0.65 below 2.5 floor
- MTD (Health Care, score 60.0): pullback to value but R:R 0.66 below 2.5 floor
- VTRS (Health Care, score 58.4): pullback to value but R:R 0.87 below 2.5 floor
- ZBH (Health Care, score 58.3): pullback to value but R:R 2.43 below 2.5 floor
- DOC (Real Estate, score 57.5): pullback to value but R:R 0.97 below 2.5 floor
- HUM (Health Care, score 40.0): pullback to value but R:R 1.65 below 2.5 floor
- LYV (Communication Services, score 40.0): no qualifying structure yet
- FOX (Communication Services, score 40.0): no qualifying structure yet
- ANET (AI Infrastructure, score 40.0): no qualifying structure yet
- VMRK (Real Estate, score 40.0): pullback to value but R:R 1.11 below 2.5 floor
- IQV (Health Care, score 40.0): pullback to value but R:R 1.84 below 2.5 floor
- TKO (Communication Services, score 39.8): breakout extended (18 sessions above VAH)
- A (Health Care, score 39.8): no qualifying structure yet
- AMT (Real Estate, score 38.8): breakout extended (14 sessions above VAH)
- WST (Health Care, score 33.1): no qualifying structure yet
- ABT (Health Care, score 31.2): no qualifying structure yet
- LLY (Health Care, score 23.9): no qualifying structure yet
- BAX (Health Care, score 20.7): no qualifying structure yet
- CAH (Health Care, score 20.0): breakout extended (35 sessions above VAH)
- ROIV (Health Care, score 20.0): no qualifying structure yet
- GEHC (Health Care, score 20.0): closes above VAH but flow not confirming
- GILD (Health Care, score 20.0): no qualifying structure yet
- VRTX (Health Care, score 20.0): below anchored VWAP
- OMC (Communication Services, score 19.4): no qualifying structure yet
- COR (Health Care, score 16.4): breakout extended (16 sessions above VAH)
- DIS (Communication Services, score 0.0): breakout extended (22 sessions above VAH)
- DGX (Health Care, score 0.0): closes above VAH but flow not confirming
- UDR (Real Estate, score 0.0): no qualifying structure yet
- FOXA (Communication Services, score 0.0): closes above VAH but flow not confirming
- TMO (Health Care, score 0.0): no qualifying structure yet
- DHR (Health Care, score 0.0): closes above VAH but flow not confirming
- RVTY (Health Care, score 0.0): closes above VAH but flow not confirming

**Near-misses (failed exactly one screen filter):**

- CMCSA (Communication Services): failed “50DMA > 200DMA”
- SBAC (Real Estate): failed “50DMA > 200DMA”
- UHS (Health Care): failed “near 52w high”
- ISRG (Health Care): failed “near 52w high”
- INVH (Real Estate): failed “50DMA > 200DMA”
- CNC (Health Care): failed “near 52w high”
- EQIX (Real Estate): failed “50DMA > 200DMA”
- IRM (Real Estate): failed “50DMA > 200DMA”
- VEEV (Health Care): failed “near 52w high”
- T (Communication Services): failed “50DMA > 200DMA”
- JNJ (Health Care): failed “63d return beats SPY”
- META (Communication Services): failed “63d return beats SPY”
- MRK (Health Care): failed “63d return beats SPY”
- DXCM (Health Care): failed “63d return beats SPY”
- INCY (Health Care): failed “63d return beats SPY”

---
*Generated by Ideas Engine. Research tool — not investment advice.*