# MoonPay pricing on MetaMask

[Open the analysis notebook](./MoonPay_Pricing_Decision.ipynb)

Would a lower fee earn enough additional orders to increase MoonPay’s gross profit?

**Keep the current fee while checking margins and eligible traffic.** A 14p reduction on a £30 UK bank transfer for USDT on Ethereum would have beaten the leading price in three quote checks. A 0.02% improvement in the competing quote would have erased that lead in two of them.

At an assumed 50p contribution per order and 10% baseline conversion, the discounted offer needs 13.89% conversion to break even. At 14%, the gain is £4 per 10,000 eligible customers. These figures illustrate a decision threshold. The quote data contain no customer purchases or realized margins.

## What the notebook covers

| Sections | Analysis |
| --- | --- |
| 1–4 | Collect quotes, validate responses and reconcile customer costs with displayed fees. |
| 5–7 | Compare provider coverage, price rankings, missing offers and the effect of rounding. |
| 8–10 | Compare fee policies, size a randomized experiment and evaluate targeted incentives. |
| 11 | Check the BigQuery upload receipt and export the analysis. |

The main sample covers 216 purchase scenarios in Germany, the UK and California on 15 December 2026. Two passes over about 9½ minutes returned 1,211 quotes from 11 brands. A separate follow-up returned 57 quotes across 15 selected scenarios. The short collection window limits conclusions about longer-term pricing.

## Reproduce the results

1. Open the notebook in Jupyter or Google Colab. A local run needs Python 3.10 or newer, pandas, NumPy, Matplotlib, Requests and IPython.
2. Leave `RUN = 'snapshot'` and `BQ_UPLOAD = False`, then choose **Run all**. The notebook includes the saved quote data and runs without a wallet, live requests or Google Cloud access.
3. The last cell writes `MoonPay_Pricing_Decision_Results.zip` with the tables, charts and quote records.

For a separate BigQuery upload, use Colab and supply a project you control in section 11. Enabling the upload creates timestamped tables. The original upload counts and reconciliation checks are included in that section.
