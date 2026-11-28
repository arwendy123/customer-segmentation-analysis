# Customer Segmentation for Marketing Strategy

Groups 2,212 retail customers into three segments using their income, family, spending and shopping habits, then checks what each segment buys, where, and how it responds to marketing campaigns.

## Executive Summary

- **Three segments, from the highest to the lowest spend.** Three groups were chosen because two different clustering methods agree most at three groups (0.598) and it is the most stable choice (0.645 average agreement on random samples).
- **Segment A, affluent and child-free (20.4% of customers, 45.9% of spend).** Income of $78K, almost no children, $1,367 of spend per customer. They prefer the catalog and spend more on meat. They respond the most: **28.6% accepted the last campaign, against 15.1% on average.**
- **Segment B, established families (39.8% of customers, 47.0% of spend).** Middle income, about one child, $716 of spend, the most wine-focused and the biggest users of deals.
- **Segment C, budget shoppers (39.8% of customers, 7.1% of spend).** Low income ($34K), $108 of spend, mostly store purchases, and the lowest response (8.6%). They visit the website the most.
- **A and B are 60.2% of the customers but 92.9% of the spend,** so they should get most of the marketing effort, with different offers for each.
- **A caution:** the segments are not sharply separated (silhouette score 0.19). They are a practical way to divide a continuum of customers, and the edges overlap.

## Terms

- **Segment (cluster):** a group of customers who look alike on the chosen features.
- **k:** the number of segments.
- **Silhouette score:** how well separated the groups are, from -1 to 1. Above 0.5 is a clear structure, below 0.25 means the groups overlap a lot.
- **Agreement score (adjusted Rand index):** how similar two groupings are. 1 means identical, about 0 means unrelated. It is used to compare two methods, and to compare a grouping with the same grouping on a sample.
- **PCA:** a way to squeeze many features into two axes so the groups can be drawn on a flat chart. It is only used for the picture here.

## Business Questions

| Question | Short answer |
|---|---|
| How many customer segments are there? | Three practical segments, but with overlapping edges |
| Which customers are the most valuable? | Segment A: 20% of customers, 46% of spend, $1,367 each |
| Where does most of the spend come from? | Segments A and B: 60% of customers, 93% of spend |
| Who responds to campaigns? | Segment A (28.6%), then B (14.5%) and C (8.6%) |
| What should each segment get? | Premium catalog offers for A, family and wine deals for B, cheap digital offers for C |

## Dataset

- **File:** `data/marketing_campaign.csv` (tab-separated), 2,240 customers and 29 columns: birth year, education, marital status, income, children at home, join date, recency, spend on six product categories, purchases by channel, campaign acceptance and complaints.
- **After cleaning:** 2,212 customers, no missing values. `Age` is estimated as 2014 (the latest year in the data) minus the birth year, so it is an approximation.
- **Features used for the clustering (9):** `Age`, `Income`, `Children`, `Tenure_Years`, `Recency`, `TotalSpend`, `TotalPurchases`, `NumDealsPurchases`, `NumWebVisitsMonth`. `TotalSpend` and `NumDealsPurchases` are log-transformed because they are very skewed, then everything is standardized.
- **Not used for the clustering:** education, marital status, product mix, channels, campaign response and complaints. They are used afterwards to describe the segments, so differences in them are real findings and not a repeat of how the groups were built.

## Tools

Python, Pandas, NumPy, scikit-learn (agglomerative clustering, KMeans, PCA), Matplotlib, Seaborn, Jupyter Notebook

## Key Insights

### How many segments

![Choosing k](images/choose_k.png)

The silhouette score is low for every number of groups (0.206 for two, 0.194 for three, 0.150 for four), so the customers form a continuum and not clearly separate types. Three groups were chosen: the score is almost the same as for two, the two methods agree most at three (0.598 vs 0.387 for two), and three groups are the most stable when 20% of the customers are left out (0.645 on average, against 0.623 for two, which dropped to 0.036 in one sample, and 0.537 for four).

![Segments on two components](images/segments_pca.png)

On the picture, A (right) and C (lower left) are far apart and B sits above and between them, touching both. This is a gradual change from big to small spenders, cut into three practical groups.

### Who they are

![Segment value](images/segment_value.png)

| | Segment A | Segment B | Segment C |
|---|---|---|---|
| Name | Affluent, child-free | Established families | Budget shoppers |
| Customers | 451 (20.4%) | 881 (39.8%) | 880 (39.8%) |
| Average spend | $1,367 | $716 | $108 |
| Share of total spend | 45.9% | 47.0% | 7.1% |
| Income | $78.1K | $56.8K | $33.7K |
| Children | 0.0 (98% have none) | 1.3 | 1.1 |
| Age | 45.7 | 47.6 | 42.3 |
| Years as a customer | 0.9 | 1.2 | 0.8 |
| Purchases | 18.8 | 16.1 | 5.9 |
| Deal purchases | 1.0 | 3.6 | 1.8 |
| Website visits per month | 2.2 | 5.8 | 6.4 |

![Segment profile](images/segment_profile.png)

Recency is the same in all three segments (48 to 51 days since the last purchase), so it does not tell them apart.

### What they buy and where

![Product and channel mix](images/segment_mix.png)

- Wine is the biggest product category in every segment. Segment B is the most wine-focused (57.7% of its spend), Segment A spends much more on meat (34.6% vs 21.2% and 23.3%), and Segment C puts a bigger share into gold products (14.7% vs 5.4% and 7.9%).
- Segment A is the catalog segment (31.2% of its purchases, against 19.5% for B and 9.7% for C). Segment C buys mostly in the store (55.3%).
- Education and marital status say little: the shares are almost the same in all segments. The number of children is the real difference, and it is already a clustering feature.

### Campaign response

![Campaign response](images/segment_response.png)

| | Accepted the last campaign | Accepted an earlier one | Share of all responders |
|---|---|---|---|
| Segment A | 28.6% | 43.7% | 38.7% |
| Segment B | 14.5% | 20.3% | 38.4% |
| Segment C | 8.6% | 9.3% | 22.8% |

Overall, 15.1% accepted the last campaign (333 customers). Segment A gives 38.7% of the responders from only 20.4% of the customers. Complaints are about 1% in every segment.

## Data Quality and Cleaning

| Step | Result |
|---|---|
| Missing `Income` | 24 customers removed (1.07%) |
| Implausible birth years | 3 customers removed |
| Income of 666,666 (likely a data-entry error) | 1 customer removed |
| Rare marital status labels (Alone, Absurd, YOLO), 7 customers in total | merged into `Other` |
| `ID`, `Z_CostContact`, `Z_Revenue` | removed (an identifier and two constant columns) |
| Repeated identical rows | 182 repeated rows kept (different customers can have the same profile) |
| Extreme values after scaling | 24 customers reviewed and kept (no evidence of errors) |
| Final dataset | 2,212 customers, no missing values |

## Recommendations

1. **Protect and grow Segment A.** Premium wine and meat offers through the catalog and direct mail. They rarely use deals or the website, so discounts are not needed. Loyalty benefits or early access fit them better.
2. **Grow the basket of Segment B.** The biggest total spend. Family bundles, wine promotions and deal-based campaigns fit their habits. Response is average, so test offers on a small group first.
3. **Keep the cost low for Segment C.** Low spend, mostly store purchases and the lowest response. Use email and the website rather than mailings, and measure the response before spending more.
4. **Put most of the budget on A and B,** which are 92.9% of the spend.

These actions are ideas to test, not proven effects.

## Limitations

- The groups are not sharply separated (silhouette 0.19), so customers near the edges could belong to the neighboring segment.
- The result depends somewhat on the method: Ward and KMeans agree on about 60% of the structure at three groups.
- Spend is not profit. There is no cost or margin data.
- One snapshot and a few campaigns. Segments may change over time and should be checked again with new data.
- Segment descriptions use averages. Not every customer looks like its segment average.

**Next step:** test the actions on small groups (for example a catalog offer for Segment A and a web offer for Segment C) and compare the response with a group that gets no offer.

## Repository Structure

```
├── data/
│   └── marketing_campaign.csv
├── notebooks/
│   └── customer_segmentation.ipynb
├── images/
├── requirements.txt
└── README.md
```

## How to Run

1. Install the packages: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook notebooks/customer_segmentation.ipynb`
3. Click Kernel, then Restart & Run All. The notebook reads `../data/marketing_campaign.csv` and saves the charts to `../images/`.

The outputs are already saved in the notebook, so it can be read on GitHub without running it.
