# Reading Guide — Paper 6

## van den Brink et al. (2022): Digital Biomarkers for Personalized Nutrition: Predicting Meal Moments and Interstitial Glucose with Non-Invasive, Wearable Technologies

**Citation:** Willem J. van den Brink, Tim J. van den Broek, Salvator Palmisano, Suzan Wopereis, and Iris M. de Hoogh. “Digital Biomarkers for Personalized Nutrition: Predicting Meal Moments and Interstitial Glucose with Non-Invasive, Wearable Technologies.” *Nutrients*. 2022;14(21):4465.

- DOI: https://doi.org/10.3390/nu14214465
- Full text: https://www.mdpi.com/2072-6643/14/21/4465
- Published: 24 October 2022
- Study type: Observational pilot study in free-living conditions.

---

## 1. Why this paper matters to our project

This paper is relevant to the broader goal of understanding how everyday lifestyle and physiological patterns relate to glucose. It combines:
- Continuous interstitial glucose monitoring.
- Wrist-worn activity and heart-rate information.
- Sleep tracking.
- Smartphone-based food logging.
- Individual-level glucose modeling and feature explanations.

It differs from our current study because it emphasizes lifestyle/contextual variables and glucose prediction, rather than detailed within-person associations between wearable physiological signal features and CGM.

## 2. Research objectives

The study has two main objectives:

1. Detect eating moments using continuous glucose, activity, and sleep-related information.
2. Predict and explain individual glucose levels using nutrition, activity, and sleep data.

The authors aim to demonstrate a proof of principle for personalized nutrition monitoring in everyday life. They suggest that the identified lifestyle factors could eventually support personalized lifestyle advice.

This is not a clinical validation study of insulin resistance or a metabolic-health index.

## 3. Participants and data collection

- 24 healthy adult volunteers were recruited.
- Participants were aged 20–65.
- They self-monitored in a real-life setting for 14 days.
- The study used an Abbott FreeStyle Libre Pro CGM, sampling interstitial glucose every 15 minutes.
- The first day of CGM data was excluded to allow sensor stabilization.
- A Philips Elan wristband collected raw green-spectrum PPG and accelerometry.
- Proprietary processing generated sleep, energy expenditure, acceleration, and heart-rate measures.
- Participants recorded food intake using a smartphone food diary app with timestamps.
- Participants were blinded to CGM glucose values during the study.

Although 24 participants were recruited, the final analysis required sufficiently long uninterrupted data from all modalities and at least seven days of combined data. Only 11 participants met these criteria for the glucose-prediction analysis.

This reduction from 24 recruited participants to 11 analyzed participants is important when assessing generalizability and selection bias.

## 4. Signals and contextual variables

The wristband provided:
- PPG-derived heart rate.
- Accelerometry/activity.
- Sleep and sleep-stage summaries.
- Energy expenditure.

The app provided:
- Meal timestamps.
- Calories.
- Calories from fat, protein, and carbohydrates.
- Macronutrient fractions.

The study did not use the same broad physiological signal set as Empatica E4 studies such as HR, IBI/PRV, EDA, BVP, and skin temperature. In particular, it is not a direct analysis of EDA or skin-temperature associations with CGM.

## 5. Feature engineering

The authors aligned wearable and contextual variables to the 15-minute CGM sampling interval.

For glucose prediction, features included:
- Meal calories and macronutrient composition.
- Activity and energy expenditure.
- Heart rate.
- Sleep duration and sleep stages.
- Rolling averages or sums over 30, 60, and 90 minutes, and 2, 3, 8, and 24 hours.
- Sleep features from the closest preceding sleep period, up to 28 hours earlier.

The glucose model used 72 engineered features before feature selection.

For meal detection, the authors engineered CGM-derived lag, lead, differences, rolling means and standard deviations, and related glucose trajectory features over periods extending up to 90 minutes. The meal-detection model therefore uses CGM itself as an input; it is not a wearable-only meal detector.

## 6. Modeling and validation

Two separate XGBoost models were developed.

### Meal-detection model
- Inputs: CGM-derived trajectory features, activity, and sleep-related information.
- Output: whether a meal/eating moment occurred.
- Eating moments were represented in 30-minute segments.
- The first four days were used for training, with a subsequent three-day period used for testing.

### Glucose-prediction model
- Inputs: food, activity, and sleep/contextual features.
- Output: individual interstitial glucose values.
- The last three days were held out for testing.
- Subject number was included as a model variable to allow participant-specific effects.
- The authors used recursive feature elimination (RFE) with 10-fold cross-validation to reduce the feature set.
- The smallest feature set within 10% of the best-performing set was selected.
- Hyperparameters were tuned using cross-validation within the training data.

The use of a later chronological test period is a useful aspect of the design. However, the analyzed sample is small, and only 11 participants contributed to the glucose model.

## 7. Main results

### Meal detection
- Training accuracy: 92.3%.
- Test accuracy: 76.8%.
- Test sensitivity: 78.4%.
- Test specificity: 60.3%.

The lower test performance suggests that meal detection was less consistent outside the training period. The authors discuss variability in behavior and food logging as possible explanations.

### Glucose prediction
- Training MAE: 0.32 ± 0.04 mmol/L.
- Test MAE: 0.62 ± 0.15 mmol/L.
- The final selected model contained 17 features from nutrition, activity, sleep, cardiometabolic/contextual variables, and a subject-specific component.

The gap between training and test MAE is important. It indicates that the model's performance decreased on later data and should not be described only by the training result.

### Feature contribution
The authors reported overall contributions from:
- Cardiometabolic factors: 26.7%.
- Subject-specific/unexplained factor: 24.1%.
- Short- and long-term activity: 10.9% and 12.5%.
- Short- and long-term nutrition: 10.7% and 8.7%.
- Sleep: 10.7%.

The authors also used SHAP values to inspect features associated with individual glucose peaks. There was no single feature category that explained all participants' peaks. Some features appeared more often for certain individuals than for others.

## 8. Personalization: what the paper does and does not show

The paper supports the idea that individual glucose patterns may be explained by different combinations of lifestyle factors. It uses a subject-specific model component and examines SHAP contributions for individual glucose peaks.

However, this should not be equated with a formal stability-aware personalized physiological feature-selection framework.

The paper does not establish that:
- Each participant has a stable, unique set of physiological features.
- The same selected features remain important across repeated chronological periods.
- A feature set selected early for a participant improves association reliability in a later period.
- A wearable-only feature set can estimate insulin resistance or a clinical metabolic-health index.

The authors themselves note that feature importance may differ between and within individuals across the study period.

## 9. Limitations and opportunities for our study

### A. Small final analysis sample
Although 24 people were recruited, only 11 met the data completeness and duration criteria for the glucose-prediction analysis.

**Opportunity:** clearly report participant-level data availability and avoid presenting the number of time points as if they were independent participants.

### B. Contextual rather than detailed physiological features
The study focuses on activity, heart rate, sleep, and nutrition. It does not perform a detailed comparison of EDA, BVP, IBI/PRV, skin temperature, and other signal-derived features.

**Opportunity:** investigate which specific physiological signal features are associated with CGM for each participant, including statistical and temporal descriptors extracted from wearable streams.

### C. Feature importance may vary within individuals
The authors explicitly acknowledge that feature influence may vary between and within participants over the study period.

**Opportunity:** this supports the motivation for measuring temporal stability directly. Quantify feature-selection frequency and association-direction consistency across chronological subperiods, rather than reporting only one aggregate importance ranking.

### D. Feature importance is not the same as association
SHAP values explain a fitted model's predictions. They do not directly establish a monotonic association, physiological mechanism, or causal effect.

**Opportunity:** keep the current Spearman analysis conceptually distinct from model-based feature importance. If later adding predictive models, report both association estimates and predictive contribution as different results.

### E. Training-to-test performance drop
The glucose model's MAE increased from 0.32 mmol/L in training to 0.62 mmol/L in testing.

**Opportunity:** assess whether selected features and association patterns reproduce in later chronological data. A later held-out period is more informative than randomly splitting overlapping windows.

### F. Food logging and missingness
The authors note that food logging is burdensome and may be inconsistent. Requiring uninterrupted data from all modalities also reduced the analyzed sample.

**Opportunity:** if our current analysis does not include food logs, make clear that the study isolates physiological-feature/CGM associations and does not attempt to explain all lifestyle-related glucose variation.

### G. No clinical metabolic validation
Participants were healthy volunteers and the paper focused on glucose and lifestyle prediction. It does not validate estimates of HOMA-IR, HOMA-2, HbA1c, lipid profile, or a composite metabolic-health index.

**Opportunity:** treat clinical validation as a separate future phase requiring repeated clinical measurements and a broader population.

## 10. What to pay special attention to while reading

- [ ] Why were only 11 of 24 participants included in the glucose-prediction analysis?
- [ ] What exact features are included in the 72-feature set?
- [ ] How are 30-minute, 60-minute, 90-minute, 2-hour, 3-hour, 8-hour, and 24-hour windows aligned to CGM?
- [ ] Is subject number functioning as a participant-specific intercept or another form of personalization?
- [ ] How is RFE performed, and is it restricted to training data?
- [ ] What explains the increase in MAE from training to testing?
- [ ] How are the SHAP values calculated for individual glucose peaks?
- [ ] What does the authors' statement about within-person feature-importance variation mean for temporal stability?
- [ ] Which limitations are explicitly acknowledged in the Discussion?

## 11. Implications for our current analysis

This paper supports the importance of individual-level glucose dynamics and the relevance of activity and lifestyle context. It also points to a gap between identifying influential features in a fitted model and demonstrating that those features are reproducible over time.

A practical plan for our study remains:

1. Finalize participant-specific Spearman associations for each physiological feature and window duration.
2. Report participant-level estimates and uncertainty.
3. Divide each participant's timeline chronologically into calibration and evaluation periods.
4. Select candidate features using calibration data only.
5. Quantify selection frequency and association-direction consistency across calibration subperiods.
6. Evaluate selected features on later untouched data.
7. Compare universal, ordinary personalized, and stability-aware personalized feature selection.
8. Use block bootstrap or non-overlapping-window sensitivity analyses to address serial dependence.

Our current dataset can support exploratory evidence about short-term within-person associations and reproducibility. It cannot establish long-term metabolic-health trajectories or clinical validity.

## 12. Suggested literature-review wording

“van den Brink et al. (2022) conducted a 14-day free-living observational study combining interstitial glucose monitoring with food logging, activity, and sleep tracking. Their personalized XGBoost models predicted glucose from lifestyle-contextual features, while SHAP analyses illustrated heterogeneity in the factors associated with individual glucose peaks. The study highlights the potential value of personalized contextual monitoring, but does not directly quantify the temporal reproducibility of individual wearable physiological-feature/CGM associations. The present study addresses this complementary question using participant-specific physiological features and chronological evaluation.”

---

## Bottom line

This paper strengthens the rationale for personalized metabolic monitoring and shows that lifestyle-related contributors to glucose patterns can differ across individuals. For our study, its most useful message is that **individual feature importance can vary between and within people**. Our proposed contribution is to measure this reproducibility explicitly and test whether stability-aware personalized feature selection remains useful on later data.
