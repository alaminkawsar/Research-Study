# Reading Guide — Paper 7

## Karunarathna & Liang (2025): Development of Non-Invasive Continuous Glucose Prediction Models Using Multi-Modal Wearable Sensors in Free-Living Conditions

**Citation:** Thilini S. Karunarathna and Zilu Liang. “Development of Non-Invasive Continuous Glucose Prediction Models Using Multi-Modal Wearable Sensors in Free-Living Conditions.” *Sensors*. 2025;25(10):3207.

- DOI: https://doi.org/10.3390/s25103207
- Full text: https://www.mdpi.com/1424-8220/25/10/3207
- Published: 20 May 2025
- Dataset: BIG IDEAs Lab Glycemic Variability and Wearable Device Data, version 1.1.2.

---

## 1. Why this paper is especially important

This is a very close methodological neighbor to our work. It uses the same 16-participant BIG IDEAs Lab dataset, Dexcom G6 CGM, and Empatica E4 wearable streams.

The paper:
- Extracts physiological, behavioral, circadian, and demographic features.
- Constructs a large feature set (236 features).
- Includes detailed HR, skin-temperature, EDA, BVP-derived HRV, and acceleration features.
- Selects the top 30 features using random-forest importance.
- Predicts CGM values using several machine-learning regressors.

This means our study cannot claim novelty simply from extracting a broad set of wearable physiological features from this dataset, comparing feature importance, or predicting CGM from those features.

**Our potential distinction remains narrower:** within-participant association patterns and their temporal reproducibility, with personalized feature selection evaluated on later chronological data.

## 2. Research objective

The authors aim to predict CGM glucose values in free-living conditions using passively collected wearable and demographic data, without requiring manual food, activity, or sleep logs.

Their aim is a wearable-based glucose-prediction model, not a clinical diagnosis of insulin resistance or a validated metabolic-health index.

## 3. Dataset and participants

- 16 participants, aged 35–65.
- Participants had high-normal HbA1c (5.2–5.6%) or prediabetes-range HbA1c (5.7–6.4%).
- Data were collected over 8–10 days.
- Participants received a standardized breakfast every other day.
- CGM: Dexcom G6, nominal five-minute sampling.
- Wearable: Empatica E4.
- Approximately 26,000 CGM measurements were used.
- Dataset version cited by the paper: BIG IDEAs Lab version 1.1.2.

The E4 signals were:
- BVP, 64 Hz.
- HR, 1 Hz.
- EDA, 4 Hz.
- Skin temperature, 4 Hz.
- Tri-axial acceleration, 32 Hz.

The authors computed acceleration magnitude from the three axes.

## 4. Preprocessing and temporal alignment

The authors:
1. Loaded CGM and E4 streams with timestamps.
2. Removed missing timestamps and retained the first occurrence of duplicate timestamps.
3. Filtered BVP, EDA, and acceleration.
4. Removed values outside predefined physiologically plausible ranges.
5. Synchronized signals to CGM timestamps.
6. Segmented each wearable signal into a five-minute epoch immediately preceding each CGM reading.
7. Discarded epochs with more than 50% missing values in at least one signal.
8. Imputed remaining signal-level missing values using the epoch mean or median depending on skewness.

This is important for comparison with our analysis: their basic physiological feature epoch is five minutes, whereas we have been comparing longer windows such as 15, 20, and 30 minutes.

The five-minute epoch is not equivalent to our preceding 15–30-minute feature window.

## 5. Feature engineering

The authors constructed 236 features in four categories.

### A. Physiological features

**HR and skin temperature (sTemp):**
- 31 time-domain features.
- 14 frequency-domain features.
- 42 nonlinear features.
- The 87 data-driven features were calculated for both HR and sTemp.

Nonlinear feature families included:
- Recurrence quantification analysis.
- Entropy.
- Fractal features.
- Complexity measures.

**HRV features:**
- 13 features derived from preprocessed BVP.
- Examples include RMSSD, SDSD, and pNN20.

Because these are derived from wrist PPG/BVP rather than ECG, it is prudent to describe them as PPG-derived HRV or pulse-rate-variability-related metrics unless ECG equivalence has been established.

**EDA features:**
- 42 tonic and phasic features.
- Examples include tonic_mean, tonic_std, tonic_energy, phasic_mean, phasic_std, and phasic energy.

### B. Behavioral features
Three acceleration features were calculated over the preceding two hours:
- ACC_2h_min
- ACC_2h_max
- ACC_2h_mean

### C. Circadian features
- Minutes from midnight.
- Sine transformation of time of day.
- Cosine transformation of time of day.

### D. Demographic features
- Biological sex, one-hot encoded.

The paper excludes manually logged food/activity/sleep variables, clinical laboratory values, and historical information extending beyond two hours before prediction.

## 6. Feature selection and modeling

The authors:
- Split the data into 80% training and 20% testing.
- Reported 21,104 training epochs and 5,276 test epochs.
- Used a random-forest regression model to rank feature importance.
- Retained the top 30 features.
- Performed feature selection using training data only, which is an appropriate measure against direct test-set feature-selection leakage.
- Compared linear regression, ridge regression, random forest regression, and XGBoost regression.
- Tuned hyperparameters using five-fold cross-validation.
- Repeated the train/validation/test process 20 times using different random seeds.

The best model was XGBoost.

**Critical validation detail:** the paper describes an 80/20 epoch-level train–test split, rather than a chronological split or a leave-one-participant-out evaluation. The repeated random splits therefore do not establish that a model trained on earlier data will generalize to a later period, or to a new participant. Since adjacent five-minute observations are temporally correlated, random epoch splitting can also place highly related observations in both training and testing sets.

This is a methodological appraisal based on the reported split design, not a claim that the authors intentionally leaked data.

## 7. Main findings

The XGBoost model achieved:
- R² = 0.73.
- RMSE = 11.9 mg/dL.
- MARD = 7.1%.
- 99.4% of predictions in Clarke Error Grid Zones A and B.

Tree-based models outperformed linear and ridge regression.

The top predictors included:
- Biological sex.
- Circadian features.
- Behavioral/acceleration features.
- Physiological features, particularly tonic EDA features.

Ten of the 23 selected physiological features were derived from tonic EDA. SHAP analysis indicated that higher EDA_tonic_rms was associated with lower model-predicted glucose in the fitted model.

These are model-based prediction findings. SHAP direction is not equivalent to a causal physiological effect or a simple marginal correlation.

## 8. Limitations explicitly acknowledged by the authors

The authors note:
- The cohort consisted of high-normal or prediabetic participants and had limited representation of extreme glucose values.
- CGM measures interstitial glucose, which can differ from blood glucose, particularly during rapid changes.
- The use of a preceding two-hour accelerometer window may be difficult in real-world continuous use if wearables are removed for charging, bathing, or other reasons.
- External validation in larger and more diverse cohorts is needed.

The authors also suggest future exploration of chemical biomarkers such as sweat glucose.

## 9. Additional methodological limitations relevant to our study

These are our critical appraisal points based on the reported methods; they should not be misattributed as author-stated limitations.

### A. Epoch-level random splitting versus chronological validation
An 80/20 random split of epochs can make the test set resemble the training set closely, especially when adjacent observations from the same participant are autocorrelated.

**Opportunity:** our analysis can use chronological calibration and evaluation periods within each participant. Feature selection must be performed only on the calibration period, then tested on later untouched observations.

### B. Population-level feature selection versus person-specific feature selection
The paper selects the top 30 features using a pooled training set. This is a global feature-ranking approach.

**Opportunity:** test whether individual participants have different association profiles and whether selecting features separately for each participant improves later-period reproducibility compared with a universal feature set.

### C. Feature importance versus association
Random-forest importance and SHAP values explain a fitted prediction model. They do not directly quantify each feature's rank correlation with CGM or show that a feature has a stable within-person association.

**Opportunity:** report participant-specific Spearman correlations and uncertainty alongside feature-selection frequencies. If predictive models are added later, treat predictive contribution and association as separate outcomes.

### D. Short feature window
The paper extracts features from the preceding five-minute epoch for most physiological features, with acceleration also summarized over two hours.

**Opportunity:** compare 15-, 20-, and 30-minute physiological windows, while treating window length as a pre-specified analysis factor rather than selecting whichever gives the highest in-sample correlation.

### E. Limited independent sample size
Approximately 26,000 CGM rows do not mean 26,000 independent participants or independent physiological experiments. The cohort contains 16 people and repeated observations.

**Opportunity:** present participant-level results, account for serial dependence, and avoid relying on naive row-level p-values. Use block bootstrap or a non-overlapping-window sensitivity analysis.

### F. Confounding by time of day and behavior
Circadian and acceleration features were important. Physiological signals may partly track activity, time of day, meals, or other contextual factors.

**Opportunity:** interpret simple feature-CGM associations cautiously. If data support it, assess whether associations persist after accounting for time of day and activity, but avoid fitting an overcomplicated model to only 16 participants.

### G. No direct clinical metabolic endpoint
The target is CGM glucose, not fasting insulin, HOMA-IR, HOMA-2, HbA1c prediction, lipid profile, or a validated metabolic-health score.

**Opportunity:** describe this as an exploratory wearable–CGM study and keep clinical metabolic-health validation as a future research phase.

## 10. What to pay special attention to while reading

- [ ] Confirm the exact version of the BIG IDEAs dataset (the article cites version 1.1.2).
- [ ] Inspect the full list of 236 features and the 30 selected features in Figure 1 or supplementary material.
- [ ] Which HR and skin-temperature nonlinear features are selected?
- [ ] How are the 13 BVP-derived HRV features calculated?
- [ ] Does the paper call these HRV metrics despite deriving them from PPG?
- [ ] How is the 80/20 epoch split implemented?
- [ ] Are epochs from the same participant present in both train and test sets?
- [ ] How is five-fold cross-validation nested within the training process?
- [ ] Is the feature ranking recalculated within each training split?
- [ ] Does the study report participant-specific feature rankings or only pooled feature importance?
- [ ] Are there supplementary analyses by participant?
- [ ] Which claims are about prediction, and which are about physiological association?

## 11. Implications for our current project

This paper is probably one of the most important comparisons for our feature-engineering section. It already uses:
- The same 16-person dataset.
- The same wearable and CGM platforms.
- A wide range of statistical, frequency, nonlinear, HRV/PRV-related, and EDA features.
- Feature selection and interpretable model analysis.

Therefore, our manuscript should not present those ingredients as new in isolation.

A stronger distinction is:

**This paper:** pooled feature selection and glucose prediction using a random epoch-level train/test split.

**Our proposed study:** participant-specific physiological-feature/CGM association analysis, comparison of window durations, and explicit assessment of feature and association stability across chronological periods, with later-period evaluation.

A practical plan:
1. Finalize participant-specific Spearman associations for each feature and window duration.
2. Report participant-level estimates and uncertainty.
3. Compare universal feature ranking with person-specific selection.
4. Split each participant's time series chronologically into calibration and later evaluation segments.
5. Quantify feature-selection frequency and association-direction consistency across calibration subperiods.
6. Test selected features on later untouched data.
7. Compare ordinary personalized selection with stability-aware personalized selection.
8. Use block bootstrap or non-overlapping-window sensitivity analyses to address temporal dependence.

## 12. Suggested literature-review wording

“K​​arunarathna and Liang (2025) developed wearable-based glucose-prediction models using the BIG IDEAs Lab dataset, engineering 236 physiological, behavioral, circadian, and demographic features and selecting the 30 highest-ranked features using random-forest importance. Their XGBoost model achieved an R² of 0.73 and an RMSE of 11.9 mg/dL under repeated epoch-level 80/20 train–test splits. The study demonstrates the value of multimodal feature engineering and tree-based prediction, while leaving a complementary question regarding participant-specific association patterns and their reproducibility across later chronological periods.”

Before using this wording, confirm the final details in the article and supplement and describe the split design accurately.

---

## Bottom line

This paper substantially overlaps with our current feature-engineering and dataset choices. It makes the novelty boundary clearer: **our contribution should be about within-person association patterns and their temporal reproducibility, not simply wearable feature extraction or global feature selection for glucose prediction.**

The random epoch-level split is also a useful contrast with the chronological validation design we should prioritize.
