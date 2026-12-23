# Reading Guide — Paper 5

## Donmez & Mansour (2026): Thirty minute ahead risk modeling of CGM-derived personalized glycemic excursions from food log, contextual, and wearable features: a participant level evaluation

**Citation:** Turker Berk Donmez and Mohammed Mansour. “Thirty minute ahead risk modeling of CGM-derived personalized glycemic excursions from food log, contextual, and wearable features: a participant level evaluation.” *Medical Engineering & Physics*. 2026;147:125002.

- DOI: https://doi.org/10.1088/1873-4030/aec5fa
- Publisher/full text: https://iopscience.iop.org/article/10.1088/1873-4030/aec5fa
- PubMed: https://pubmed.ncbi.nlm.nih.gov/43077729/
- Published: 4 December 2026
- Dataset: BIG IDEAs Lab Glycemic Variability and Wearable Device Data, version 1.1.3.

---

## 1. Why this paper is important for our project

This is one of the closest papers to our current project because it uses:
- The same public BIG IDEAs Lab dataset.
- 16 participants with Dexcom G6 CGM and Empatica E4 wearable data.
- Five-minute CGM-aligned observations.
- Wearable-derived physiological features.
- Participant-level evaluation.
- Explicit personalization-related analyses.

It must be considered when defining the novelty and scope of our manuscript.

**Main distinction:** Donmez and Mansour develop a retrospective 30-minute-ahead classifier for participant-relative CGM categories. Our present work is focused on contemporaneous/endpoint CGM associations with physiological features, differences between participants, and temporal reproducibility of those associations/features. The tasks are related but not interchangeable.

## 2. Research objective

The authors investigate whether food-log, contextual, demographic, and wrist-wearable information can classify a participant's future glucose state 30 minutes ahead.

They define three participant-relative outcome classes:
- PersLow
- PersNorm
- PersHigh

The classes are derived from each participant's preceding 24-hour CGM distribution. Current and past CGM are excluded from the non-CGM model predictors, but CGM is still required to construct the target labels and personal reference distribution.

This is a CGM-derived relative-risk classification task, not direct glucose measurement, clinical hypo-/hyperglycemia diagnosis, insulin-resistance estimation, or metabolic-health-index validation.

## 3. Dataset and study design

- 16 participants from BIG IDEAs Lab dataset version 1.1.3.
- Dexcom G6 CGM, nominally sampled every five minutes.
- Empatica E4 streams:
  - HR, 1 Hz
  - BVP, 64 Hz
  - EDA, 4 Hz
  - Skin temperature, 4 Hz
  - Tri-axial acceleration, 32 Hz
  - Event-based IBI
- Timestamped food logs.
- Released sex and HbA1c fields.
- Monitoring duration was approximately one week per participant; revised eligible duration median was 7.61 days (IQR 7.47–8.56).
- Some participant food-log records had data-quality or date-alignment issues. Participant 003's headerless food file was recovered; participant 015's released food dates did not align with the CGM interval and therefore contributed no aligned food events.

The revised analysis reported 35,157 eligible exact-horizon observations, but the independent generalization unit remains 16 participants, not 35,157 independent rows.

## 4. Outcome definition and prediction horizon

The target is the participant-relative category at the exact timestamp 30 minutes after prediction time.

PersLow, PersNorm, and PersHigh are derived from the participant's prior 24-hour CGM distribution using participant-specific limits based on the rolling mean and standard deviation.

Important caveats:
- These are relative categories, not clinical thresholds.
- Most PersLow observations were not clinically hypoglycemic.
- Most PersHigh observations were not clinically hyperglycemic.
- A model using non-CGM predictors is not automatically CGM-free: the labels and personal thresholds still require CGM history.
- The paper explicitly notes that its retrospective target definition does not validate a CGM-free initialization method.

This distinction is important for our long-term vision. A system intended to monitor metabolic health in a new user cannot assume that a CGM-derived personal baseline is already available.

## 5. Feature engineering

The revised primary feature manifest contains 87 non-CGM variables:
- 48 wearable-derived variables.
- 30 food-log variables.
- Seven circadian/context variables.
- Two static variables.

Wearable variables include five-minute distributional/count summaries of HR, EDA, temperature, BVP, and acceleration; IBI summaries; EDA and temperature changes/slopes over 30–60 minutes; 30-minute acceleration summaries; and sensor-availability/coverage fields.

The authors explicitly clarify that SDNN, RMSSD, and pNN50 were not in the fitted 87-variable manifest. Do not assume that all familiar HRV metrics were included simply because IBI data were available.

The revised workflow aligns predictors to CGM-anchored five-minute timestamps and uses sensor samples from windows ending at or before prediction time. The authors corrected earlier target alignment and preprocessing issues in the revised analysis.

## 6. Models and validation

The revision-defined primary model is LightGBM multiclass classification.

The authors compare:
1. Full multimodal model: 87 variables, including wearable features.
2. Food/context comparator: 39 variables, excluding wrist-wearable features.
3. Sensitivity model without six explicit missingness fields.
4. Sensitivity model without 13 broader coverage proxies.

The main evaluation uses leave-one-participant-out cross-validation (LOPOCV): one participant is held out while the model is fitted using the others.

The paper reports that the 87-variable full model achieved mean participant-level macro F1 of 0.462, compared with 0.443 for the 39-variable food/context comparator. The paired difference was +0.020 (participant-bootstrap 95% CI +0.009 to +0.033), with higher full-model performance in 13 of 16 participants.

These are internal exploratory results from a very small cohort. The authors explicitly state that the confidence intervals do not account for extensive model-development and selection, and that the difference does not establish clinical benefit or external generalizability.

## 7. Personalization analysis

The paper also reports a separate retrospective calibration analysis. It compares performance with different durations of participant-specific calibration using personal CGM-derived labels.

On a common evaluation window, mean macro F1 increased from:
- 0 h: 0.380
- 24 h: 0.398
- 48 h: 0.424
- 72 h: 0.431

The authors caution that this is retrospective and does not establish prospective personalization effectiveness or the clinical adequacy of a 72-hour calibration period.

This analysis is important to distinguish from personalized physiological feature selection:
- Personal calibration of class thresholds/decision boundaries is not the same as selecting a different set of physiological features for each person.
- A model can be personalized without performing person-specific feature selection.
- The calibration analysis does not establish that a selected physiological feature set is stable over time.

## 8. Main findings

1. Adding wearable variables to food/context variables produced a small observed internal improvement in participant-level macro F1.
2. The full model had mean participant-level macro F1 0.462; the food/context comparator had 0.443.
3. The paired difference was +0.020, with a participant-bootstrap 95% CI of +0.009 to +0.033.
4. Removing explicit missingness fields left predictions unchanged; removing broader coverage proxies produced similar performance.
5. Retrospective participant-specific calibration was associated with higher macro F1 over longer calibration windows, but this does not establish prospective personalization.
6. The outcome classes are participant-relative and do not map directly to clinical hypoglycemia/hyperglycemia.
7. The paper emphasizes the small sample, extensive model-development history, lack of an untouched confirmatory cohort, and need for external evaluation.

## 9. What this paper means for the novelty of our project

This paper already covers several elements that we must not present as novel:
- Use of BIG IDEAs Lab data for wearable/CGM-related analysis.
- Feature engineering from Empatica E4 streams.
- Participant-level validation.
- Multimodal physiological, food, and contextual inputs.
- Participant-relative glucose categories.
- A 30-minute-ahead prediction task.
- A retrospective participant-specific calibration analysis.

Therefore, we should not claim that our study is the first to use this dataset, the first to evaluate wearable features against CGM, or the first to consider participant-specific calibration.

However, the paper's stated focus is future relative-glucose classification. It does not, based on its described analyses, directly answer our central question: **are the physiological-feature/CGM associations within each participant reproducible across separate chronological periods, and does selecting features for that participant based on early data improve their later-period reliability?**

That distinction is promising, but it must be supported by a systematic literature review rather than assumed.

## 10. Potential limitations and opportunities for our study

Separate author-stated limitations from our own appraisal. The authors explicitly acknowledge the small 16-person cohort, extensive model development in the same cohort, lack of an untouched confirmatory cohort, conditional uncertainty estimates, and need for external evaluation. The following are additional methodological questions relevant to our work.

### A. Association analysis versus future classification
The paper classifies a future participant-relative glucose state. It does not provide the same analysis as participant-specific Spearman correlations between each physiological feature and the CGM value at a window endpoint.

**Opportunity:** quantify the direction, magnitude, and uncertainty of within-person physiological-feature/CGM associations, rather than focusing only on classification performance.

### B. Temporal reproducibility of feature associations
The paper includes a retrospective calibration-duration analysis, but that is not equivalent to testing whether the same physiological features maintain their association direction and strength across multiple chronological periods.

**Opportunity:** split each participant's data into chronological calibration subperiods, quantify feature-selection frequency and association-direction consistency, and evaluate the selected features on a later untouched period.

### C. Personalized feature selection
The paper's personalized calibration changes participant-specific thresholds/decision rules. This does not establish that each participant benefits from a different physiological feature set.

**Opportunity:** compare:
1. Universal feature selection.
2. Ordinary participant-specific feature selection.
3. Stability-aware participant-specific feature selection.

Use calibration data only for selection and later chronological data for evaluation.

### D. Small number of independent participants
There are many five-minute rows, but only 16 participants. Adjacent observations are serially dependent. The paper recognizes that the participant, rather than each row, is the effective generalization unit.

**Opportunity:** emphasize participant-level estimates and uncertainty. For within-person temporal analysis, use block bootstrap or time-aware uncertainty estimates, and conduct a non-overlapping-window sensitivity analysis.

### E. Personal baseline and new-user initialization
The target categories require prior CGM history. Thus, the model is not a fully CGM-free solution for a new user.

**Opportunity:** keep our current claims modest. Our current data can explore short-term wearable/CGM associations; a future clinical study would need to define how a new user is calibrated and how any metabolic-health index is validated against clinical measurements.

### F. Food-log completeness and confounding
The study's food logs are incomplete or misaligned for some participants. Food/context information can explain part of the classification performance, and wearable features may also capture activity, adherence, or protocol-related patterns.

**Opportunity:** be clear about the modalities available in our analysis. If our study does not include food logs, explain that it focuses on physiological associations rather than comparing wearable features against food-based prediction.

### G. Model-development optimism
The authors report 29 named experiment families before the revision and explicitly state that no untouched cohort remained for unbiased final model selection.

**Opportunity:** avoid extensive repeated model tuning on the same held-out data. Predefine the feature-selection and evaluation procedure as much as possible, use chronological held-out data, and label exploratory choices transparently.

## 11. What to pay special attention to while reading

- [ ] Read the revised methods, not only the abstract or earlier version.
- [ ] How are PersLow, PersNorm, and PersHigh calculated?
- [ ] Does the rolling 24-hour CGM definition use information that would actually be available at prediction time?
- [ ] How are exact 30-minute targets matched?
- [ ] What are the exact 87 variables and their time windows?
- [ ] How are food-log missingness and misaligned dates handled?
- [ ] How does LOPOCV work in this paper?
- [ ] What exactly is personalized in the calibration experiment: feature set, thresholds, model, or decision rule?
- [ ] Why does the authors' bootstrap not account for model-selection uncertainty?
- [ ] What does the authors' public-dataset analysis say about clinical and external generalizability?
- [ ] Does the paper assess temporal stability of selected physiological features or association coefficients? Distinguish this from calibration-duration performance.

## 12. Implications for our current manuscript

This paper makes it even more important to position our study as a complementary analysis, not another glucose-prediction paper using the same dataset.

A defensible framing is:

“Prior work using the BIG IDEAs Lab dataset has investigated multimodal wearable and contextual predictors of participant-relative glucose excursions, including participant-level evaluation and retrospective calibration. The present exploratory study instead characterizes within-participant associations between wearable physiological features and CGM and investigates whether these associations and selected features are reproducible across chronological segments.”

Use this only if the final literature review confirms that no closer paper has already performed the same temporal-stability analysis.

A practical analysis plan:
1. Finalize participant-specific Spearman associations for each physiological feature and window duration.
2. Report participant-level estimates and uncertainty.
3. Divide each participant's timeline chronologically into calibration and evaluation segments.
4. Select candidate features using calibration data only.
5. Quantify selection frequency and association-direction consistency across calibration subperiods.
6. Evaluate selected features on later untouched data.
7. Compare universal, ordinary personalized, and stability-aware personalized feature selection.
8. Use block bootstrap or non-overlapping-window sensitivity analyses to address serial dependence.

## 13. Suggested literature-review wording

“Donmez and Mansour (2026) used the BIG IDEAs Lab dataset to develop a participant-level, 30-minute-ahead classifier of CGM-derived personalized glucose categories from food-log, contextual, and wearable features. Their revised multimodal model showed a small internal performance improvement over a food/context comparator, while the authors emphasized the limited cohort size, model-development uncertainty, and need for external validation. Their retrospective calibration analysis concerns participant-specific outcome calibration rather than the temporal reproducibility of selected physiological features. The present study addresses the complementary question of whether within-person physiological-feature associations with CGM are stable across chronological periods.”

---

## Bottom line

This is a very close paper and a critical comparator because it uses the same dataset. It rules out broad novelty claims around wearable-CGM analysis, participant-level validation, and retrospective personalization. The most promising distinction for our study remains **explicit within-person temporal reproducibility of physiological-feature/CGM associations and stability-aware personalized feature selection**, evaluated on later chronological data. This is an exploratory methodological contribution, not evidence of a clinically validated metabolic-health index.
