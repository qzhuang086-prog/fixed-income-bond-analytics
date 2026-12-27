# Fixed Income Bond Analytics: YTM, Duration & Convexity

## Motivation & Objective
Interest rate sensitivity is a core pillar of fixed-income risk management, yet linear approximations using duration alone break down under large yield swings. This project computes bond pricing, Yield to Maturity (YTM), Macaulay/Modified Duration, and Convexity in Python, visually comparing exact price movements against first- and second-order Taylor approximations.

## Bond Parameters & Key Results
- **Sample Bond**: $1,000 Face Value | 5.0% Annual Coupon (Semi-annual) | 10-Year Maturity | 6.0% YTM
- **Bond Price**: `$[填入實際價錢]`
- **Macaulay Duration**: `[填入]` years
- **Modified Duration**: `[填入]` years
- **Convexity**: `[填入]`

## Tools & Methodology
- **Python**: `numpy`, `pandas`, `scipy.optimize` (`brentq` root-finding for YTM), `matplotlib`
- **Methods**: Discounted cash flow bond pricing, analytical duration/convexity formulas, and yield-curve sensitivity plotting across 1%–12% YTM.

## Limitations & Next Steps
- Assumes a flat yield curve and constant coupon payments without embedded options (e.g., callable/putable bonds).
- Future extensions include key rate duration (KRD) and US Treasury yield curve bootstrapping.
