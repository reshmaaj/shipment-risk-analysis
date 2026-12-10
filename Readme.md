# Supply Chain Disruption Analysis & Prediction

Analysed shipment data to identify supplier, route and transportation risks, explore disruption patterns, and experiment with machine learning-based disruption prediction.

### Business Problem

How can a logistics company identify shipment disruption patterns, evaluate supplier performance, and improve operational risk monitoring?

### Tech Stack

Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Jupyter Notebook

### Analysis & Key Findings

- **Supplier Analysis:** DeltaLogistics recorded the highest disruption rate (27.50%).
- **Route Analysis:** Delhi–New York had the highest observed disruption rate (60%).
- **Transportation Analysis:** Road shipments recorded the highest disruption rate (38.46%).
- **Distance Analysis:** Disrupted shipments had a slightly higher average distance.
- **Sentiment Analysis:** Neutral sentiment recorded the highest disruption rate (23.19%).
- **Time Series:** Explored weekly shipment and disruption trends; limited data prevented reliable forecasting.

### Machine Learning Results

Compared Random Forest and Logistic Regression:

| Metric    | Random Forest | Logistic Regression |
| --------- | ------------: | ------------------: |
| Accuracy  |           80% |               46.7% |
| Precision |           50% |               22.2% |
| Recall    |         33.3% |               66.7% |
| F1-score  |           40% |               33.3% |

Random Forest performed better overall, while Logistic Regression detected more actual disruptions.

### Business Recommendations

- Monitor supplier performance and investigate high-disruption suppliers.
- Review routes with consistently higher disruption rates.
- Investigate transportation-mode differences.
- Develop shipment risk monitoring using additional historical data.
- Improve predictive models with larger datasets.

### Limitations

The dataset contains only 150 shipments and 29 disruptions. Findings are exploratory, and the predictive models are not production-ready.

### Reference

Independent implementation based on the supply chain disruption project concept and dataset from [ARUNAGIRINATHAN-K](https://github.com/ARUNAGIRINATHAN-K/Advanced-Data-Analyst-Projects).
