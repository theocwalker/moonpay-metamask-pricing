# MoonPay pricing on MetaMask

[Read the notebook](./MoonPay_Pricing_Decision.ipynb) · [Open in Colab](https://colab.research.google.com/github/theocwalker/moonpay-metamask-pricing/blob/main/MoonPay_Pricing_Decision.ipynb)

**I’d keep fees unchanged while checking settlement margins.** Take two UK bank transfers for USDT on Ethereum. At £30, a 14p fee cut would have beaten Revolut in three quote checks. At £200, MoonPay already led twice and could have charged 20p more without losing first place in either check.

The commercial question is how much demand would change. At an assumed 50p contribution on the £30 order, the cut needs **38.9% more completions** to break even. Moving from 10% to 14% conversion would add just £4 per 10,000 eligible customers. The quotes contain no customer outcomes or realized margins.

## What I would investigate

| Finding | Next step |
| --- | --- |
| MoonPay appeared in 324 of 432 requests. Half of the 108 absences were at 30,000 local units. | Check transaction limits and provider errors. |
| MoonPay won 55 of 218 competitive appearances. On lists without reported errors, all 48 wins had negative estimated spreads. | Reconcile the reference rates against actual execution and settlement costs. |
| A simulated 10 bp fee increase kept first place in both passes for 17 of 23 repeat winners. | Recheck those leads on other days before testing higher fees. |
| Accounting for token precision raised three-check wins from 3 to 10 across 14 complete cases. | Confirm payout rounding and test a cut only where the margin supports it. |

I would run separate randomized tests for the two UK amounts. Measure 30-day gross profit per assigned customer, including nonbuyers, and track refunds, fraud and retention.

## Reading the notebook

- **Sections 1–5** cover collection, validation, provider comparisons and estimated spreads.
- **Sections 6–8** compare discounts, fee increases and their break-even points.
- **Sections 9–11** cover experiment design, targeted incentives and next steps.
- **The appendix** contains the BigQuery checks and exports.

The main sample includes 1,211 quotes from 11 brands across 216 purchase scenarios in Germany, the UK and California on 15 December 2026. Two passes took about 9½ minutes. A separate follow-up returned 57 quotes for 15 selected cases. The grid gives each scenario equal weight. Actual traffic and longer-term price stability remain unknown.

## Reproduce the results

In Colab, select **Runtime → Run all**. For a local run, I used Python 3.13 and the packages in [requirements.txt](./requirements.txt).

```bash
python -m pip install -r requirements.txt
python -m jupyterlab MoonPay_Pricing_Decision.ipynb
```

Leave `RUN = 'snapshot'` and `BQ_UPLOAD = False` to use the embedded quotes without live API calls or cloud writes. The last cell creates `MoonPay_Pricing_Decision_Results.zip` with 54 tables, eight figures and two quote files.

For a new BigQuery upload, use Colab, enter your own project ID in the appendix and enable the upload. Each run creates timestamped tables.
