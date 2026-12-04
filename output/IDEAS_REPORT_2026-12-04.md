# IDEAS REPORT — 2026-12-04

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.48% | < 21d MA (3.49) and < p75 of 252d (3.11) | FAIL |
| Yield curve (10y-2y) | +0.22% (positive, flattening) | informational only in v1 | — |
| Volatility (VIX) | 18.4 | < 22 and < 50d MA (19.7) | PASS |
| Financial conditions (NFCI) | -0.41 | < 0.0 (loose) | PASS |
| SPY trend | 739 vs 200DMA 732 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.8% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLP | Consumer Staples (breadth 82%) | +5.10% | +12.42% | 109.3 | +3.30% | Leading | #1 |
| XLU | Utilities (breadth 93%) | +4.84% | +8.69% | 105.3 | +4.94% | Leading | #2 |
| XLY | Consumer Discretionary (breadth 65%) | +4.94% | +8.09% | 106.7 | +4.77% | Leading | #3 |
| XBI | Biotech | +8.24% | +4.30% | 109.2 | +5.83% | Leading |  |
| XLV | Health Care | +1.20% | +9.91% | 109.9 | -2.83% | Weakening |  |
| XLC | Communication Services | +9.10% | +0.29% | 101.3 | +10.62% | Leading |  |
| XLRE | Real Estate | +2.51% | +4.18% | 102.6 | +2.23% | Leading |  |
| XLI | Industrials | +2.58% | +3.13% | 100.9 | +3.13% | Leading |  |
| XLB | Materials | +1.27% | +3.82% | 104.0 | +0.87% | Leading |  |
| XLF | Financials | +0.98% | +1.15% | 103.1 | -0.99% | Weakening |  |
| IGV | Software | +1.61% | -0.24% | 104.1 | +0.77% | Leading |  |
| XLE | Energy | -3.76% | +1.97% | 104.8 | -5.29% | Weakening |  |
| XLK | Information Technology | -3.33% | -5.89% | 93.5 | -2.02% | Lagging |  |
| SMH | Semiconductors | -7.51% | -10.94% | 85.4 | -4.43% | Lagging |  |
| AI_INFRA | AI Infrastructure (breadth 40%) | -0.50% | -6.00% | 94.7 | +1.87% | Improving | #4 |

## ③ Ranked ideas (6)

### 1. CL — Pullback to value (score 32.0)

Colgate-Palmolive — pullback to value in Consumer Staples (sector rank #1), relative strength top 51% of candidates, flow neutral.

- **Entry:** 98.46 (At market (price at high-volume node))
- **Stop:** 95.11 (below anchored VWAP, 3.4% risk)
- **Target:** 109.49 (measured move (value-area width projected))
- **R:R:** 3.29  |  **Free-flow (+1R):** 101.81
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.4% below entry (~1.6 ATR), below anchored VWAP.

### 2. KDP — Pullback to value (score 22.0)

Keurig Dr Pepper — pullback to value in Consumer Staples (sector rank #1), relative strength top 67% of candidates, flow neutral.

- **Entry:** 34.99 (At market (price at high-volume node))
- **Stop:** 33.81 (below anchored VWAP, 3.4% risk)
- **Target:** 38.25 (52-week high)
- **R:R:** 2.76  |  **Free-flow (+1R):** 36.17
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.4% below entry (~1.2 ATR), below anchored VWAP.
  - (info) Reward/risk of 2.76 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 3. WEC — Pullback to value (score 19.7)

WEC Energy Group — pullback to value in Utilities (sector rank #2), relative strength top 40% of candidates, flow diverging.

- **Entry:** 117.37 (Limit at POC (117.37))
- **Stop:** 112.44 (below anchored VWAP, 4.2% risk)
- **Target:** 132.86 (measured move (value-area width projected))
- **R:R:** 3.14  |  **Free-flow (+1R):** 122.3
- **Risks:**
  - (medium) Trading 6% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (high) Volume-flow divergence: price made new highs that the flow line did not confirm — demand may be thinning.
  - (info) Stop sits 4.2% below entry (~2.8 ATR), below anchored VWAP.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 4. SYY — Pullback to value (score 14.0)

Sysco — pullback to value in Consumer Staples (sector rank #1), relative strength top 84% of candidates, flow confirming.

- **Entry:** 82.16 (At market (price already inside ±1% of POC))
- **Stop:** 80.15 (below anchored VWAP, 2.4% risk)
- **Target:** 89.25 (52-week high)
- **R:R:** 3.53  |  **Free-flow (+1R):** 84.17
- **Risks:**
  - (info) Stop sits 2.4% below entry (~1.2 ATR), below anchored VWAP.

### 5. GRMN — Pullback to value (score 13.4)

Garmin — pullback to value in Consumer Discretionary (sector rank #3), relative strength top 73% of candidates, flow neutral.

- **Entry:** 284.87 (Limit at POC (284.87))
- **Stop:** 276.28 (below anchored VWAP (widened to 1 ATR), 3.0% risk)
- **Target:** 311.95 (52-week high)
- **R:R:** 3.15  |  **Free-flow (+1R):** 293.46
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.0% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).

### 6. ABNB — Pullback to value (score 1.1)

Airbnb — pullback to value in Consumer Discretionary (sector rank #3), relative strength top 98% of candidates, flow neutral.

- **Entry:** 182.18 (At market (price already inside ±1% of POC))
- **Stop:** 167.08 (below anchored VWAP, 8.3% risk)
- **Target:** 243.08 (measured move (value-area width projected))
- **R:R:** 4.03  |  **Free-flow (+1R):** 197.28
- **Risks:**
  - (medium) Trading 9% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 8.3% below entry (~2.4 ATR), below anchored VWAP.

## ④ Appendix

**Watch — no valid trade yet:**

- COST (Consumer Staples, score 80.0): pullback to value but R:R 0.99 below 2.5 floor
- EL (Consumer Staples, score 80.0): acceptance breakout but R:R 2.06 below 2.5 floor
- D (Utilities, score 80.0): pullback to value but R:R 0.59 below 2.5 floor
- PNW (Utilities, score 68.8): pullback to value but R:R 1.14 below 2.5 floor
- AMZN (Consumer Discretionary, score 68.4): pullback to value but R:R 2.14 below 2.5 floor
- KMB (Consumer Staples, score 64.3): pullback to value but R:R 2.11 below 2.5 floor
- MAR (Consumer Discretionary, score 60.0): pullback to value but R:R 1.75 below 2.5 floor
- HAS (Consumer Discretionary, score 60.0): pullback to value but R:R 0.59 below 2.5 floor
- RL (Consumer Discretionary, score 60.0): pullback to value but R:R 1.53 below 2.5 floor
- HLT (Consumer Discretionary, score 60.0): pullback to value but R:R 1.69 below 2.5 floor
- KR (Consumer Staples, score 60.0): pullback to value but R:R 1.2 below 2.5 floor
- CHD (Consumer Staples, score 60.0): pullback to value but R:R 1.36 below 2.5 floor
- ULTA (Consumer Discretionary, score 60.0): pullback to value but R:R 0.69 below 2.5 floor
- MO (Consumer Staples, score 60.0): pullback to value but R:R 1.5 below 2.5 floor
- ED (Utilities, score 60.0): pullback to value but R:R 2.39 below 2.5 floor
- KO (Consumer Staples, score 60.0): pullback to value but R:R 0.57 below 2.5 floor
- DG (Consumer Staples, score 60.0): pullback to value but R:R 2.02 below 2.5 floor
- SJM (Consumer Staples, score 59.7): pullback to value but R:R 1.98 below 2.5 floor
- ANET (AI Infrastructure, score 57.2): pullback to value but R:R 2.07 below 2.5 floor
- WMT (Consumer Staples, score 40.0): breakout extended (25 sessions above VAH)
- DLTR (Consumer Staples, score 40.0): breakout extended (25 sessions above VAH)
- DRI (Consumer Discretionary, score 40.0): no qualifying structure yet
- CCEP (Consumer Staples, score 40.0): breakout extended (21 sessions above VAH)
- AWK (Utilities, score 40.0): breakout extended (24 sessions above VAH)
- MDLZ (Consumer Staples, score 40.0): breakout extended (24 sessions above VAH)
- EVRG (Utilities, score 40.0): pullback to value but R:R 1.79 below 2.5 floor
- TGT (Consumer Staples, score 40.0): no qualifying structure yet
- SBUX (Consumer Discretionary, score 40.0): no qualifying structure yet
- RCL (Consumer Discretionary, score 20.0): closes above VAH but flow not confirming
- CCL (Consumer Discretionary, score 20.0): no qualifying structure yet
- BBY (Consumer Discretionary, score 20.0): closes above VAH but flow not confirming
- BF-B (Consumer Staples, score 20.0): closes above VAH but flow not confirming
- PM (Consumer Staples, score 20.0): below anchored VWAP
- EBAY (Consumer Discretionary, score 20.0): below anchored VWAP
- MNST (Consumer Staples, score 20.0): below anchored VWAP
- KHC (Consumer Staples, score 4.9): no qualifying structure yet
- PG (Consumer Staples, score 0.0): breakout extended (30 sessions above VAH)
- TSLA (Consumer Discretionary, score 0.0): closes above VAH but flow not confirming
- YUM (Consumer Discretionary, score 0.0): closes above VAH but flow not confirming

**Near-misses (failed exactly one screen filter):**

- TSN (Consumer Staples): failed “50DMA > 200DMA”
- CLX (Consumer Staples): failed “50DMA > 200DMA”
- STZ (Consumer Staples): failed “50DMA > 200DMA”
- HD (Consumer Discretionary): failed “50DMA > 200DMA”
- PWR (AI Infrastructure): failed “50DMA > 200DMA”
- LNT (Utilities): failed “50DMA > 200DMA”
- SO (Utilities): failed “50DMA > 200DMA”
- DUK (Utilities): failed “50DMA > 200DMA”
- XEL (Utilities): failed “50DMA > 200DMA”
- NI (Utilities): failed “50DMA > 200DMA”
- AEE (Utilities): failed “50DMA > 200DMA”
- AEP (Utilities): failed “50DMA > 200DMA”
- CNP (Utilities): failed “50DMA > 200DMA”
- PEG (Utilities): failed “50DMA > 200DMA”
- EXC (Utilities): failed “50DMA > 200DMA”
- NEE (Utilities): failed “50DMA > 200DMA”
- ORLY (Consumer Discretionary): failed “50DMA > 200DMA”
- ATO (Utilities): failed “50DMA > 200DMA”
- ETR (Utilities): failed “50DMA > 200DMA”
- CMG (Consumer Discretionary): failed “50DMA > 200DMA”
- PPL (Utilities): failed “50DMA > 200DMA”
- PHM (Consumer Discretionary): failed “50DMA > 200DMA”
- DHI (Consumer Discretionary): failed “50DMA > 200DMA”
- ES (Utilities): failed “50DMA > 200DMA”
- FE (Utilities): failed “50DMA > 200DMA”
- CSCO (AI Infrastructure): failed “near 52w high”
- GM (Consumer Discretionary): failed “63d return beats SPY”

---
*Generated by Ideas Engine. Research tool — not investment advice.*