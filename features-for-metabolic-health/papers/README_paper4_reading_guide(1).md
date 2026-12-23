# Reading Guide — Paper 4

## Huang et al. (2025): Digital biomarkers for interstitial glucose prediction in healthy individuals using wearables and machine learning

**Citation:** Huang X, Schmelter F, Seitzer C, et al. *Digital biomarkers for interstitial glucose prediction in healthy individuals using wearables and machine learning.* Scientific Reports. 2025;15:30164.

- DOI: https://doi.org/10.1038/s41598-025-14172-z
- Full text (PubMed Central): https://pmc.ncbi.nlm.nih.gov/articles/PMC12361560/
- Publisher page: https://www.nature.com/articles/s41598-025-14172-z
- PMID: 40825804; PMCID: PMC12361560

---

## 1. Why this paper matters to our project

This is an especially relevant paper because it combines wearable physiological signals, CGM-derived interstitial glucose, engineered time-window features, feature selection, and machine learning. It is also more recent than the first three papers reviewed.

**Important distinction:** its main goal is to predict interstitial glucose/postprandial glucose responses (PPGR), whereas our current study is focused on understanding individual physiological-feature associations with CGM and whether those associations/features are temporally stable. The paper therefore overlaps strongly with our methods, but does not automatically answer our research question.

## 2. Research objective

The authors investigate whether non-invasive wearable sensor data can estimate interstitial glucose changes without requiring food diaries. They aim to identify useful sensor modalities and build models for glucose prediction in healthy participants.

This is not a study of insulin resistance estimation or a validated general metabolic-health index.

## 3. Dataset and study design

The study has two phases:

### Main study
- 32 healthy adults, aged 20–40.
- Participants wore Abbott FreeStyle Libre 2 CGM for approximately two weeks; CGM sampling was every 15 minutes.
- Two experimental visits per participant, each lasting approximately 7–8 hours.
- Two standardized meal interventions were used in a crossover design: a mixed meal test (MMT) and an oral glucose tolerance test (OGTT).
- More than 1,550 interstitial-glucose measurements were collected in the main study.
- Participants also recorded diet, activity, and sleep through an app.
- Wearables included an Empatica E4 and a BiosignalsPlux device.

### Follow-up study
- Five participants from the main cohort took part.
- CGM was recorded over another approximately two-week period, at 5-minute intervals.
- Empatica E4 data were collected for around ten days under everyday conditions.
- Food diaries were not used as model inputs in the follow-up evaluation.
- The follow-up dataset contained more than 14,400 interstitial-glucose measurements.

The authors also report a generality test using the public BIG IDEAs Lab dataset. This is relevant to our project because it means the paper is not only a separate-cohort study; it also evaluates a model on a public dataset related to the dataset we are analyzing. Read the details of that experiment carefully before claiming that our dataset or analysis setting is unexplored.

## 4. Sensors and physiological signals

The main study used eight modalities:
- Skin temperature (STEMP)
- Blood volume pulse (BVP)
- Heart rate (HR)
- Electrodermal activity (EDA)
- Body temperature (BTEMP)
- Respiratory signal/rate (PZT)
- Electrogastrography (EGG)
- Electrooculography (EOG)

The five-modality combination emphasized by the authors was STEMP, BVP, EDA, HR, and BTEMP.

The Empatica E4 contributes STEMP, BVP, EDA, and HR. The additional BiosignalsPlux device supplies BTEMP and other modalities.

## 5. Feature engineering and temporal representation

The authors extracted features from 15-minute epochs. The feature set included:
- Statistical/order features such as mean, maximum, minimum, standard deviation, median, zero-crossing information, percentiles, interquartile range, and autocorrelation.
- Frequency- and amplitude-domain features, including peak/pit measures, wavelet coefficients, inverse Fourier-transform coefficients, kurtosis, spectral energy, and spectral entropy.
- The paper describes 45 types of handcrafted features in its pipeline.

They compared prediction horizons including 5 and 15 minutes. The study also discusses resampling, interpolation, denoising, outlier handling, and synchronization of sensor streams.

**Reading point:** distinguish the 15-minute feature epoch from the prediction horizon. They are not necessarily the same thing. Check the exact feature-to-target alignment in the methods and supplementary material.

## 6. Feature selection and modeling

The study compares:
- Random Forest (RF)
- LightGBM
- Long short-term memory (LSTM)
- Recursive Feature Elimination (RFE)
- Boruta
- An ensemble strategy combining RFE and Boruta, called BoRFE

The main-study evaluation uses leave-one-participant-out cross-validation (LOPOCV). The follow-up study also uses LOPOCV across the five participants.

The authors report that tree-based models generally outperformed LSTM in their setting. The best reported follow-up result for the five-person evaluation was LightGBM with BoRFE at a 15-minute prediction horizon: RMSE 18.49 ± 0.1 mg/dL and MAPE 15.58 ± 0.09%. When one participant was excluded, the reported metrics improved; this should be interpreted cautiously rather than treated as the primary general result.

## 7. Main findings

1. Individual sensor modalities alone had weak explanatory/predictive fit in the authors' modality-ablation analysis (reported R² values below 0.15).
2. Combinations of modalities performed better than individual modalities.
3. The combination of STEMP, BVP, EDA, HR, and BTEMP was particularly useful.
4. Temperature and EDA features were important, with their relative importance differing between the MMT and OGTT conditions.
5. PZT, EOG, and EGG contributed relatively little in the tested combinations.
6. Feature selection and tree-based models supported glucose prediction without food logs in the follow-up setting.
7. Some participants showed notably different glucose patterns and prediction errors, so an aggregate performance value does not describe every individual equally well.

## 8. What this paper contributes relative to our study

This paper already addresses several elements that might otherwise appear novel:
- Wearable physiological signals associated with CGM/interstitial glucose.
- Multiple engineered statistical and signal-processing features.
- Comparisons of sensor combinations and feature importance.
- Explicit feature selection using RFE, Boruta, and their ensemble.
- Multiple participants and participant-level cross-validation.
- Follow-up data under more naturalistic daily-life conditions.
- A public-dataset generality evaluation involving BIG IDEAs Lab data.

Therefore, **do not claim novelty simply from extracting wearable features, selecting features, comparing sensors, or using CGM as a target.**

## 9. Potential limitations and opportunities for our project

The following are critical appraisal points for us to investigate in the full paper and supplement. They are not all necessarily limitations explicitly acknowledged by the authors.

### A. Feature-selection stability over time
The paper uses feature-selection methods, but our key question is whether the selected features for a given person remain consistent across distinct time periods. A feature ranking or selection result within a cross-validation procedure is not by itself evidence of temporal reproducibility.

**Possible contribution:** quantify how often each feature is selected across repeated chronological calibration blocks, and whether its association direction and magnitude remain stable in a later untouched period.

### B. Individual-level personalization
LOPOCV evaluates generalization to a held-out participant. This is valuable, but it is conceptually different from learning a feature set for a particular person from that person's early data and testing it on that same person's later data.

**Possible contribution:** compare:
1. A universal feature set selected from the training participants.
2. A personalized feature set selected from an individual's calibration period.
3. A stability-aware personalized feature set selected only when the feature is sufficiently reproducible across calibration subperiods.

Evaluate all three on later chronological data.

### C. Short-term versus longer-term stability
The five-person follow-up is useful evidence of evaluation under everyday conditions, but it is a small follow-up sample. Our study can focus specifically on within-person short-term reproducibility across chronological segments, while being explicit that approximately nine days of data cannot establish long-term metabolic stability.

### D. Prediction versus association
The paper's main endpoint is glucose prediction. Our current analysis asks which physiological features are associated with the endpoint CGM reading and how those associations vary by person and time.

These are different scientific questions. A feature can have a modest Spearman correlation yet still contribute nonlinearly to a prediction model; conversely, model feature importance does not establish a stable physiological association or causal mechanism.

### E. Population and clinical generalizability
The cohort consists of young, healthy adults. The study does not establish performance in people with prediabetes, diabetes, insulin resistance, or other metabolic conditions. It also does not establish that wearable features can estimate HOMA-IR, HbA1c, lipid profile, or a validated metabolic-health index.

**Possible future direction:** validate wearable-derived features against repeated clinical measurements in a broader cohort.

### F. Validation design and uncertainty
Check carefully how feature selection is nested within the cross-validation process, whether all preprocessing and feature selection are restricted to each training fold, and how uncertainty is calculated. For our own analysis, overlapping windows and serially correlated CGM values require time-aware uncertainty estimates; thousands of adjacent windows should not be treated as independent observations.

### G. Participant-level heterogeneity and outliers
The paper discusses an individual with atypical glucose values and reports improved metrics when that participant is excluded. This highlights the importance of reporting participant-level performance and explaining exclusions transparently. For our project, do not remove a participant simply because their results are inconvenient; investigate data quality and physiological/clinical reasons, and report sensitivity analyses.

## 10. What to pay special attention to while reading

- [ ] How exactly are the 15-minute feature epochs aligned to the CGM target?
- [ ] What does the prediction horizon mean in each experiment?
- [ ] Are the 45 feature types all used in the same way across modalities?
- [ ] How is BoRFE implemented, and is selection nested inside each training fold?
- [ ] Does the feature-selection procedure select features globally or separately for each participant?
- [ ] What is the precise design of the five-person follow-up validation?
- [ ] How is the public BIG IDEAs Lab dataset used in the generality test? Is it the same version and preprocessing as our data?
- [ ] Are participant-level results and feature rankings reported?
- [ ] Do the authors test whether selected features remain stable across separate chronological periods?
- [ ] What limitations do the authors explicitly acknowledge in the Discussion?

## 11. Implications for our current analysis

This paper reinforces that our work should not be framed as a first demonstration that wearable signals relate to CGM. A more defensible contribution is a focused investigation of **within-person association patterns and their temporal reproducibility**, with a transparent comparison of personalized and universal feature selection.

A practical analysis plan remains:

1. Finalize participant-specific Spearman associations for each feature and window duration.
2. Report participant-level estimates and uncertainty rather than relying only on one pooled correlation.
3. Divide each participant's timeline chronologically into calibration and evaluation periods.
4. Select candidate features using calibration data only.
5. Quantify feature-selection frequency and association-direction consistency across calibration subperiods.
6. Test the selected features on later untouched data.
7. Compare universal, ordinary personalized, and stability-aware personalized selection.
8. Perform sensitivity analyses using non-overlapping windows or block-bootstrap uncertainty to address serial dependence.

Keep the conclusion proportionate: this dataset can support exploratory evidence about short-term within-person associations and reproducibility, not a validated metabolic-health monitor or clinical diagnostic tool.

## 12. Suggested citation wording for our literature review

“Huang et al. developed a wearable-based machine-learning pipeline for estimating interstitial glucose in healthy adults, combining multimodal sensor inputs with handcrafted time- and frequency-domain features and an ensemble feature-selection strategy. Their work demonstrates the relevance of feature engineering and sensor fusion for glucose-related monitoring. The present study addresses a complementary question: whether physiological-feature associations with CGM are individual-specific and temporally reproducible within participants.”

Adapt this wording after reading the paper's public-dataset generality experiment and supplementary methods in detail.

---

## Bottom line

This is a close methodological neighbor and an important paper for positioning our work. It already demonstrates multimodal wearable feature engineering and feature selection for glucose prediction. Our strongest potential distinction is not “feature selection for glucose” in general, but **explicitly measuring within-person temporal stability of physiological-feature associations and testing personalized feature selection on later chronological data**.
