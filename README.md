# MoonPay pricing on MetaMask

[Read the notebook](./MoonPay_Pricing_Decision.ipynb) · [Open in Colab](https://colab.research.google.com/github/theocwalker/moonpay-metamask-pricing/blob/main/MoonPay_Pricing_Decision.ipynb)

**I’d keep fees unchanged and investigate a small increase where MoonPay has a consistent lead.** A simulated increase of 0.1% of the purchase amount kept all 17 existing price wins in the second pass. The next question is how many buyers would still complete the purchase.

## What held up on the next quote?

I chose each fee using only the first pass. I then applied it to the next quote for the same market, amount, asset, network and payment method. A win means the buyer receives strictly more tokens than any rival offers.

| First-pass group | Pricing rule | Second-pass wins | What happened |
| --- | --- | --- | --- |
| 17 runners-up | Keep current price | 0 | All stayed second. |
| Same 17 | Smallest cut that would have won | 8 | Small changes in rival quotes erased some leads. |
| Same 17 | Add a 2 basis point cushion | 13 | Three cuts exceeded the displayed provider fee and were withheld. |
| 19 leaders with room to raise fees | Current price or 10 basis point increase | 17 under either rule | One loss under both rules and one missing MoonPay offer. |

The table assumes buyers receive the full value of each cut. At 95% pass-through, the buffered rule won just **3 of 17**.

## Is first place worth buying?

For a £2,000 UK card purchase of ETH, an £11.07 cut would have moved MoonPay from fourth to second in the first pass. First place cost £25.73. With £40 starting contribution, 5% completion and a two percentage point gain per position, second place would earn £26,037 per 10,000 eligible customers, compared with £15,697 for first and £20,000 for no change.

On the next pass, £11.07 reached only third. The same assumptions leave just **£251 above the unchanged price**.

With starting contribution set to 2% of the purchase amount, that response curve favoured holding the fee for 62 of 78 cases, improving to a rank below first for 12, and paying for first place for four. These are sensitivity calculations. The quotes contain no customer outcomes or realized margins.

Before changing prices, I’d verify settlement costs, repeat the comparison on other dates, then randomize by customer and measure 30-day contribution per assigned customer, including nonbuyers.

## Data and scope

The 15 December 2026 sample contains 1,211 quotes from 11 brands across 216 cases in Germany, the UK and California. The two passes took about 9½ minutes. A separate follow-up returned 57 quotes for 15 selected cases. Those cases were chosen using both passes, so I excluded them from the main backtest. The grid gives each case equal weight.

## Reproduce the analysis

In Colab, select **Runtime → Run all**. For a local run I used Python 3.13 and [these packages](./requirements.txt).

```bash
python -m pip install -r requirements.txt
python -m jupyterlab MoonPay_Pricing_Decision.ipynb
```

- Leave `RUN = 'snapshot'` and `BQ_UPLOAD = False` to reproduce the saved results offline. The last cell creates `MoonPay_Pricing_Decision_Results.zip` with 12 tables, seven charts and two quote logs.
- Sections 1–3 configure the grid, collect quotes and calculate costs. For a live check use `RUN = 'one'`. For a new grid use `RUN = 'collect'`. Reuse a printed `RESUME_ID` only with its original checkpoint. Set `COLLECT_MIDPOINTS = True` to sample additional amounts separately.
- Section 4 includes the original BigQuery receipt. To create new timestamped tables in Colab, set your project ID and enable `BQ_UPLOAD` in section 1.
- Sections 5–6 cover provider comparisons and pricing decisions. The appendix includes follow-up checks, experiment sizing and exports. The written findings refer to the saved sample.
