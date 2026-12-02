# RFM Segmentation

Scoring customers on recency, frequency and monetary value, and mapping the
scores to named segments a marketing team can act on.

**Data.** Online Retail II (UCI).

**Approach.** Recency, frequency and monetary value calculated per customer,
each cut into quintiles and scored 1 to 5, with frequency ranked first to break
ties. The recency and frequency scores are combined into an RFM score and
mapped to segments: champions, loyal customers, potential loyalists, at risk,
hibernating and the rest.

**Note.** This is the rule based half of the work in
[customer-segmentation](https://github.com/yelizsari/customer-segmentation),
which takes the same dataset further and compares these segments with k-means
clustering.

**Run it.** Put `online_retail_II.xlsx` in `data/` and open
`rfm_segmentation.ipynb`. Requires pandas.
