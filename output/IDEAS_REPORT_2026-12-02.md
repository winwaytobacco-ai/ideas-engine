# IDEAS REPORT — 2026-12-02

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.51% | < 21d MA (3.49) and < p75 of 252d (3.10) | FAIL |
| Yield curve (10y-2y) | +0.19% (positive, flattening) | informational only in v1 | — |
| Volatility (VIX) | 19.3 | < 22 and < 50d MA (19.7) | PASS |
| Financial conditions (NFCI) | -0.41 | < 0.0 (loose) | PASS |
| SPY trend | 739 vs 200DMA 732 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.8% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLC | Communication Services (breadth 64%) | +12.00% | +1.83% | 103.1 | +13.72% | Leading | #1 |
| XLY | Consumer Discretionary (breadth 69%) | +4.60% | +9.23% | 107.5 | +4.49% | Leading | #2 |
| XLP | Consumer Staples (breadth 88%) | +2.63% | +11.03% | 109.3 | +0.91% | Leading | #3 |
| XLU | Utilities | +3.75% | +8.35% | 105.2 | +3.94% | Leading |  |
| XLV | Health Care | +1.54% | +10.11% | 111.1 | -2.49% | Weakening |  |
| XBI | Biotech | +9.16% | +1.95% | 108.5 | +6.83% | Leading |  |
| XLRE | Real Estate | +2.12% | +4.19% | 102.5 | +1.88% | Leading |  |
| XLI | Industrials | +2.45% | +2.36% | 100.1 | +3.03% | Leading |  |
| XLF | Financials | +1.33% | +2.95% | 104.6 | -0.61% | Weakening |  |
| IGV | Software | -0.51% | -0.51% | 101.5 | -1.42% | Weakening |  |
| XLB | Materials | -2.12% | +1.07% | 102.8 | -2.53% | Weakening |  |
| XLE | Energy | -3.22% | +1.94% | 106.7 | -4.73% | Weakening |  |
| XLK | Information Technology | -4.32% | -7.58% | 91.5 | -3.14% | Lagging |  |
| SMH | Semiconductors | -8.53% | -13.97% | 82.9 | -5.65% | Lagging |  |
| AI_INFRA | AI Infrastructure (breadth 33%) | +0.30% | -7.43% | 92.0 | +2.69% | Improving | #4 |

## ③ Ranked ideas (5)

### 1. CCL — Pullback to value (score 51.4)

Carnival Corporation — pullback to value in Consumer Discretionary (sector rank #2), relative strength top 5% of candidates, flow neutral.

- **Entry:** 28.69 (Limit at high-volume node (28.69))
- **Stop:** 26.91 (below anchored VWAP, 6.2% risk)
- **Target:** 33.28 (52-week high)
- **R:R:** 2.58  |  **Free-flow (+1R):** 30.47
- **Risks:**
  - (medium) Trading 9% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 6.2% below entry (~1.5 ATR), below anchored VWAP.
  - (info) Reward/risk of 2.58 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 2. KDP — Pullback to value (score 24.0)

Keurig Dr Pepper — pullback to value in Consumer Staples (sector rank #3), relative strength top 52% of candidates, flow neutral.

- **Entry:** 34.85 (Limit at high-volume node (34.85))
- **Stop:** 33.68 (below anchored VWAP (widened to 1 ATR), 3.4% risk)
- **Target:** 38.25 (52-week high)
- **R:R:** 2.91  |  **Free-flow (+1R):** 36.02
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.4% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).
  - (info) Reward/risk of 2.91 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 3. SYY — Pullback to value (score 12.2)

Sysco — pullback to value in Consumer Staples (sector rank #3), relative strength top 83% of candidates, flow confirming.

- **Entry:** 81.8 (At market (price already inside ±1% of POC))
- **Stop:** 80.1 (below anchored VWAP, 2.1% risk)
- **Target:** 89.25 (52-week high)
- **R:R:** 4.38  |  **Free-flow (+1R):** 83.5
- **Risks:**
  - (info) Stop sits 2.1% below entry (~1.0 ATR), below anchored VWAP.

### 4. ABNB — Pullback to value (score 6.4)

Airbnb — pullback to value in Consumer Discretionary (sector rank #2), relative strength top 88% of candidates, flow neutral.

- **Entry:** 184.06 (At market (price already inside ±1% of POC))
- **Stop:** 166.82 (below anchored VWAP, 9.4% risk)
- **Target:** 243.08 (measured move (value-area width projected))
- **R:R:** 3.42  |  **Free-flow (+1R):** 201.3
- **Risks:**
  - (high) Extended 10% above anchored VWAP — heavy chase risk; wait for the limit level, do not buy at market.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 9.4% below entry (~2.8 ATR), below anchored VWAP.

### 5. GM — Pullback to value (score 4.6)

General Motors — pullback to value in Consumer Discretionary (sector rank #2), relative strength top 93% of candidates, flow neutral.

- **Entry:** 83.29 (Limit at high-volume node (83.29))
- **Stop:** 80.57 (below anchored VWAP (widened to 1 ATR), 3.3% risk)
- **Target:** 92.43 (52-week high)
- **R:R:** 3.36  |  **Free-flow (+1R):** 86.01
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.3% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).

## ④ Appendix

**Watch — no valid trade yet:**

- COST (Consumer Staples, score 80.0): pullback to value but R:R 1.0 below 2.5 floor
- EL (Consumer Staples, score 80.0): acceptance breakout but R:R 2.04 below 2.5 floor
- CCEP (Consumer Staples, score 80.0): pullback to value but R:R 1.22 below 2.5 floor
- KMB (Consumer Staples, score 68.2): pullback to value but R:R 1.63 below 2.5 floor
- AMZN (Consumer Discretionary, score 61.6): pullback to value but R:R 1.07 below 2.5 floor
- MAR (Consumer Discretionary, score 60.0): pullback to value but R:R 1.53 below 2.5 floor
- RL (Consumer Discretionary, score 60.0): pullback to value but R:R 1.63 below 2.5 floor
- HLT (Consumer Discretionary, score 60.0): pullback to value but R:R 1.47 below 2.5 floor
- KR (Consumer Staples, score 60.0): pullback to value but R:R 1.17 below 2.5 floor
- MO (Consumer Staples, score 60.0): pullback to value but R:R 1.49 below 2.5 floor
- KO (Consumer Staples, score 60.0): pullback to value but R:R 0.44 below 2.5 floor
- GRMN (Consumer Discretionary, score 60.0): pullback to value but R:R 1.34 below 2.5 floor
- FOX (Communication Services, score 60.0): pullback to value but R:R 1.01 below 2.5 floor
- FOXA (Communication Services, score 60.0): pullback to value but R:R 2.23 below 2.5 floor
- SJM (Consumer Staples, score 59.8): pullback to value but R:R 1.77 below 2.5 floor
- WMT (Consumer Staples, score 40.0): breakout extended (24 sessions above VAH)
- DIS (Communication Services, score 40.0): breakout extended (24 sessions above VAH)
- PG (Consumer Staples, score 40.0): breakout extended (29 sessions above VAH)
- OMC (Communication Services, score 40.0): breakout extended (22 sessions above VAH)
- DRI (Consumer Discretionary, score 40.0): breakout extended (25 sessions above VAH)
- DLTR (Consumer Staples, score 40.0): breakout extended (24 sessions above VAH)
- MDLZ (Consumer Staples, score 40.0): breakout extended (23 sessions above VAH)
- TGT (Consumer Staples, score 40.0): no qualifying structure yet
- LYV (Communication Services, score 40.0): no qualifying structure yet
- SBUX (Consumer Discretionary, score 40.0): no qualifying structure yet
- RCL (Consumer Discretionary, score 20.0): no qualifying structure yet
- HAS (Consumer Discretionary, score 20.0): breakout extended (31 sessions above VAH)
- BBY (Consumer Discretionary, score 20.0): closes above VAH but flow not confirming
- ULTA (Consumer Discretionary, score 20.0): breakout extended (39 sessions above VAH)
- CHD (Consumer Staples, score 20.0): breakout extended (33 sessions above VAH)
- CL (Consumer Staples, score 20.0): no qualifying structure yet
- BF-B (Consumer Staples, score 20.0): no qualifying structure yet
- EBAY (Consumer Discretionary, score 20.0): below anchored VWAP
- DG (Consumer Staples, score 20.0): breakout extended (24 sessions above VAH)
- PM (Consumer Staples, score 20.0): below anchored VWAP
- ANET (AI Infrastructure, score 17.3): no qualifying structure yet
- KHC (Consumer Staples, score 3.0): no qualifying structure yet

**Near-misses (failed exactly one screen filter):**

- CLX (Consumer Staples): failed “50DMA > 200DMA”
- TSLA (Consumer Discretionary): failed “50DMA > 200DMA”
- STZ (Consumer Staples): failed “50DMA > 200DMA”
- HD (Consumer Discretionary): failed “50DMA > 200DMA”
- TSN (Consumer Staples): failed “50DMA > 200DMA”
- TTWO (Communication Services): failed “50DMA > 200DMA”
- PWR (AI Infrastructure): failed “50DMA > 200DMA”
- YUM (Consumer Discretionary): failed “50DMA > 200DMA”
- META (Communication Services): failed “near 52w high”
- TKO (Communication Services): failed “50DMA > 200DMA”
- ORLY (Consumer Discretionary): failed “50DMA > 200DMA”
- DHI (Consumer Discretionary): failed “50DMA > 200DMA”
- PEP (Consumer Staples): failed “50DMA > 200DMA”
- PHM (Consumer Discretionary): failed “50DMA > 200DMA”
- CMG (Consumer Discretionary): failed “50DMA > 200DMA”
- MNST (Consumer Staples): failed “close > 200DMA”

---
*Generated by Ideas Engine. Research tool — not investment advice.*