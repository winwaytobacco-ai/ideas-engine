# IDEAS REPORT — 2026-12-30

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.52% | < 21d MA (3.64) and < p75 of 252d (3.19) | FAIL |
| Yield curve (10y-2y) | +0.22% (positive, flattening) | informational only in v1 | — |
| Volatility (VIX) | 15.4 | < 22 and < 50d MA (21.3) | PASS |
| Financial conditions (NFCI) | -0.44 | < 0.0 (loose) | PASS |
| SPY trend | 739 vs 200DMA 733 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.8% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLC | Communication Services (breadth 82%) | +8.00% | +8.79% | 108.4 | +7.05% | Leading | #1 |
| XLRE | Real Estate (breadth 93%) | +0.62% | +13.54% | 106.1 | +0.07% | Leading | #2 |
| XLU | Utilities | -2.52% | +15.29% | 103.6 | -2.56% | Weakening |  |
| XLY | Consumer Discretionary | -2.29% | +12.19% | 104.2 | -2.87% | Weakening |  |
| IGV | Software (breadth 49%) | +6.28% | +2.06% | 104.1 | +4.35% | Leading | #3 |
| XLP | Consumer Staples | -5.67% | +12.83% | 105.9 | -7.23% | Weakening |  |
| XLV | Health Care | -4.26% | +9.53% | 106.8 | -7.28% | Weakening |  |
| XLI | Industrials | +1.07% | +4.07% | 100.0 | +1.63% | Leading |  |
| XLE | Energy | -0.41% | +4.21% | 102.8 | -2.34% | Weakening |  |
| XLF | Financials | -3.94% | +6.92% | 101.4 | -5.05% | Weakening |  |
| XLB | Materials | -5.20% | +4.86% | 99.9 | -5.20% | Lagging |  |
| XBI | Biotech | -4.22% | +2.38% | 100.9 | -6.59% | Weakening |  |
| XLK | Information Technology (breadth 49%) | +4.19% | -10.63% | 94.9 | +6.14% | Improving |  |
| SMH | Semiconductors (breadth 49%) | +3.86% | -21.27% | 85.6 | +9.16% | Improving |  |
| AI_INFRA | AI Infrastructure (breadth 73%) | +14.87% | -5.11% | 98.2 | +17.06% | Improving | #4 |

## ③ Ranked ideas (5)

### 1. EXR — Pullback to value (score 36.0)

Extra Space Storage — pullback to value in Real Estate (sector rank #2), relative strength top 33% of candidates, flow neutral.

- **Entry:** 156.45 (Limit at high-volume node (156.45))
- **Stop:** 151.12 (below anchored VWAP, 3.4% risk)
- **Target:** 179.45 (measured move (value-area width projected))
- **R:R:** 4.32  |  **Free-flow (+1R):** 161.78
- **Risks:**
  - (medium) Trading 5% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.4% below entry (~2.1 ATR), below anchored VWAP.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 2. KIM — Pullback to value (score 25.3)

Kimco Realty — pullback to value in Real Estate (sector rank #2), relative strength top 60% of candidates, flow neutral.

- **Entry:** 25.48 (Limit at POC (25.48))
- **Stop:** 24.55 (below anchored VWAP, 3.7% risk)
- **Target:** 28.74 (measured move (value-area width projected))
- **R:R:** 3.48  |  **Free-flow (+1R):** 26.42
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.7% below entry (~2.7 ATR), below anchored VWAP.

### 3. TXN — Pullback to value (score 14.7)

Texas Instruments — pullback to value in Information Technology (sector rank #3), relative strength top 78% of candidates, flow confirming.

- **Entry:** 291.86 (Limit at POC (291.86))
- **Stop:** 280.56 (below anchored VWAP (widened to 1 ATR), 3.9% risk)
- **Target:** 328.98 (52-week high)
- **R:R:** 3.28  |  **Free-flow (+1R):** 303.16
- **Risks:**
  - (info) Stop sits 3.9% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).

### 4. BXP — Pullback to value (score 8.8)

BXP, Inc. — pullback to value in Real Estate (sector rank #2), relative strength top 89% of candidates, flow confirming.

- **Entry:** 63.2 (Limit at high-volume node (63.20))
- **Stop:** 61.78 (below anchored VWAP (widened to 1 ATR), 2.2% risk)
- **Target:** 66.88 (nearest overhead high-volume node)
- **R:R:** 2.6  |  **Free-flow (+1R):** 64.62
- **Risks:**
  - (info) Stop sits 2.2% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).
  - (info) Reward/risk of 2.6 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

### 5. TEL — Acceptance breakout above value (score 5.7)

TE Connectivity — acceptance breakout above value in Information Technology (sector rank #3), relative strength top 91% of candidates, flow confirming.

- **Entry:** 218.14 (Buy-stop on retest of VAH (217.05 + 0.5%))
- **Stop:** 209.8 (below anchored VWAP, 3.8% risk)
- **Target:** 244.84 (52-week high)
- **R:R:** 3.2  |  **Free-flow (+1R):** 226.48
- **Risks:**
  - (medium) Trading 5% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) Stop sits 3.8% below entry (~1.4 ATR), below anchored VWAP.

## ④ Appendix

**Watch — no valid trade yet:**

- CCI (Real Estate, score 80.0): acceptance breakout but R:R 1.56 below 2.5 floor
- CSCO (Information Technology, score 80.0): acceptance breakout but R:R 1.12 below 2.5 floor
- FOX (Communication Services, score 80.0): acceptance breakout but R:R 0.39 below 2.5 floor
- UDR (Real Estate, score 80.0): pullback to value but R:R 0.57 below 2.5 floor
- FTNT (Information Technology, score 80.0): acceptance breakout but R:R 1.23 below 2.5 floor
- ANET (Information Technology, score 80.0): acceptance breakout but R:R 1.89 below 2.5 floor
- VZ (Communication Services, score 80.0): acceptance breakout but R:R 1.34 below 2.5 floor
- P (Information Technology, score 80.0): acceptance breakout but R:R 1.17 below 2.5 floor
- META (Communication Services, score 80.0): acceptance breakout but R:R 1.23 below 2.5 floor
- MSI (Information Technology, score 79.8): acceptance breakout but R:R 0.36 below 2.5 floor
- CMCSA (Communication Services, score 79.0): acceptance breakout but R:R 1.51 below 2.5 floor
- DOC (Real Estate, score 77.7): pullback to value but R:R 1.0 below 2.5 floor
- SPG (Real Estate, score 72.7): pullback to value but R:R 0.78 below 2.5 floor
- PSA (Real Estate, score 69.2): pullback to value but R:R 1.63 below 2.5 floor
- TDY (Information Technology, score 64.4): pullback to value but R:R 1.08 below 2.5 floor
- AAPL (Information Technology, score 63.7): pullback to value but R:R 0.54 below 2.5 floor
- ROP (Information Technology, score 60.0): pullback to value but R:R 0.59 below 2.5 floor
- IBM (Information Technology, score 60.0): pullback to value but R:R 1.04 below 2.5 floor
- TYL (Information Technology, score 60.0): pullback to value but R:R 0.85 below 2.5 floor
- CRWD (Information Technology, score 60.0): pullback to value but R:R 1.14 below 2.5 floor
- ESS (Real Estate, score 44.2): pullback to value but R:R 0.75 below 2.5 floor
- VTR (Real Estate, score 40.2): no qualifying structure yet
- GEN (Information Technology, score 40.0): pullback to value but R:R 2.09 below 2.5 floor
- CDW (Information Technology, score 40.0): breakout extended (37 sessions above VAH)
- PANW (Information Technology, score 40.0): breakout extended (20 sessions above VAH)
- TKO (Communication Services, score 40.0): breakout extended (20 sessions above VAH)
- AMT (Real Estate, score 40.0): breakout extended (16 sessions above VAH)
- VRSN (Information Technology, score 40.0): breakout extended (24 sessions above VAH)
- SHOP (Information Technology, score 40.0): no qualifying structure yet
- WELL (Real Estate, score 40.0): breakout extended (17 sessions above VAH)
- PLTR (Information Technology, score 40.0): no qualifying structure yet
- HST (Real Estate, score 32.4): no qualifying structure yet
- OKTA (Information Technology, score 20.0): no qualifying structure yet
- OMC (Communication Services, score 19.8): closes above VAH but flow not confirming
- PTC (Information Technology, score 0.0): no qualifying structure yet
- DIS (Communication Services, score 0.0): closes above VAH but flow not confirming
- FOXA (Communication Services, score 0.0): closes above VAH but flow not confirming
- LYV (Communication Services, score 0.0): closes above VAH but flow not confirming
- VMRK (Real Estate, score 0.0): no qualifying structure yet
- HPQ (Information Technology, score 0.0): no qualifying structure yet

**Near-misses (failed exactly one screen filter):**

- ACN (Information Technology): failed “near 52w high”
- SBAC (Real Estate): failed “50DMA > 200DMA”
- NXPI (Information Technology): failed “near 52w high”
- GDDY (Information Technology): failed “near 52w high”
- O (Real Estate): failed “50DMA > 200DMA”
- CTSH (Information Technology): failed “near 52w high”
- EQIX (Real Estate): failed “50DMA > 200DMA”
- MPWR (Information Technology): failed “50DMA > 200DMA”
- INVH (Real Estate): failed “50DMA > 200DMA”
- CPT (Real Estate): failed “50DMA > 200DMA”
- TRI (Information Technology): failed “near 52w high”
- IRM (Real Estate): failed “50DMA > 200DMA”
- PWR (AI Infrastructure): failed “50DMA > 200DMA”
- FFIV (Information Technology): failed “50DMA > 200DMA”
- T (Communication Services): failed “50DMA > 200DMA”
- NTAP (Information Technology): failed “near 52w high”
- APH (Information Technology): failed “63d return beats SPY”
- SWKS (Information Technology): failed “63d return beats SPY”
- ZBRA (Information Technology): failed “63d return beats SPY”

---
*Generated by Ideas Engine. Research tool — not investment advice.*