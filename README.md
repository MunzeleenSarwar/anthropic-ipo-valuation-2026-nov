# Anthropic IPO: V1 valuation and scorecard

Pre-IPO valuation of Anthropic, PBC, built 3 Nov 2026 from its S-1 filings, with a scorecard updated 27 Nov 2026 that records the final IPO terms and the first week of trading. V1 is closed. V2 waits until the first post-IPO earnings.

## What V1 said

Two DCF bases, kept separate in every table and verdict. Never mix them.

- Prudent chat case: fair value **$55.36 a share** (equity $938bn). Free cash flow margin capped at 20%, discount rate 11.5%. Buy at or below about $57.
- Page interactive DCF base: fair value **$78.32 a share** (equity $1,327bn, enterprise value $1,195bn). Bear $27.80, bull $257.31. Buy at $70 or below.
- V1 call: do not buy at the reported $1.5tn to $2.0tn IPO discussion range ($88.56 to $118.09 a share).

## Final IPO terms

From the final prospectus, Form 424B4, dated 18 Nov 2026, filed 19 Nov 2026 (SEC EDGAR, CIK 2130357, accession 0001628280-26-074944).

- Final offer price: **$83.00 a share**, above the filed $70.00 to $78.00 range. Pricing Wed 18 Nov 2026. First trading Thu 19 Nov 2026, Nasdaq Global Select Market, ticker ANT.
- Shares sold: **980,000,000 Class A** in total. Anthropic sold 956,351,354. Selling stockholders (the 7 co-founders) sold 23,648,646. Underwriters' option: up to 147,000,000 more Class A shares from Anthropic at $83.00.
- Gross proceeds: **$81.34bn**. Underwriting discount $0.56122 a share. Proceeds before expenses to Anthropic: **$78,840,438,875** ($82.43878 a share). Proceeds before expenses to selling stockholders: $1,949,565,525.
- Concurrent Class N private placement: **$26.0bn** at $83.00 (313,253,007 shares). Google $10bn, NVIDIA $10bn, AMD $2.5bn, Broadcom $1bn, Micron $1bn, Microsoft $1bn, TSMC $0.5bn.
- Net proceeds to Anthropic, including the placement: **about $104.8bn** (filing estimate, after underwriting discounts and estimated offering expenses). About **$117.0bn** if the underwriters' option is exercised in full.
- Shares outstanding after the offering and the placement: Class A 7,583,103,996, Class N 5,636,538,278, total 13,219,642,274, plus 1 Class T share and 1 Class F share (no economic rights), for a filing headline total of 13,219,642,276.
- Market value at $83: **about $1.10tn** on outstanding shares; **about $1.41tn** on the V1 fully diluted basis (16,936,819,200 shares). Both sit below the reported $1.5tn to $2.0tn discussion range.
- Pro forma cash and short-term investments: about $232.4bn (build: $131.8bn at 30 Sep 2026, plus $104.840bn proceeds before other offering expenses, less about $4.3bn RSU tax withholding). Approximate.
- Commitments in the 424B4: aggregate about $900.9bn, about $451.6bn before 31 Dec 2030, about $70.7bn due in the 12 months after 30 Sep 2026.
- 9M 2026: revenue $33,242M, adjusted operating income about $4.08bn (12% margin), operating cash flow $6,569M, run-rate revenue about $81bn at 31 Oct 2026.

## Verdict: the final price was a buy on neither base

- At $83: $27.64 above the prudent case (49.9% above), $4.68 above the page base (6.0% above).
- First trade, 19 Nov: $111.50. First-day close, 19 Nov: $97.17, up $14.17 (17.1%) on the offer.
- No close in the first week was a buy on either base. The 24 Nov intraday low of $75.61 was the only traded price below the page base, and it was intraday only. The 24 Nov close of $81.91 was the first close below the $83 offer.

## First-week trading

| Date | Close | Change vs $83 |
| --- | --- | --- |
| Thu 19 Nov 2026 | $97.17 | +$14.17 (+17.1%) |
| Fri 20 Nov 2026 | $88.91 | +$5.91 (+7.1%) |
| Mon 23 Nov 2026 | $87.64 | +$4.64 (+5.6%) |
| Tue 24 Nov 2026 | $81.91 | -$1.09 (-1.3%) |
| Wed 25 Nov 2026 | $82.79 | -$0.21 (-0.3%) |
| Thu 26 Nov 2026 | Thanksgiving, market closed |  |
| Fri 27 Nov 2026 | $91.88 intraday, 15:08 EST (not a close) | +$8.88 (+10.7%) |

Full open, high, low, volume and market value figures are in `V1-Scorecard-Final-Price.md` and in the Scorecard sheet of the workbook. The $96.98 figure for the 19 Nov close in one secondary piece is wrong. Do not use it.

## Files

- `Anthropic_IPO_DCF.xlsx`: the page interactive DCF model (DCF and Scenarios sheets, unchanged from 3 Nov 2026), plus a Scorecard sheet added 27 Nov 2026 with live formulas for the final terms, valuation and first-week trading, and a Notes sheet with a closing update.
- `V1-Scorecard-Final-Price.md`: the full scorecard. Final terms from the 424B4, verdicts against each DCF base separately, the first-week trading table, and sources.
- `README.md`: this file.

The separate credit-risk model for Anthropic lives in `../anthropic-credit-risk/`. It is a different project and is not part of this folder.

## Limits

- This project does not claim V1 success. Success is only judged after the final price, first trading and first earnings are checked against both DCF bases separately. First earnings are still to come.
- V2 is a post-IPO follow-up, built after the first post-IPO earnings. It will score V1 against the actual outcome and rebuild the credit model with a traded price.
- The DCF uses forecast revenue and margins. The filing gives no forecast or 2027 guidance. This is a valuation model, not investment advice.

## Sources

- Anthropic, PBC, Form 424B4 (final prospectus), dated 18 Nov 2026, filed 19 Nov 2026, accession 0001628280-26-074944: https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm
- Anthropic, PBC, Form S-1 (26 Oct 2026) and S-1/A Amendments No. 1 (2 Nov 2026) and No. 2 (10 Nov 2026)
- Anthropic, PBC, Form FWP (IPO website factsheet and founders' letter), filed 12 Nov 2026, accession 0001628280-26-072949
- First-week trading: Finnhub quote data and Morningstar, checked 27 Nov 2026
