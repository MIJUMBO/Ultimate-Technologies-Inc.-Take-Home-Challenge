# Ultimate Technologies Take-Home Challenge

Demand analysis, experiment design and rider retention modelling for a ride sharing company. The challenge has three parts and each one maps to a common analyst task: finding patterns in time series data, designing a test that management can trust, and predicting which customers will stay.

All work is in [`ultimate_challenge.ipynb`](ultimate_challenge.ipynb).

---

## Part 1. Login demand patterns

**Question:** when does user demand peak?

- 93,142 login timestamps aggregated into 15 minute intervals
- Duplicate timestamps reviewed and kept, because several users can log in at the same second
- Daily, weekly and hour by weekday heatmap views of demand

**Finding:** demand follows strong daily and weekly cycles. The busiest windows are late night on weekends, from Friday evening into the early hours of Saturday and Sunday, roughly 1 AM to 5 AM. Weekday demand is steadier, with lower overnight activity and moderate rises around midday and evening.

**Recommendation:** plan driver capacity around the predictable weekend surge rather than the weekly average.

## Part 2. Experiment and metrics design

**Scenario:** Gotham and Metropolis are connected by a toll bridge, and drivers tend to stay in one city. City managers propose reimbursing tolls so drivers serve both.

- **Success metric:** cross city driver rate, the share of active drivers who complete trips in both cities in a given week. It measures the behaviour the policy is meant to change, rather than toll spend or bridge crossings.
- **Design:** randomised controlled trial with the driver as the unit of randomisation, three to four weeks of baseline data, a power analysis to size the sample, and stratification by home city, activity level and tenure.
- **Analysis:** two proportion z-test on the cross city driver rate, plus a difference in differences estimate using the baseline period. Results reported as lift, 95% confidence interval, p-value and effect size.
- **Decision rules:** three outcomes are set out in advance. Roll out if the lift is significant and pays for the reimbursement. Stop and look at other barriers if there is no significant change. Try a narrower incentive, such as peak hours only, if the lift is significant but too small to cover the cost.
- **Caveats:** drivers behaving differently because they know they are in a test, outside events such as weather or road closures, and interference between groups, since treatment and control drivers compete in the same cities.

## Part 3. Rider retention model

**Question:** which riders will still be active, so Ultimate can target retention offers?

**Data preparation**
- 50,000 riders, 8 exact duplicate records removed
- Missing driver ratings filled with the median, missing phone type labelled Unknown
- Target defined as a trip in the 30 days before the latest date in the data. 37.6% of riders were retained
- Signup and last trip dates dropped from the features to prevent leakage

**Models** (stratified 80/20 split, class weights for imbalance)

| Model | Accuracy | Precision | Recall | F1 | Test ROC-AUC | 5 fold CV ROC-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.705 | 0.596 | 0.667 | 0.629 | 0.759 | 0.761 |
| Random Forest | 0.757 | 0.680 | 0.670 | 0.675 | 0.825 | 0.823 |
| **XGBoost (selected)** | **0.782** | **0.693** | **0.754** | **0.722** | **0.858** | **0.854** |

The close match between test and cross validation scores suggests the model is not overfitting.

**Drivers of retention (SHAP):** city (riders in King's Landing retain best), share of weekday trips, rating given by the driver, average surge multiplier, phone type, number of trips in the first 30 days, and Ultimate Black membership.

**How Ultimate could use it:** score riders early, send incentives only to those at high risk of churning, focus onboarding on getting more trips in the first 30 days, and refresh the scores through the CRM as new trip data arrives.

---

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost, SHAP, Jupyter

## Author

Michael I. Jumbo · [LinkedIn](https://www.linkedin.com/in/ikechukwu-michael-jumbo-mba-b7340974) · [GitHub](https://github.com/MIJUMBO)
