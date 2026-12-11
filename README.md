# Night vs Day: when do US stocks make their money?

A team project for the Oxford Alpha Fund Quant Bootcamp (October–November 2026).

Over 2015–2025, two-thirds of the S&P 500 ETF's gain came overnight, while the market was closed. We tested three theories for why, using four trade ideas backtested on CRSP data for 4,600+ US stocks, after real trading costs.

**In one line:** the night pays most where liquidity is thin, and only whoever provides that liquidity keeps it.

## The fact

- SPY returned 13.5% a year over 2015–2025. Held only overnight, it made 8.6% a year; held only during the day, 4.4%.
- That puts 66% of SPY's gain overnight (60% without dividends), and 79% for the average S&P 500 stock.
- The average small cap gained about 30% a year overnight and lost about 16% a year during the day, before costs.
- For SPY alone the night–day gap isn't statistically significant (Newey-West t = 0.75): eleven years of daily returns are too noisy to rule out luck.

## Three theories, each with a testable prediction

| | Theory | Mechanism | Prediction |
|---|---|---|---|
| 1 | Forced selling at the close | After a fall, margin calls, risk limits and leveraged ETFs force selling into the close. Buyers take it only at a discount, so the close is pushed too low and rebounds by the open. | The night after a sell-off pays most, more after market-wide falls and in hard-to-trade stocks |
| 2 | Who trades when | Retail investors buy attention-grabbing stocks at the open; institutions trade through the day, often against them: a tug of war. | Recent overnight winners keep winning at night and give it back during the day |
| 3 | Thin liquidity overnight | For 17.5 hours a position can't be sold in size, so holders want to be paid for that risk. | A night premium for the whole market, bigger in small caps and in stocks with wide spreads |

## Results

Each experiment buys at the close and sells at the next open. The edge is the extra return per stock-night over an ordinary night (every stock in the universe, held every night), before costs, for 2015–2020 / 2021–2025. Returns after costs are for 2015–2025, measured against cash.

| Experiment | Edge before costs | Cost per trade | A year after costs | Verdict |
|---|---|---|---|---|
| 1. S&P 500 stocks after a sell-off | −3.3 / +5.0 bps (t = −1.1 / 1.7) | ≈ 2.6 bps | −2.6% | No edge |
| 2. S&P 500 past overnight winners (top fifth) | +1.4 / +1.0 bps (t = 1.5 / 1.3) | 2.7 bps | +2.5% | Edge smaller than the spread |
| 3. Small-cap past overnight winners (top fifth) | +16.2 / +12.3 bps (t = 22.0, whole period) | 76 bps | about −73% | Real edge, dwarfed by the spread |
| 4. Small-cap sell-offs, bought at the midquote | +25.3 / +26.7 bps (t = 8.8 / 6.6) | 12–80 bps to sell | −21.2% | Loses: it pays for liquidity |
| 4. Small-cap sell-offs, bought at the closing price | +45.0 / +38.4 bps (t = 15.4 / 9.3) | 12–80 bps to sell | +16.0% (Sharpe 0.91) | Pays, but small |

A sell-off is a fall of at least twice the stock's usual daily move (2 standard deviations, open to close). Small caps are US companies ranked 2,001–3,000 by market value.

**What it says about the theories**

- **Theory 1, forced selling:** only where liquidity is thin. Small caps beat an ordinary night by about 25 bps after a sell-off (t = 8.8), while the S&P 500 shows no edge. A big fall in a large stock is usually news, and news doesn't bounce back.
- **Theory 2, who trades when:** partly. In the S&P 500 the top fifth gains 1.2 bps at night and gives back 1.6 bps the next day, which is too small to trade. In small caps the give-back is 12–14 bps, but the price bouncing between bid and ask would produce the same pattern, so we don't count it as proof.
- **Theory 3, thin liquidity:** supported. The rebound grows with the cost of trading, from +26 to +82 bps a night between the cheapest and the dearest third of small caps.
- **Can it pay?** Only for the liquidity provider. Buying small caps in the closing auction after a sell-off and selling at the open less half the spread made +16% a year after costs (+19.9% in 2015–2020, +11.7% in 2021–2025). Paying the spread to get in loses money. It doesn't scale: with positions capped at 1% of daily volume it makes +12% a year on $100k, +5% on $1m and about 0% on $10m, and traded a day late it loses 37% a year.

## Method

- **Data:** CRSP via WRDS, daily, January 2015 to December 2025: SPY and 4,688 US stocks. Prices include dividends, splits and spin-offs. The closing bid and ask give trading costs, and the risk-free rate comes from Kenneth French's data library.
- **Universes, re-picked at every month-end with no hindsight:** S&P 500 members from CRSP's membership list, and small caps ranked 2,001–3,000 by market value with a price of at least $1, a stand-in for the bottom half of the Russell 2000. Companies that are later delisted stay in until they disappear.
- **Portfolios:** bought at the close and sold at the next open, in cash during the day. Equal weights, at most 10% in one stock.
- **Costs:** each stock's median closing spread over the previous 20 days, plus borrowing fees for shorts (0.4% a year for the S&P 500, 3% for small caps, with 10% as a check). Experiment 4 is costed nine ways: three prices at the close times three at the open.
- **Checks:** rules fixed on 2015–2020 and confirmed on 2021–2025; t-statistics on nightly returns; trades placed a day late; the 3:50pm deadline for closing-auction orders; positions capped at 1% of daily volume; a data-quality report on coverage, suspicious opening prices and overnight moves above 40%.

**Limits.** Daily data can't show whether orders would really fill at the closing or opening price, or how far our own trades would move prices. CRSP has closing quotes only, so the spread at the open is estimated, and small-cap opening prices are often not tradeable in size. CRSP can't say whether a stock could be borrowed, so small-cap short results are a best case.

**Next steps:** intraday data to check auction fills, retail order flow to test theory 2 directly, and a small live test.

## Running the notebook

1. Install the packages: `pip install -r requirements.txt`. The notebook was written for Google Colab and also runs locally.
2. You need a WRDS account with CRSP access. CRSP is licensed, so no data is included here. The first run downloads it (several thousand stocks for eleven years, so it takes a while) and saves it in `data/`.
3. Run the cells in order. Sections 0–2 load and check the data, section 3 holds the shared backtest and evaluation code, sections 4–7 are the four experiments, and section 8 saves every table to `night_vs_day_tables.xlsx` and the charts to `charts/`.

## Team

Isaiah, Helen, Kairi, Bruno and Ivan.

My part: I proposed the project, framed the three theories, helped code trade ideas, and presented the theory and the conclusions.

## Key papers

- Cliff, Cooper & Gulen (2008), *Return differences between trading and non-trading hours: like night and day*
- Lou, Polk & Skouras (2019), *A tug of war: overnight versus intraday expected returns*
- Brunnermeier & Pedersen (2009), *Market liquidity and funding liquidity*
- Grossman & Miller (1988), *Liquidity and market structure*
- Nagel (2012), *Evaporating liquidity*
- Berkman, Koch, Tuttle & Zhang (2012), *Paying attention: overnight returns and the hidden cost of buying at the open*
- Amihud (2002), *Illiquidity and stock returns*
- Hendershott, Livdan & Rösch (2020), *Asset pricing: a tale of night and day*
