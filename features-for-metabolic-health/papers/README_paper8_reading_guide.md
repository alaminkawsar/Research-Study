# Reading Guide — Paper 8

## Adaptive personalization for wearable non-invasive continuous glucose sensors (2026)

**Citation:** “Adaptive personalization for wearable non-invasive continuous glucose sensors.” *Nature Communications*. 2026;17:11211.

- DOI / publisher: https://doi.org/10.1038/s41467-026-74531-w
- Full text: https://www.nature.com/articles/s41467-026-74531-w
- PubMed: https://pubmed.ncbi.nlm.nih.gov/42957678/
- Published: 28 September 2026

---

## 1. Why this paper matters to our project

This paper is highly relevant to the long-term vision of personalized metabolic monitoring because its central premise is that relationships between non-invasive physiological measurements and glucose differ substantially between people.

The authors propose an adaptive approach:
1. Collect a short period of minimally invasive interstitial glucose data together with non-invasive wearable measurements.
2. Train a person-specific model to map the non-invasive signals to glucose.
3. Remove the minimally invasive glucose module.
4. Continue long-term glucose estimation using the personalized non-invasive sensor.

The study is therefore directly relevant to personalization and calibration. However, it is a device-development and glucose-estimation study, not a study of participant-specific Spearman associations or stability-aware physiological feature selection.

## 2. Research objective

The authors aim to address the limitations of universal “one-sensor-fits-all” non-invasive glucose sensing. They argue that the relationship between physiological readouts and blood glucose is highly individualized.

Their proposed system combines:
- A short-term minimally invasive CGM module, used as the reference during calibration.
- A non-invasive module based on metabolic heat conformation (MHC) and cardiovascular measurements.
- A GRU-based personalized AI model.

After approximately two days of paired training, the minimally invasive module can be removed and the personalized non-invasive module used for ongoing glucose estimation.

This is not a direct clinical measurement of insulin resistance, nor a validated metabolic-health index.

## 3. Device and sensor modalities

The non-invasive module combines metabolic-heat and cardiovascular sensing.

### Metabolic-heat measurements
- Skin surface temperature.
- Skin infrared/radiant temperature.
- Ambient temperature.
- Ambient humidity.

The authors use these measurements to estimate heat dissipation related to metabolic activity.

### Cardiovascular measurements
- Photoplethysmography (PPG) pulse signals.
- Heart rate.
- Pulse transit time (PTT).
- Estimated oxygen saturation (SaO2).
- Additional hemodynamic variables used by the model, including systolic and diastolic blood pressure and blood-flow velocity.

The minimally invasive reference module uses a transdermal microelectrode with an enzymatic glucose-sensing layer to measure glucose in interstitial fluid.

**Important:** Some hemodynamic inputs (including SBP/DBP/BFV) were derived from literature-based constants rather than validated against reference cuff or Doppler measurements in this study. They should not be interpreted as independently validated physiological measurements.

## 4. Human study design

The authors recruited 18 participants:
- Nine participants with diabetes.
- Nine healthy participants.

They conducted two rounds of five-day testing:
- Round 1: 18 participants.
- Round 2: a subset of six participants from the original cohort, used for repeatability assessment.
- The two rounds were separated by more than two months.

The reference minimally invasive CGM recorded glucose at five-minute intervals. The non-invasive module recorded metabolic-heat and cardiovascular parameters.

The usable paired recordings were not continuous 24-hour recordings. The device was worn for approximately five to six hours per day, typically split between morning and afternoon sessions. Testing took place in a controlled laboratory setting.

The prototype did not achieve 24/7 continuous wear and did not collect data during sleep or fully free-living conditions, partly because of power, comfort, and motion-artifact limitations.

## 5. Correlation analysis and individual heterogeneity

The authors first examined correlations between reference glucose and MHC-related parameters.

They report that correlations were modest and heterogeneous:
- Correlations between glucose and MHC-related parameters were approximately 0.04–0.26.
- Correlations involving glucose trends were approximately 0.05–0.27.

The authors emphasize substantial differences between individuals and argue that these differences motivate a shift toward personalized sensing.

This is particularly relevant to our current study: it provides another example where aggregate relationships between physiological measurements and glucose are modest, while participant-specific relationships vary.

However, their correlations are not the same as our planned feature-by-feature Spearman analysis. The exact signal definitions, trend construction, and correlation procedures should be checked in the full paper and supplement before comparing numerical values.

## 6. Personalized model architecture

The personalized AI model uses three components:
- GRU #1: extracts historical patterns from previous MHC-related time-series measurements.
- GRU #2: models dynamic glucose-trend characteristics.
- DNN: combines learned historical and current features to estimate glucose.

The model uses time encoding and personal calibration information. The initial approximately two days of an individual's paired minimally invasive glucose and non-invasive measurements are used for training; subsequent data are used for evaluation.

The authors also construct a general model trained on data from a subset of participants, to compare personalized and more universal approaches.

The core distinction is that the personalized model learns a mapping from a person's non-invasive sensor data to their glucose values. It does not primarily select a stable subset of physiological features based on repeated within-person association tests.

## 7. Main results

The PubMed abstract reports:
- Approximately 15.6% MARD in the five-day test.
- Approximately 23.9% MARD in long-term interval use, with the repeat evaluation separated by more than two months.

The paper describes this as evidence of reasonable accuracy and reproducibility for the personalized system.

These values should be interpreted in context:
- The study uses a prototype device and a minimally invasive reference during calibration.
- The testing was performed in controlled conditions.
- Daily wear was limited to approximately five to six hours.
- The long-term repeatability cohort was only six participants.
- MARD is a glucose-estimation error metric; it does not measure the reliability of individual physiological-feature associations.

Do not directly compare these MARD values with RMSE, MAE, or correlation coefficients from other papers. They are different metrics and may have different study protocols and reference devices.

## 8. What this paper contributes relative to our project

The paper already addresses:
- Strong inter-individual heterogeneity in non-invasive physiological–glucose relationships.
- A personalized calibration strategy.
- Use of temperature, humidity, and cardiovascular/PPG signals.
- A recurrent time-series model.
- A short calibration period followed by later evaluation.
- A repeat assessment after an interval of more than two months.

Therefore, we should not claim that personalized wearable glucose estimation or short-term individual calibration is itself a new idea.

But there are important differences:
- The paper develops a specific MHC-based sensor system.
- It learns a nonlinear model to estimate glucose, rather than characterizing feature-by-feature associations.
- Its calibration uses paired minimally invasive glucose measurements.
- It does not establish that individual physiological features have stable monotonic associations with glucose across chronological segments.
- Its repeatability endpoint is model glucose-estimation performance, not feature-selection stability.

## 9. Limitations and opportunities for our study

### A. Calibration requires minimally invasive glucose
The system needs approximately two days of paired minimally invasive CGM and non-invasive sensor data before the non-invasive model can be used alone.

**Opportunity:** this highlights the practical importance of calibration. Our study can examine whether a smaller number of wearable features can be selected reliably from an initial calibration period, although the current dataset cannot establish a clinically adequate calibration duration.

### B. Controlled laboratory conditions
The human tests were performed in relatively stable environmental conditions and were not designed for complex real-world environments.

**Opportunity:** our free-living dataset may offer complementary evidence about associations in everyday recordings, but its small cohort and short duration also limit generalization.

### C. Limited daily wear
The prototype was worn for only about five to six hours per day and did not capture sleep or continuous 24-hour behavior.

**Opportunity:** this raises questions about missingness, wear-time, and whether a physiological feature remains useful across different daily contexts. In our analysis, report data coverage and avoid treating missingness as random without checking.

### D. Small repeatability cohort
Only six participants contributed to the second round used for repeatability analysis.

**Opportunity:** distinguish repeatability of model performance from reproducibility of the underlying selected features. A feature-selection stability analysis could provide a complementary endpoint.

### E. Sensor-specific assumptions
The MHC approach relies on assumptions about metabolic heat generation and heat dissipation. The model also includes some hemodynamic variables derived from literature constants rather than directly validated measurements.

**Opportunity:** our study should avoid making mechanistic claims from correlations alone. Wearable signals may reflect multiple processes, including activity, ambient temperature, stress, circadian rhythms, and vascular changes.

### F. Glucose is not equivalent to metabolic health
The system estimates glucose. It does not directly estimate insulin sensitivity or resistance, HbA1c, lipid profile, or a clinically validated composite metabolic-health score.

**Opportunity:** preserve the distinction in our project: CGM associations are an exploratory intermediate step, while clinical metabolic-health validation requires repeated laboratory measurements.

## 10. What to pay special attention to while reading

- [ ] How exactly is metabolic heat conformation calculated?
- [ ] Which measurements are directly sensed and which are estimated from literature-based constants?
- [ ] What is the exact architecture and input sequence length of the GRU model?
- [ ] How are the two days of personal calibration selected?
- [ ] Are training and evaluation strictly chronological within each participant?
- [ ] How is the general model trained and evaluated?
- [ ] What are the exact participant-level results, not just average MARD?
- [ ] How is the second-round repeatability analysis conducted in the six participants?
- [ ] Does the paper test whether the same input variables remain important across the two rounds?
- [ ] How do motion artifacts, ambient temperature, humidity, and wear-time affect performance?
- [ ] What evidence supports the claim of long-term feasibility, given the limited daily recording and small repeatability cohort?

## 11. Implications for our current project

This paper reinforces that individual calibration is likely important for wearable glucose estimation. It also shows that a personalized model can be evaluated after an initial calibration period and revisited after a longer interval.

For our current dataset, the most defensible complementary contribution remains:

**Characterize participant-specific associations between wearable physiological features and CGM, quantify whether those associations and selected features remain consistent across chronological segments, and test calibration-selected features on later untouched data.**

A practical plan:
1. Finalize participant-specific Spearman associations for each feature and window duration.
2. Report participant-level estimates and uncertainty.
3. Divide each participant's timeline chronologically into calibration and evaluation periods.
4. Select candidate features using calibration data only.
5. Quantify feature-selection frequency and association-direction consistency across calibration subperiods.
6. Evaluate selected features on later untouched data.
7. Compare universal, ordinary personalized, and stability-aware personalized selection.
8. Use block bootstrap or non-overlapping-window sensitivity analyses to address serial dependence.

## 12. Suggested literature-review wording

“A 2026 study proposed an adaptive non-invasive glucose-monitoring system that uses a short period of paired minimally invasive CGM and non-invasive metabolic-heat and cardiovascular measurements to train a participant-specific GRU-based model. The authors reported a MARD of approximately 15.6% in a five-day evaluation and approximately 23.9% during repeat use after an interval exceeding two months. This work demonstrates the potential of personalized sensor calibration, while leaving a complementary question regarding the temporal reproducibility of individual physiological-feature/CGM associations and the stability of feature selection across chronological periods.”

Use this wording only after checking the detailed results and supplementary methods. Keep the study's controlled testing conditions and small repeatability sample explicit.

---

## Bottom line

This is a particularly relevant paper for the long-term personalized-monitoring vision. It demonstrates that a short individual calibration period can be used to build a personalized non-invasive glucose-estimation model. For our current study, the distinction is that we are investigating **which physiological features are associated with CGM for each individual and whether those feature associations remain stable over time**, rather than developing a new glucose-sensing device or claiming a clinical non-invasive CGM solution.
