# IDEAS REPORT — 2026-12-31

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.51% | < 21d MA (3.63) and < p75 of 252d (3.19) | FAIL |
| Yield curve (10y-2y) | +0.23% (positive, steepening) | informational only in v1 | — |
| Volatility (VIX) | 15.6 | < 22 and < 50d MA (21.2) | PASS |
| Financial conditions (NFCI) | -0.46 | < 0.0 (loose) | PASS |
| SPY trend | 736 vs 200DMA 734 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.8% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLC | Communication Services (breadth 77%) | +6.88% | +7.76% | 107.7 | +5.98% | Leading | #1 |
| XLRE | Real Estate (breadth 83%) | +1.22% | +12.94% | 105.6 | +0.68% | Leading | #2 |
| XLU | Utilities | -0.92% | +14.01% | 103.8 | -1.00% | Weakening |  |
| XLY | Consumer Discretionary | -2.48% | +12.08% | 104.5 | -3.10% | Weakening |  |
| XLP | Consumer Staples | -4.16% | +13.47% | 106.1 | -5.82% | Weakening |  |
| IGV | Software (breadth 44%) | +5.89% | +2.81% | 104.7 | +3.95% | Leading | #3 |
| XLE | Energy | +1.60% | +6.58% | 104.3 | -0.45% | Weakening |  |
| XLV | Health Care | -2.38% | +10.20% | 107.2 | -5.49% | Weakening |  |
| XLI | Industrials | +1.07% | +3.67% | 100.1 | +1.71% | Leading |  |
| XLF | Financials | -3.12% | +7.37% | 101.6 | -4.26% | Weakening |  |
| XLB | Materials | -4.79% | +5.97% | 100.4 | -4.85% | Weakening |  |
| XBI | Biotech | -3.81% | +2.01% | 100.9 | -6.13% | Weakening |  |
| XLK | Information Technology (breadth 44%) | +2.58% | -11.03% | 94.7 | +4.59% | Improving |  |
| SMH | Semiconductors (breadth 44%) | -0.21% | -23.27% | 84.7 | +5.12% | Improving |  |
| AI_INFRA | AI Infrastructure (breadth 67%) | +13.01% | -5.55% | 98.2 | +15.42% | Improving | #4 |

## ③ Ranked ideas (5)

### 1. EXR — Pullback to value (score 34.8)

Extra Space Storage — pullback to value in Real Estate (sector rank #2), relative strength top 36% of candidates, flow neutral.

- **Entry:** 156.45 (Limit at high-volume node (156.45))
- **Stop:** 151.22 (below anchored VWAP, 3.3% risk)
- **Target:** 180.1 (measured move (value-area width projected))
- **R:R:** 4.52  |  **Free-flow (+1R):** 161.68
- **Risks:**
  - (medium) Trading 5% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.3% below entry (~2.1 ATR), below anchored VWAP.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 2. KIM — Pullback to value (score 25.2)

Kimco Realty — pullback to value in Real Estate (sector rank #2), relative strength top 60% of candidates, flow neutral.

- **Entry:** 25.48 (Limit at POC (25.48))
- **Stop:** 24.56 (below anchored VWAP, 3.6% risk)
- **Target:** 28.74 (measured move (value-area width projected))
- **R:R:** 3.52  |  **Free-flow (+1R):** 26.41
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.6% below entry (~2.7 ATR), below anchored VWAP.

### 3. BXP — Pullback to value (score 11.2)

BXP, Inc. — pullback to value in Real Estate (sector rank #2), relative strength top 87% of candidates, flow confirming.

- **Entry:** 62.86 (Limit at POC (62.86))
- **Stop:** 61.5 (below anchored VWAP (widened to 1 ATR), 2.2% risk)
- **Target:** 66.88 (nearest overhead high-volume node)
- **R:R:** 2.96  |  **Free-flow (+1R):** 64.22
- **Risks:**
  - (info) Stop sits 2.2% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).
  - (info) Reward/risk of 2.96 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 4. TXN — Pullback to value (score 7.8)

Texas Instruments — pullback to value in Information Technology (sector rank #3), relative strength top 89% of candidates, flow confirming.

- **Entry:** 292.01 (At market (price already inside ±1% of POC))
- **Stop:** 280.77 (below anchored VWAP (widened to 1 ATR), 3.8% risk)
- **Target:** 328.98 (52-week high)
- **R:R:** 3.29  |  **Free-flow (+1R):** 303.25
- **Risks:**
  - (info) Stop sits 3.8% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).

### 5. TEL — Acceptance breakout above value (score 5.8)

TE Connectivity — acceptance breakout above value in Information Technology (sector rank #3), relative strength top 91% of candidates, flow confirming.

- **Entry:** 218.14 (Buy-stop on retest of VAH (217.05 + 0.5%))
- **Stop:** 209.84 (below anchored VWAP, 3.8% risk)
- **Target:** 244.84 (52-week high)
- **R:R:** 3.22  |  **Free-flow (+1R):** 226.44
- **Risks:**
  - (info) Stop sits 3.8% below entry (~1.4 ATR), below anchored VWAP.

## ④ Appendix

**Watch — no valid trade yet:**

- CCI (Real Estate, score 80.0): acceptance breakout but R:R 1.59 below 2.5 floor
- MSI (Information Technology, score 80.0): acceptance breakout but R:R 0.52 below 2.5 floor
- CSCO (Information Technology, score 80.0): acceptance breakout but R:R 1.39 below 2.5 floor
- FOX (Communication Services, score 80.0): acceptance breakout but R:R 0.48 below 2.5 floor
- FTNT (Information Technology, score 80.0): acceptance breakout but R:R 0.47 below 2.5 floor
- ANET (Information Technology, score 80.0): acceptance breakout but R:R 1.91 below 2.5 floor
- VZ (Communication Services, score 80.0): acceptance breakout but R:R 1.25 below 2.5 floor
- P (Information Technology, score 80.0): acceptance breakout but R:R 1.18 below 2.5 floor
- META (Communication Services, score 80.0): acceptance breakout but R:R 1.23 below 2.5 floor
- CMCSA (Communication Services, score 79.2): acceptance breakout but R:R 1.4 below 2.5 floor
- DOC (Real Estate, score 77.7): pullback to value but R:R 0.75 below 2.5 floor
- SPG (Real Estate, score 70.9): pullback to value but R:R 1.07 below 2.5 floor
- PSA (Real Estate, score 69.7): pullback to value but R:R 1.74 below 2.5 floor
- AAPL (Information Technology, score 63.4): pullback to value but R:R 1.23 below 2.5 floor
- TDY (Information Technology, score 63.0): pullback to value but R:R 1.08 below 2.5 floor
- ROP (Information Technology, score 60.0): pullback to value but R:R 0.7 below 2.5 floor
- TYL (Information Technology, score 60.0): pullback to value but R:R 0.93 below 2.5 floor
- IBM (Information Technology, score 60.0): pullback to value but R:R 1.15 below 2.5 floor
- CRWD (Information Technology, score 60.0): pullback to value but R:R 1.84 below 2.5 floor
- ESS (Real Estate, score 47.9): pullback to value but R:R 1.27 below 2.5 floor
- VTR (Real Estate, score 41.4): no qualifying structure yet
- CDW (Information Technology, score 40.0): breakout extended (35 sessions above VAH)
- PANW (Information Technology, score 40.0): breakout extended (21 sessions above VAH)
- TKO (Communication Services, score 40.0): breakout extended (21 sessions above VAH)
- VRSN (Information Technology, score 40.0): no qualifying structure yet
- AMT (Real Estate, score 40.0): breakout extended (17 sessions above VAH)
- SHOP (Information Technology, score 40.0): no qualifying structure yet
- OKTA (Information Technology, score 40.0): no qualifying structure yet
- UDR (Real Estate, score 40.0): no qualifying structure yet
- WELL (Real Estate, score 40.0): breakout extended (18 sessions above VAH)
- PLTR (Information Technology, score 40.0): no qualifying structure yet
- HST (Real Estate, score 28.5): no qualifying structure yet
- OMC (Communication Services, score 20.0): closes above VAH but flow not confirming
- GEN (Information Technology, score 0.0): no qualifying structure yet
- PTC (Information Technology, score 0.0): no qualifying structure yet
- DIS (Communication Services, score 0.0): closes above VAH but flow not confirming
- FOXA (Communication Services, score 0.0): closes above VAH but flow not confirming
- LYV (Communication Services, score 0.0): closes above VAH but flow not confirming
- VMRK (Real Estate, score 0.0): closes above VAH but flow not confirming
- HPQ (Information Technology, score 0.0): closes above VAH but flow not confirming

**Near-misses (failed exactly one screen filter):**

- ACN (Information Technology): failed “near 52w high”
- SBAC (Real Estate): failed “50DMA > 200DMA”
- NXPI (Information Technology): failed “near 52w high”
- GDDY (Information Technology): failed “near 52w high”
- O (Real Estate): failed “50DMA > 200DMA”
- CTSH (Information Technology): failed “near 52w high”
- TRI (Information Technology): failed “near 52w high”
- EQIX (Real Estate): failed “50DMA > 200DMA”
- INVH (Real Estate): failed “50DMA > 200DMA”
- FFIV (Information Technology): failed “50DMA > 200DMA”
- PWR (AI Infrastructure): failed “50DMA > 200DMA”
- T (Communication Services): failed “50DMA > 200DMA”
- APH (Information Technology): failed “63d return beats SPY”
- SWKS (Information Technology): failed “63d return beats SPY”

---
*Generated by Ideas Engine. Research tool — not investment advice.*