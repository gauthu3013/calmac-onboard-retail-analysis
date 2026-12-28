# Why half of CalMac ferry passengers buy nothing onboard

An end-to-end analysis of onboard retail for **Caledonian MacBrayne (CalMac Ferries)**, done as my MSc Business Analytics applied project (University of Glasgow, 2026). The client wanted to know why only about half of passengers buy anything onboard, and what to do about it.

**Tools:** Python (pandas, numpy, statsmodels, scikit-learn, scipy), matplotlib, seaborn, Plotly

**Notebook:** [`notebooks/calmac_onboard_retail_analysis.ipynb`](notebooks/calmac_onboard_retail_analysis.ipynb)

**Presentation:** [`presentation/CalMac_onboard_retail_deck.pdf`](presentation/CalMac_onboard_retail_deck.pdf) (10-slide summary for a non-technical audience)

---

## The question

- 48.5% of passenger journeys end with no onboard purchase.
- CalMac asked: why, does it differ by route or passenger type, and which fixes are worth doing first?
- They also asked directly whether discount messages work.

## The data

- One client workbook with 3 linked tables: **30,000 passenger journeys** (37 columns), **31,073 transaction lines**, and **144 monthly route summaries**.
- Before any analysis, the notebook checks that every transaction links to a journey and that transaction revenue matches passenger spend to the penny (£189,870.39). It stops if either check fails.
- The data is client-owned and is **not included** here. See [`data/README.md`](data/README.md) for its structure.

## Method

1. **Baseline:** purchase rate and spend by route, passenger segment and season
2. **Barriers and basket:** ranked the stated reasons for not buying, used chi-square tests to see if those reasons depend on route, segment or season, and split revenue by product category for each passenger segment
3. **Drivers:** logistic regression (statsmodels) with 45 predictors, re-estimated in scikit-learn as a check, a hold-out and 5-fold cross-validated AUC, plus a separate look at digital screens on the routes where they vary
4. **Behaviour:** group size vs spend per head; Welch t-tests on loyalty and discount messages
5. **Sizing and recommendations:** rough £ sizing from the sample and 8 recommendations ranked by impact and effort

## Key results

| Finding | Number |
|---|---|
| Passengers who bought something | **51.5%** (£6.33 per passenger, £12.29 per buyer) |
| Worst / best route | Largs–Cumbrae **34.8%** / Kennacraig–Port Ellen **59.0%** |
| Top reasons for not buying | Queue too long 19.0%, short sailing 18.4%, price 16.0%, brought own food 15.7% |
| Do reasons depend on route? | **Yes** (chi-square p < 0.001) |
| Do reasons depend on passenger type or season? | **No** (p = 0.97 and p = 0.36) |
| International tourists vs baseline | odds ratio **2.08** |
| Stock problem on the sailing | odds ratio **0.75** |
| Digital screen available | odds ratio **1.25** |
| Discount message seen | **not significant** |
| Spend per head, solo vs group of 8 | **£4.92 vs £0.95** |
| Local-supplier share of spend, tourists vs average | **index 117–121** (islanders: 61) |
| Model predictive power | hold-out AUC **0.64** (5-fold CV 0.63) |

**What this means for the business**

- Fix problems **by route, not by customer type**. Short crossings and long queues drive non-buying more than who the passenger is.
- Discount messaging does not move purchase rates, so it is not where the money is.
- Families buy more often but share one purchase. The opportunity is a bigger basket (bundles), not more buyers.
- Tourists put a bigger share of their spend into local-supplier and CalMac-branded products, while island residents spend 74% on food and drink. That is the case for an island-themed range aimed at tourists.

![Barrier mix by route](images/04_barrier_heatmap.png)

![Significant drivers of purchase](images/07_odds_ratios.png)

## Recommendations

**Quick wins:** expand digital-screen messaging, fix stock availability, family and group bundles, route-specific queue management.

**Longer term:** an onboard-only island collectible range (flagship idea), a retail format for short crossings, loyalty rebuilt around basket size, and no new spending on blanket discounts.

![Local-supplier spend by segment](images/12_local_supplier_index.png)

![Impact vs effort](images/11_impact_effort.png)

## Limitations (read before quoting the numbers)

- **The model explains little of the variation** (pseudo-R² 0.04, hold-out AUC 0.64). It was built to show which levers matter, not to predict who buys. The effects are significant but small, so expected uplift is modest.
- **These are associations, not proven causes.** The screen result in particular comes from observational data. It supports a controlled pilot, not a full rollout.
- **£ sizing is for the 30,000-journey sample only**, not scaled to annual network revenue.
- The **island-resident segment and the islander flag overlap**, so "islander status is not significant" should be read with care: island residents clearly buy less (40.4%).
- The collectible range is backed by tourists' higher share of local and branded spend, but demand for a new exclusive product can only be proven with a pilot.

## Repository structure

```
notebooks/   the full analysis notebook, with outputs
images/      charts exported from the notebook
presentation/ slide deck (PDF)
data/        description of the (unpublished) client dataset
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
# put CalMac_Combined_Dataset.xlsx next to the notebook, then:
jupyter notebook notebooks/calmac_onboard_retail_analysis.ipynb
```

## Author

Gautham Krishna, MSc Business Analytics, University of Glasgow
