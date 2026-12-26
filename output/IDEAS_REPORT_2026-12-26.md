# IDEAS REPORT — 2026-12-26

## ① Regime: RISK_ON_TRENDING

SPY in confirmed uptrend and 2/3 macro checks risk-on — full idea generation.

| Signal | Reading | Rule | Verdict |
|---|---|---|---|
| Credit stress (HY OAS) | 3.55% | < 21d MA (3.67) and < p75 of 252d (3.18) | FAIL |
| Yield curve (10y-2y) | +0.19% (positive, flattening) | informational only in v1 | — |
| Volatility (VIX) | 15.7 | < 22 and < 50d MA (21.4) | PASS |
| Financial conditions (NFCI) | -0.44 | < 0.0 (loose) | PASS |
| SPY trend | 740 vs 200DMA 733 | Close > 200DMA, 50DMA > 200DMA, 200DMA slope up over 21d | PASS |
| SPY range check | 63d range 12.8% | ranging if < 8% and no MA alignment | — |

## ② Sector rotation

| ETF | Sector | 21d rel | 63d rel | RS-ratio | RS-mom | Quadrant | Selected |
|---|---|---|---|---|---|---|---|
| XLC | Communication Services (breadth 86%) | +10.05% | +8.55% | 109.2 | +9.14% | Leading | #1 |
| XLRE | Real Estate (breadth 86%) | +1.63% | +13.47% | 105.8 | +1.01% | Leading | #2 |
| XLU | Utilities | -1.83% | +15.21% | 103.4 | -1.95% | Weakening |  |
| XLY | Consumer Discretionary | -1.99% | +11.61% | 104.4 | -2.59% | Weakening |  |
| IGV | Software (breadth 50%) | +6.66% | +2.65% | 104.6 | +4.80% | Leading | #3 |
| XLP | Consumer Staples | -5.47% | +13.29% | 105.4 | -7.10% | Weakening |  |
| XLV | Health Care | -4.68% | +10.46% | 106.7 | -7.77% | Weakening |  |
| XLI | Industrials | +2.01% | +3.60% | 99.7 | +2.50% | Improving |  |
| XLE | Energy | +0.06% | +4.45% | 102.3 | -1.87% | Weakening |  |
| XLF | Financials | -2.95% | +6.42% | 101.4 | -4.18% | Weakening |  |
| XBI | Biotech | -3.12% | +5.08% | 101.9 | -5.71% | Weakening |  |
| XLB | Materials | -3.38% | +4.41% | 99.4 | -3.49% | Lagging |  |
| XLK | Information Technology (breadth 50%) | +3.51% | -10.78% | 94.7 | +5.49% | Improving |  |
| SMH | Semiconductors (breadth 50%) | +2.09% | -22.12% | 84.6 | +7.30% | Improving |  |
| AI_INFRA | AI Infrastructure (breadth 87%) | +14.93% | -5.36% | 98.6 | +17.18% | Improving | #4 |

## ③ Ranked ideas (5)

### 1. EXR — Pullback to value (score 35.2)

Extra Space Storage — pullback to value in Real Estate (sector rank #2), relative strength top 35% of candidates, flow neutral.

- **Entry:** 156.45 (Limit at high-volume node (156.45))
- **Stop:** 151.05 (below anchored VWAP, 3.5% risk)
- **Target:** 179.45 (measured move (value-area width projected))
- **R:R:** 4.26  |  **Free-flow (+1R):** 161.85
- **Risks:**
  - (medium) Trading 5% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.5% below entry (~2.0 ATR), below anchored VWAP.
  - (medium) At 52-week highs: target is a measured-move projection with no overhead volume reference — take partial profits mechanically.

### 2. KIM — Pullback to value (score 25.4)

Kimco Realty — pullback to value in Real Estate (sector rank #2), relative strength top 61% of candidates, flow neutral.

- **Entry:** 25.48 (Limit at POC (25.48))
- **Stop:** 24.55 (below anchored VWAP, 3.7% risk)
- **Target:** 28.74 (measured move (value-area width projected))
- **R:R:** 3.48  |  **Free-flow (+1R):** 26.42
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 3.7% below entry (~2.6 ATR), below anchored VWAP.

### 3. TXN — Pullback to value (score 13.2)

Texas Instruments — pullback to value in Information Technology (sector rank #3), relative strength top 80% of candidates, flow confirming.

- **Entry:** 293.69 (At market (price already inside ±1% of POC))
- **Stop:** 282.11 (below anchored VWAP (widened to 1 ATR), 3.9% risk)
- **Target:** 328.98 (52-week high)
- **R:R:** 3.05  |  **Free-flow (+1R):** 305.27
- **Risks:**
  - (info) Stop sits 3.9% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).

### 4. NTAP — Acceptance breakout above value (score 7.0)

NetApp — acceptance breakout above value in Information Technology (sector rank #3), relative strength top 89% of candidates, flow confirming.

- **Entry:** 200.22 (Buy-stop on retest of VAH (199.22 + 0.5%))
- **Stop:** 188.25 (below anchored VWAP, 6.0% risk)
- **Target:** 239.18 (52-week high)
- **R:R:** 3.26  |  **Free-flow (+1R):** 212.19
- **Risks:**
  - (medium) Trading 10% above anchored VWAP — mildly extended; prefer limit fills over market entries.
  - (info) Stop sits 6.0% below entry (~1.5 ATR), below anchored VWAP.

### 5. BXP — Pullback to value (score 5.6)

BXP, Inc. — pullback to value in Real Estate (sector rank #2), relative strength top 91% of candidates, flow neutral.

- **Entry:** 62.86 (Limit at POC (62.86))
- **Stop:** 61.35 (below anchored VWAP (widened to 1 ATR), 2.4% risk)
- **Target:** 66.88 (nearest overhead high-volume node)
- **R:R:** 2.66  |  **Free-flow (+1R):** 64.37
- **Risks:**
  - (info) No flow confirmation yet (daily close-vs-open volume proxy is flat).
  - (info) Stop sits 2.4% below entry (~1.0 ATR), below anchored VWAP (widened to 1 ATR).
  - (info) Reward/risk of 2.66 is close to the 2.5 floor — any slippage on entry meaningfully degrades the trade.

## ④ Appendix

**Watch — no valid trade yet:**

- CCI (Real Estate, score 80.0): acceptance breakout but R:R 2.03 below 2.5 floor
- CSCO (Information Technology, score 80.0): acceptance breakout but R:R 1.05 below 2.5 floor
- FOX (Communication Services, score 80.0): acceptance breakout but R:R 0.41 below 2.5 floor
- FTNT (Information Technology, score 80.0): acceptance breakout but R:R 1.21 below 2.5 floor
- LYV (Communication Services, score 80.0): acceptance breakout but R:R 1.59 below 2.5 floor
- ANET (Information Technology, score 80.0): acceptance breakout but R:R 1.81 below 2.5 floor
- P (Information Technology, score 80.0): acceptance breakout but R:R 1.17 below 2.5 floor
- META (Communication Services, score 80.0): acceptance breakout but R:R 1.84 below 2.5 floor
- CMCSA (Communication Services, score 78.4): acceptance breakout but R:R 1.63 below 2.5 floor
- DOC (Real Estate, score 77.6): pullback to value but R:R 0.91 below 2.5 floor
- VZ (Communication Services, score 77.4): acceptance breakout but R:R 0.84 below 2.5 floor
- HST (Real Estate, score 75.9): pullback to value but R:R 2.03 below 2.5 floor
- SPG (Real Estate, score 73.5): pullback to value but R:R 0.78 below 2.5 floor
- PSA (Real Estate, score 67.2): pullback to value but R:R 1.22 below 2.5 floor
- TDY (Information Technology, score 63.7): pullback to value but R:R 1.01 below 2.5 floor
- AAPL (Information Technology, score 60.4): pullback to value but R:R 0.82 below 2.5 floor
- IBM (Information Technology, score 60.0): pullback to value but R:R 1.14 below 2.5 floor
- TYL (Information Technology, score 60.0): pullback to value but R:R 0.86 below 2.5 floor
- ESS (Real Estate, score 43.9): pullback to value but R:R 0.74 below 2.5 floor
- CDW (Information Technology, score 40.0): breakout extended (36 sessions above VAH)
- PANW (Information Technology, score 40.0): breakout extended (19 sessions above VAH)
- SHOP (Information Technology, score 40.0): no qualifying structure yet
- TKO (Communication Services, score 40.0): breakout extended (19 sessions above VAH)
- AMT (Real Estate, score 40.0): breakout extended (15 sessions above VAH)
- VRSN (Information Technology, score 40.0): breakout extended (23 sessions above VAH)
- UDR (Real Estate, score 40.0): no qualifying structure yet
- WELL (Real Estate, score 40.0): breakout extended (17 sessions above VAH)
- PLTR (Information Technology, score 40.0): no qualifying structure yet
- VTR (Real Estate, score 40.0): no qualifying structure yet
- MSI (Information Technology, score 38.9): breakout extended (23 sessions above VAH)
- ROP (Information Technology, score 20.0): no qualifying structure yet
- OKTA (Information Technology, score 20.0): no qualifying structure yet
- CRWD (Information Technology, score 20.0): no qualifying structure yet
- TEL (Information Technology, score 20.0): no qualifying structure yet
- OMC (Communication Services, score 19.7): closes above VAH but flow not confirming
- GEN (Information Technology, score 0.0): no qualifying structure yet
- PTC (Information Technology, score 0.0): no qualifying structure yet
- DIS (Communication Services, score 0.0): breakout extended (23 sessions above VAH)
- FOXA (Communication Services, score 0.0): closes above VAH but flow not confirming
- VMRK (Real Estate, score 0.0): no qualifying structure yet
- HPQ (Information Technology, score 0.0): no qualifying structure yet

**Near-misses (failed exactly one screen filter):**

- ACN (Information Technology): failed “near 52w high”
- SBAC (Real Estate): failed “50DMA > 200DMA”
- NXPI (Information Technology): failed “near 52w high”
- O (Real Estate): failed “50DMA > 200DMA”
- GDDY (Information Technology): failed “near 52w high”
- EQIX (Real Estate): failed “50DMA > 200DMA”
- CTSH (Information Technology): failed “near 52w high”
- INVH (Real Estate): failed “50DMA > 200DMA”
- MPWR (Information Technology): failed “50DMA > 200DMA”
- IRM (Real Estate): failed “50DMA > 200DMA”
- TRI (Information Technology): failed “near 52w high”
- PWR (AI Infrastructure): failed “50DMA > 200DMA”
- FFIV (Information Technology): failed “50DMA > 200DMA”
- T (Communication Services): failed “50DMA > 200DMA”
- APH (Information Technology): failed “63d return beats SPY”
- SWKS (Information Technology): failed “63d return beats SPY”

---
*Generated by Ideas Engine. Research tool — not investment advice.*