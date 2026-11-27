# Supply Chain Performance & Late Delivery Risk Prediction

An end-to-end analytics project using the DataCo supply chain dataset. It examines sales, profit, regional performance and delivery risk, builds classification models to predict late-delivery risk, and turns the analysis into business recommendations.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost · Joblib · Google Colab

## Business Problem

Late deliveries can affect customer experience and operational performance. This project asks:

> How can historical supply chain data be used to identify delivery risk, improve logistics performance and prioritise operational resources while protecting revenue and profitability?

## Objectives

- Measure sales and profit performance across product categories and regions
- Compare late-delivery risk across shipping modes and regions
- Predict which order-item records carry late-delivery risk
- Recommend practical actions for logistics management

## Dataset

**Source:** [DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS](https://data.mendeley.com/datasets/8gx2fvg2k6/5) by Fabian Constante, Fernando Silva and António Pereira (Mendeley Data).

The analysis uses `DataCoSupplyChainDataset.csv`, with about 180,519 order-item records covering 65,752 unique orders. The file is not included in this repository because of its size.

## Project Workflow

1. **Data inspection:** reviewed structure, data types, summary statistics, missing values and duplicates
2. **Preparation:** converted order and shipping dates to datetime format
3. **Exploratory analysis:** analysed revenue, profit, categories, shipping modes and regions
4. **Feature engineering:** created order month, order day, shipping delay days, profit margin and delivery performance fields (these were not used as model inputs)
5. **Modelling:** built preprocessing and classification pipelines
6. **Evaluation:** compared models, tested probability thresholds and measured feature importance
7. **Recommendations:** translated the analysis into proposed business actions

## Dashboards and Visualisations

### Sales and profit overview

Total revenue was $36,784,735.01 and total profit $3,966,902.97. Fishing led category sales at about $6.9M, followed by Cleats and Camping & Hiking.

![Sales and profit overview]<img width="1510" height="611" alt="download (2)" src="https://github.com/user-attachments/assets/47bb3d98-f93d-4908-88e1-575779827292" />

### Regional performance dashboard

Sales, market share, profit margin, order counts, profit and late-delivery risk by region. Late-delivery risk ranges from 48.8% (Canada) to 58.0% (Central Africa). The "Overall Late Delivery Rate" card shows the share of records flagged by `Late_delivery_risk`.

![Regional performance dashboard]<img width="1807" height="2259" alt="download (3)" src="https://github.com/user-attachments/assets/0e2d6cb8-df72-4de6-b172-5d35cfc7e908" />

### Model comparison

Test-set results using each model's default predictions:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.697 | 0.850 | 0.543 | 0.662 | 0.729 |
| Decision Tree | 0.697 | 0.847 | 0.545 | 0.663 | 0.731 |
| Random Forest | 0.696 | 0.822 | 0.569 | 0.672 | 0.730 |
| XGBoost | 0.696 | 0.837 | 0.553 | 0.666 | 0.730 |

The four models perform very similarly, with no clear overall winner. Flagging every record would give about 0.548 accuracy and precision, 1.000 recall and 0.708 F1-score (estimated from the 54.83% flag rate). The models improve on its accuracy and precision, but not its recall or F1-score. These results are not for the 0.30 threshold.

![Model comparison]<img width="1383" height="684" alt="download (4)" src="https://github.com/user-attachments/assets/469a80cf-6e31-40e3-b502-1df21f32674d" />

### XGBoost feature importance

Permutation importance scored on recall at the default 0.50 threshold. Values are the original score minus the score after shuffling a feature, so **negative values mean recall increased after shuffling**, despite the axis label. Shipping Mode and scheduled shipping days cause the largest changes, which shows that predictions are sensitive to them. This chart should not be read as a standard importance ranking.

![XGBoost feature importance]<img width="998" height="584" alt="download (5)" src="https://github.com/user-attachments/assets/09d47b09-1975-4de4-9433-a62e4dd92630" />

## Key Findings

| Metric | Result |
|---|---|
| Total sales (sum of `Sales`) | About $36.78M |
| Total profit (sum of `Order Profit Per Order`) | About $3.97M |
| Profit as a share of sales | About 10.78% |
| Records flagged with late-delivery risk | 54.83% |

### Late-delivery risk by shipping mode

| Shipping mode | Records flagged |
|---|---|
| First Class | 95.32% |
| Second Class | 76.63% |
| Same Day | 45.74% |
| Standard Class | 38.07% |

First Class and Second Class have much higher risk rates than Standard Class. This is a reason to investigate them. It does not show that the shipping mode itself causes delays.

### Regional performance

- Western Europe generated the most sales, followed by Central America.
- Together they contributed about $11.56M, roughly 31% of total sales.
- Late-delivery risk appears across regions, ranging from 48.8% (Canada) to 58.0% (Central Africa).

## Predictive Modelling

**Target:** `Late_delivery_risk` (1 = late-delivery risk, 0 = no late-delivery risk)

**Input features:**

| Group | Features |
|---|---|
| Shipping | Shipping Mode, Days for shipment (scheduled) |
| Geography | Order Region, Market |
| Product | Category Name, Department Name |
| Order item | Order Item Quantity, Sales, Order Item Discount, Order Item Product Price |

Actual shipping days and delivery status were excluded from the inputs to avoid leaking the outcome into the model.

**Preprocessing**

- Numerical features: median imputation and standard scaling
- Categorical features: most-frequent imputation and one-hot encoding
- Stratified 80/20 train-test split

**Models compared:** Logistic Regression, Decision Tree, Random Forest and XGBoost.

**Metrics:** accuracy, precision, recall, F1-score and ROC-AUC.

### Threshold tuning

For XGBoost, thresholds from 0.30 to 0.60 were tested on a validation set taken from the training data. A threshold of **0.30** was selected to explore catching more late-risk records, with the trade-off that more records may be wrongly flagged. XGBoost was then retrained on the full training set and evaluated on the test set.

### Feature importance

Permutation importance, scored on recall, was used to examine which inputs the XGBoost model relies on. It was calculated using the model's default 0.50 threshold, not the selected 0.30. The results describe predictive relationships, not causes of delay.

The XGBoost model and threshold are saved with Joblib.

## Business Recommendations

These are proposed actions. They have not been implemented or tested.

| Priority | Recommendation | Proposed action |
|---|---|---|
| 1 | Review First and Second Class shipping | Compare promised and actual delivery times and examine processing and dispatch. Review carrier performance if carrier data is available. Do not discontinue either service before finding the cause. |
| 2 | Create a regional delivery scorecard | Track late and on-time rates, delay days, order volume, sales and profit, with a named owner for each region. |
| 3 | Focus reviews on high-value markets | Start with Western Europe and Central America, weighing sales alongside order volume, risk rate, profit and intervention cost. |
| 4 | Set realistic delivery promises | Compare promised delivery windows with historical performance and adjust them where needed. |
| 5 | Weigh cost against benefit | Estimate cost per order, expected reduction in delays and effect on profit before major changes. |
| 6 | Pilot a delivery-risk early warning system | After further model validation, flag higher-risk orders for dispatch checks or proactive customer communication. |

### Suggested rollout

| Phase | Timing | Focus |
|---|---|---|
| Diagnose and validate | Weeks 1–2 | Investigate shipping modes, set baseline KPIs and begin model validation |
| Pilot | Weeks 3–6 | Test interventions, adding risk alerts only if validation supports them |
| Optimise | Weeks 7–10 | Compare results with the baseline and review costs and thresholds |
| Scale | Week 11 onward | Expand successful interventions and monitor performance |

Timings are indicative. Success should be judged using actual late-delivery rates, on-time rates, logistics cost per order and profit margin. The dataset's risk flag should not be the only measure.

## Limitations and Future Improvements

- **Order-level splitting:** the data is split by row, so items from one order can appear in both training and test sets. A grouped split on `Order Id` should be used, including for validation.
- **ROC-AUC after tuning:** the final calculation uses class predictions. It should use predicted probabilities, so that final ROC-AUC value should not be relied on.
- **Baselines:** the models still need to be compared with simple benchmarks, such as flagging every record or using shipping mode alone.
- **Threshold choice:** 0.30 was the lowest value tested. It should be justified using false-alert rates, team capacity and the costs of missed and false alerts.
- **Model selection:** XGBoost was carried forward for tuning, while the first standalone confusion matrix used Random Forest. Final selection should follow a documented rule based on validation or cross-validation.
- **Feature importance:** shipping mode and scheduled days are related, and shuffling one alone may create unrealistic combinations. This is a possible reason for the negative values. Importance should be rechecked using ROC-AUC, shuffling the two features together.
- **Target definition:** the model predicts the dataset's risk label. Its relationship to actual delivery timing should be checked.
- **Business impact:** no savings, retention gains or delay reductions have been measured.

## How to Run

1. Clone or download this repository.
2. Download `DataCoSupplyChainDataset.csv` from the source above and place it in the project folder.
3. Install the libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib
```

4. Run the script:

```bash
python dataco.py
```

The script was exported from Google Colab. To see tables that are displayed without `print()`, run the code in Colab or Jupyter, split into cells.

Running it saves two files:

- `xgboost_late_delivery_model.pkl`
- `late_delivery_threshold.pkl`

## Author

**Levi Sadoh**
