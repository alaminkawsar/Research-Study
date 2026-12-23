# Personalized Physiological Feature Selection for Continuous Glucose Monitoring: An Exploratory Study of Individual Associations and Temporal Stability

**Manuscript status:** Working draft / study protocol-to-results manuscript  
**Important:** This draft deliberately does not invent numerical results, statistical significance, participant characteristics, or conclusions. Replace all bracketed fields after completing the analyses. Verify the exact dataset citation, cohort details, and all references against the original publications before submission.

## Abstract

### Background
Wearable devices provide continuous physiological measurements that may complement continuous glucose monitoring (CGM). However, physiological associations with glucose may differ substantially between individuals, and the stability of these associations over time is not fully established. A universal set of wearable features may therefore fail to represent individual physiological variation.

### Objective
This exploratory study aims to characterize subject-specific associations between wearable physiological features and CGM glucose, examine the influence of physiological feature-extraction window duration, assess temporal stability, and evaluate whether personalized feature selection offers more consistent associations in held-out time periods than universal feature selection.

### Methods
We conduct a secondary analysis of the [exact dataset name and version] dataset, comprising [confirm number] participants with concurrent wearable physiological measurements and CGM. Physiological features are extracted from [list sensors and features] using 15-, 20-, and 30-minute windows with a [confirm] minute stride. Each physiological window is aligned to the CGM measurement at its endpoint. Spearman rank correlations are calculated separately for each participant, feature, and window duration. Temporal stability is assessed by dividing each participant's recording chronologically into [number] periods and recalculating associations within each period. Universal, personalized, and hybrid feature-selection strategies are compared using calibration periods for selection and later, untouched periods for evaluation. Analyses account for repeated and overlapping observations through [describe chosen method], and multiplicity is addressed using [method].

### Results
[Insert the number of participants and valid observations.] The strongest subject-specific associations were observed for [features and subjects], with signed Spearman coefficients ranging from [ ] to [ ]. The most frequently selected window duration was [ ]. Across chronological periods, [ ] of [ ] subject-feature associations showed [predefined stability criterion]. In held-out periods, personalized feature selection [did/did not] provide more consistent associations than universal feature selection, based on [predefined comparison and uncertainty interval].

### Conclusions
This study will provide an exploratory assessment of individual variability and temporal stability in wearable physiological associations with CGM. If supported by held-out analyses, personalized feature selection may offer a methodological foundation for future longitudinal wearable monitoring. The findings should not be interpreted as evidence that wearable features directly measure insulin resistance or diagnose metabolic disease.

**Keywords:** wearable sensors; continuous glucose monitoring; personalized monitoring; physiological signals; feature selection; temporal stability; heart rate variability; electrodermal activity; digital biomarkers.

---

## 1. Introduction

Continuous glucose monitoring provides repeated measurements of interstitial glucose and enables the characterization of glucose patterns beyond isolated laboratory measurements. Wearable devices can simultaneously capture physiological signals such as heart rate, interbeat intervals, electrodermal activity, skin temperature, blood volume pulse, and physical activity. Combining these data streams may provide opportunities to investigate physiological context associated with glucose dynamics.

Prior work has demonstrated the feasibility of deriving digital biomarkers from wearable devices for estimating or monitoring glucose-related outcomes. Bent and colleagues investigated wearable-derived digital biomarkers and personalized glucose monitoring using simultaneous smartwatch and CGM data [1]. A related proof-of-concept study used wearable measurements from 16 participants monitored for 8–10 days and investigated wearable-based estimation of HbA1c and glucose-variability metrics [2]. Miyakoshi and Ito examined associations between blood glucose, physiological indices, and nutritional data using the BIG IDEAs Lab dataset [3]. Phillips and colleagues investigated personalized glucose responses and circadian patterns using multiple wearable biosensors and individualized Bayesian dynamical modeling [4]. More recent work has investigated multimodal wearable feature selection for personalized interstitial glucose estimation [5].

Despite this progress, several methodological questions remain important for wearable-based personalized monitoring. First, the physiological features most strongly associated with CGM may differ between individuals. Second, the duration of the physiological window used to summarize sensor data may influence the observed association. Third, an association identified over an entire recording period may not persist across shorter chronological periods. Finally, a feature selected using all available observations may appear informative because of selection bias and temporal information leakage. Evaluation on later, untouched observations is therefore necessary to determine whether personalized selection provides reproducible information.

The present study focuses on these questions using a secondary analysis of [dataset name]. Rather than treating glucose prediction as the sole objective, we investigate subject-specific physiological–CGM associations and the stability of those associations over time. We compare universal, personalized, and hybrid feature-selection strategies under chronological evaluation.

### 1.1 Study objectives

The objectives are:

1. To characterize associations between wearable physiological features and endpoint CGM glucose separately for each participant.
2. To compare associations obtained using 15-, 20-, and 30-minute physiological feature-extraction windows.
3. To assess whether subject-specific feature–CGM associations remain directionally and quantitatively consistent across chronological recording periods.
4. To compare universal, personalized, and hybrid feature-selection strategies using later, held-out observations.

### 1.2 Research questions

- **RQ1:** How do associations between wearable physiological features and CGM glucose vary between individuals?
- **RQ2:** How does physiological feature-extraction window duration influence subject-specific associations?
- **RQ3:** How stable are subject-specific physiological–CGM associations across different recording periods?
- **RQ4:** Does personalized feature selection provide more consistent held-out associations than universal feature selection?

### 1.3 Hypotheses

These hypotheses should be treated as exploratory and finalized before the confirmatory analysis:

- **H1:** The magnitude and direction of physiological feature–CGM associations vary between participants.
- **H2:** The strength of observed associations differs across feature-extraction window durations.
- **H3:** A subset of subject-specific associations will show consistent direction across chronological periods, while others will be variable or unsupported.
- **H4:** Personalized feature selection will yield more consistent held-out associations than a universal feature set for at least a subset of participants.

---

## 2. Materials and Methods

### 2.1 Study design and dataset

This study is a secondary, exploratory analysis of the [exact PhysioNet dataset title, version, DOI, and access date]. The dataset contains synchronized or time-alignable wearable physiological measurements and CGM observations collected from [confirm] participants over approximately [confirm] days.

The dataset documentation reports [insert verified cohort and collection details]. The participant count, recording duration, sensor models, sampling rates, inclusion criteria, and original study protocol will be taken from the dataset documentation and original publication rather than inferred from the analysis files.

### 2.2 Physiological signals

The available wearable modalities include [confirm the signals actually used in this study]. Candidate signals may include:

- Heart rate (HR).
- Interbeat interval (IBI).
- Blood volume pulse (BVP).
- Electrodermal activity (EDA).
- Skin temperature (TEMP).
- Accelerometry / physical activity (ACC).

Only signals and derived features that pass the study's quality-control procedures will be included. If intervals are derived from photoplethysmography, the resulting measures should be described as pulse-rate variability (PRV) unless equivalence to ECG-derived HRV has been established. The manuscript should state the signal source and artifact-removal procedure for each interval-based feature.

### 2.3 Continuous glucose monitoring

CGM glucose measurements were recorded at [confirm interval; expected five minutes from the dataset documentation]. CGM measures interstitial glucose rather than directly measured blood glucose. The analysis uses the CGM value at the end of each physiological feature-extraction window as the corresponding outcome.

The manuscript will report CGM device details, units, missing-data handling, and any exclusions according to the dataset documentation.

### 2.4 Synchronization and window construction

For each CGM endpoint time \(t\), physiological observations from the preceding window are used to calculate a feature vector. For example, a 30-minute window ending at 10:30 uses physiological observations from 10:00 through 10:30 and is paired with the CGM measurement at 10:30.

Three window durations are evaluated:

- 15 minutes.
- 20 minutes.
- 30 minutes.

The stride is [confirm; currently described as five minutes]. With a five-minute stride, windows overlap. This creates temporal dependence between adjacent feature vectors and is explicitly considered in statistical inference and validation.

The exact boundary convention (whether the start and endpoint timestamps are included), handling of incomplete windows, synchronization tolerance, and treatment of sensor gaps will be specified in the analysis code and reported here.

### 2.5 Physiological feature extraction

Features are grouped into categories:

1. **Statistical features:** [insert actual features, e.g., mean, median, standard deviation, percentiles, range].
2. **Distributional features:** [insert actual features, e.g., skewness, kurtosis, quantiles].
3. **Temporal features:** [insert actual features, e.g., slopes, differences, variability over time].
4. **Signal-specific features:** [insert actual HR/IBI/PRV, EDA, temperature, BVP, or activity features].

Do not include features in the manuscript unless they were actually extracted and analyzed. For every feature, document the mathematical definition, units, preprocessing, and minimum valid data requirement.

### 2.6 Signal quality and missing data

Signal-quality procedures are applied before feature extraction. The manuscript will describe:

- Artifact detection and removal.
- Minimum valid samples required per window.
- Handling of missing or irregularly sampled data.
- Rules for excluding windows and participants.
- Number of valid observations retained for each participant, signal, feature, and window.

The number of observations must be reported at the participant level. A large number of five-minute records does not imply an equally large number of statistically independent observations.

### 2.7 Subject-specific association analysis

Spearman rank correlation is used to characterize monotonic associations between each physiological feature and endpoint CGM glucose separately for each participant and window duration.

For participant \(i\), feature \(k\), and window duration \(w\), the association is denoted:

\[
\rho_{i,k,w} = \operatorname{Spearman}(X_{i,k,w}, G_i)
\]

where \(X_{i,k,w}\) is the feature series and \(G_i\) is the corresponding endpoint CGM series.

Both signed correlation coefficients and absolute magnitudes will be reported. Positive and negative associations will not be combined without clearly identifying the aggregation method.

Because many features, windows, and participants are tested, the number of comparisons will be reported and an appropriate multiplicity procedure (for example, Benjamini–Hochberg false-discovery-rate adjustment) will be applied where appropriate. P-values based on independent observations may be anticonservative because of serial correlation and overlapping windows. Therefore, nominal p-values will not be treated as definitive evidence.

### 2.8 Comparison of window durations

The 15-, 20-, and 30-minute windows will be compared using matched participant-feature combinations wherever possible. The comparison will include:

- Signed correlation distributions.
- Absolute correlation distributions.
- Median and interquartile range across participants.
- Number of participants with positive, negative, and weak associations.
- Data availability and valid observation counts.

The analysis will not select a single window based only on the largest pooled correlation. Any window-selection rule used in later personalized analysis will be defined using calibration data only.

### 2.9 Temporal stability analysis

To investigate short-term stability, each participant's recording period will be divided chronologically into [specify number] approximately equal segments, subject to data availability. For each segment, subject, feature, and window duration, Spearman correlation with endpoint CGM will be recalculated.

Stability will be described using pre-specified criteria that consider:

- Consistency of association direction.
- Variation in correlation magnitude.
- Minimum valid observation count.
- Signal quality and missingness.

The exact stability threshold will be specified before evaluating the final results. Findings will be classified as [define categories, e.g., more consistent, variable, period-specific, insufficient evidence]. Because the recording period is short, this analysis assesses only short-term temporal consistency.

### 2.10 Personalized feature-selection strategies

Three strategies will be compared.

**Universal selection:** A common feature set is selected using training data only and applied to evaluation data.

**Personalized selection:** Features are selected separately for each participant using that participant's calibration period.

**Hybrid selection:** A population-level candidate feature set is adapted using participant-specific calibration data.

All feature selection, normalization, and tuning will occur within the calibration/training data. Selected features and preprocessing parameters will then be frozen before evaluation on a later chronological period.

A participant for whom no feature satisfies the pre-specified quality and stability criteria will be classified as having no reliable feature identified. The analysis will not force a selection for every participant.

### 2.11 Validation and statistical comparison

Evaluation will use chronological calibration and held-out periods rather than random row-level splits. Adjacent overlapping windows will not be distributed randomly across training and test sets.

The primary comparison will be [define one primary metric before analysis]. Possible descriptive measures include held-out signed and absolute Spearman correlations, consistency of direction, and the proportion of participants for whom a candidate feature replicates. Uncertainty will be estimated using methods that respect temporal blocks and participant structure where feasible.

A sensitivity analysis using non-overlapping windows and/or block bootstrap resampling will be considered to assess the impact of temporal dependence. The precise resampling unit and block length will be justified and documented.

### 2.12 Software

Analyses were performed using [Python/R/MATLAB and versions]. Packages included [list packages and versions]. Code and analysis configurations will be made available at [repository URL, if applicable], subject to dataset terms and privacy requirements.

### 2.13 Ethics and data governance

This is a secondary analysis of a publicly available dataset. The original study's ethics approval and consent procedures will be cited from the dataset documentation and original publication. The authors will verify whether the present secondary analysis requires additional institutional review or an exemption under their institution's policies. Dataset terms of use and attribution requirements will be followed.

---

## 3. Results

**Do not complete this section until the analyses are finalized.** Replace every bracketed item with verified results. Report negative and inconclusive findings as well as positive findings.

### 3.1 Dataset and data quality

A total of [N] participants were included. The median recording duration was [ ] days (range [ ]–[ ]). After synchronization and quality control, [ ] paired observations were retained. The number of valid observations per participant ranged from [ ] to [ ].

[Describe missingness, excluded signals, and reasons for exclusion. Refer to Table 1.]

### 3.2 Subject-specific physiological–CGM associations

Across participants, the magnitude and direction of associations varied by [feature and participant]. The strongest positive association was [feature, participant, window, rho, uncertainty/statistical result], while the strongest negative association was [feature, participant, window, rho, uncertainty/statistical result].

[Report the full participant-level distribution. Avoid reporting only the strongest examples.]

### 3.3 Effect of feature-extraction window duration

The distribution of subject-specific associations differed across the 15-, 20-, and 30-minute windows [report actual comparison]. The 15-minute window [did/did not] show the most consistent results across matched participant-feature pairs.

[Report the comparison method, effect estimate, uncertainty, and sensitivity analysis.]

### 3.4 Temporal stability

Across chronological periods, [ ] of [ ] candidate subject-feature associations met the pre-specified stability criteria. [Describe examples of consistent, variable, period-specific, and unsupported findings.]

### 3.5 Universal, personalized, and hybrid feature selection

On held-out chronological data, the universal approach showed [result], the personalized approach showed [result], and the hybrid approach showed [result]. The comparison [did/did not] indicate an advantage for personalized selection according to [primary metric and uncertainty].

[Report the number of participants with no reliable feature identified.]

---

## 4. Discussion

### 4.1 Principal findings

This study examines individual variability in wearable physiological associations with CGM and evaluates whether those associations are stable over short chronological periods. The principal findings were [summarize only results supported by the completed analysis].

If associations differ between participants, this would support the need to investigate individualized rather than exclusively population-level feature selection. If some associations remain consistent across held-out periods, they may be candidates for further study in longer longitudinal datasets. If associations are unstable, that is also an important result: it would indicate that a single short calibration period may not be sufficient to identify a durable personal feature.

### 4.2 Comparison with previous studies

The findings should be interpreted in relation to previous work on wearable-derived glucose biomarkers, personalized glucose dynamics, and physiological–glucose associations.

Bent and colleagues demonstrated the feasibility of wearable-derived digital biomarkers and personalized glucose monitoring. Phillips and colleagues investigated individualized glucose responses and circadian patterns using multiple wearable biosensors. Miyakoshi and Ito examined associations between glucose and physiological and nutritional data using the BIG IDEAs Lab dataset. These studies establish important context for the present analysis.

The present study's intended contribution is the explicit evaluation of multiple physiological feature-extraction windows, chronological stability of subject-specific associations, and comparison of universal, personalized, and hybrid feature-selection strategies under held-out temporal evaluation. The manuscript must make clear which of these analyses were not already performed in prior publications using the same cohort.

### 4.3 Implications for personalized monitoring

A personalized feature-selection framework could be a methodological step toward wearable systems that monitor individual physiological patterns over time. However, a feature associated with CGM in this dataset should not automatically be interpreted as a marker of insulin resistance or overall metabolic health.

CGM reflects interstitial glucose dynamics, while insulin resistance and broader metabolic health require clinical assessment using appropriate measurements. Future studies should collect repeated clinical measurements such as fasting glucose and insulin, HbA1c, and lipid measures, as clinically appropriate, alongside wearable and lifestyle data.

### 4.4 Limitations

The following limitations should be discussed and expanded based on the actual analysis:

1. **Small cohort:** The dataset includes only [confirm] participants, limiting population-level generalizability.
2. **Short observation period:** Approximately [confirm] days per participant cannot establish long-term stability or metabolic-health trajectories.
3. **Secondary analysis:** The dataset was not necessarily designed specifically to test the present hypotheses.
4. **Temporal dependence:** Five-minute stride and overlapping windows create correlated observations.
5. **Multiple comparisons:** Testing many features, windows, and participants increases the risk of chance findings.
6. **Association rather than causation:** Correlation does not establish causal physiological mechanisms.
7. **CGM measurement:** CGM measures interstitial glucose, not direct blood glucose or insulin resistance.
8. **Wearable signal limitations:** Motion artifacts, missing data, and device-specific measurement limitations may affect derived features.
9. **Potential selection instability:** Personalized feature selection in a short calibration period may not generalize to later periods.
10. **External validation:** Results require replication in an independent, larger, and preferably longitudinal cohort.

### 4.5 Future work

Future research should evaluate the proposed feature-selection framework in larger cohorts with longer monitoring periods. Studies should collect repeated clinical metabolic measurements and relevant lifestyle information to determine whether changes in personalized wearable features correspond to meaningful changes in metabolic health.

A future personalized metabolic-health index would require a clearly defined construct, clinically grounded reference measures, transparent feature selection and weighting, and validation of reliability and sensitivity to change. Lifestyle-related explanations should initially be presented as potential associations rather than causes unless supported by appropriate intervention or causal-inference evidence.

---

## 5. Conclusion

This exploratory study investigates subject-specific associations between wearable physiological features and CGM glucose, the influence of feature-extraction window duration, temporal stability, and personalized feature selection. Its contribution will depend on whether the selected features and associations replicate in later, held-out observations. The findings may inform future personalized wearable monitoring research, but should not be interpreted as direct measurement or diagnosis of insulin resistance or metabolic disease.

---

## Proposed tables and figures

### Tables

- **Table 1.** Participant characteristics, recording duration, and data availability.
- **Table 2.** Wearable signals, extracted features, definitions, units, and window durations.
- **Table 3.** Subject-specific association results across features and window durations.
- **Table 4.** Temporal stability results by participant and feature.
- **Table 5.** Held-out comparison of universal, personalized, and hybrid feature selection.

### Figures

- **Figure 1.** Study workflow: wearable/CGM synchronization, feature extraction, association analysis, temporal stability, and personalized selection.
- **Figure 2.** Heatmaps of signed subject-specific Spearman correlations for each window duration.
- **Figure 3.** Distribution of subject-wise correlations across window durations.
- **Figure 4.** Example participant-level feature–CGM associations across chronological periods.
- **Figure 5.** Held-out evaluation comparing universal, personalized, and hybrid feature selection.

---

## References and further reading

The following references have been checked against publisher, PubMed, or PhysioNet records. Read the full papers and verify the citation style required by your target journal before submission.

1. **Bent B, Cho PJ, Henriquez M, et al. (2021). Engineering digital biomarkers of interstitial glucose from noninvasive smartwatches. _npj Digital Medicine_, 4, 89.**  
   DOI: [10.1038/s41746-021-00465-w](https://doi.org/10.1038/s41746-021-00465-w) · [Publisher full text](https://www.nature.com/articles/s41746-021-00465-w) · [PubMed Central full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8172541/)  
   Relevance: wearable-derived glucose biomarkers, personalized glucose deviations, and glucose estimation.

2. **Bent B, Cho PJ, Wittmann A, et al. (2021). Non-invasive wearables for remote monitoring of HbA1c and glucose variability: proof of concept. _BMJ Open Diabetes Research & Care_, 9(1), e002027.**  
   DOI: [10.1136/bmjdrc-2020-002027](https://doi.org/10.1136/bmjdrc-2020-002027) · [Publisher full text](https://drc.bmj.com/content/9/1/e002027) · [PubMed Central full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8208014/)  
   Relevance: particularly important because the prospective cohort included 16 participants monitored for 8–10 days with CGM and wrist-worn wearable sensors. The study estimated HbA1c and glucose-variability metrics, so it overlaps with the dataset and broad application area of the present project.

3. **Miyakoshi T, Ito YM. (2024). Association of Blood Glucose Data With Physiological and Nutritional Data From Dietary Surveys and Wearable Devices: Database Analysis. _JMIR Diabetes_, 9, e62831.**  
   DOI: [10.2196/62831](https://doi.org/10.2196/62831) · [JMIR full text](https://diabetes.jmir.org/2024/1/e62831/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/39626230/)  
   Relevance: essential comparison because this paper analyzes physiological, nutritional, and glucose data from the BIG IDEAs Lab PhysioNet resource. It reports correlations, lag analyses, regression, and ANOVA. The present manuscript must explicitly distinguish its window construction, subject-specific analysis, temporal-stability assessment, and held-out personalized selection from this prior work.

4. **Phillips NE, Collet TH, Naef F. (2023). Uncovering personalized glucose responses and circadian rhythms from multiple wearable biosensors with Bayesian dynamical modeling. _Cell Reports Methods_, 3(8), 100545.**  
   DOI: [10.1016/j.crmeth.2023.100545](https://doi.org/10.1016/j.crmeth.2023.100545) · [Publisher full text](https://www.sciencedirect.com/science/article/pii/S2667237523001820) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/37671030/)  
   Relevance: individualized glucose dynamics, circadian patterns, physical activity, heart rate, and HRV.

5. **Digital biomarkers for interstitial glucose prediction in healthy individuals using wearables and machine learning. (2025). _Scientific Reports_, 15, 30164.**  
   DOI: [10.1038/s41598-025-14172-z](https://doi.org/10.1038/s41598-025-14172-z) · [Publisher full text](https://www.nature.com/articles/s41598-025-14172-z)  
   Relevance: multimodal wearable feature selection and personalized interstitial glucose estimation. Check the publisher page for the complete author list before formatting the reference.

6. **Cho P, Kim J, Bent B, Dunn J. (2026). BIG IDEAs Lab Glycemic Variability and Wearable Device Data (version 1.1.3). PhysioNet.**  
   DOI: [10.13026/aw6y-fc44](https://doi.org/10.13026/aw6y-fc44) · [PhysioNet dataset page](https://physionet.org/content/big-ideas-glycemic-wearable/1.1.3/)  
   Relevance: cite the exact dataset version used in the analysis. PhysioNet also requests citation of the original Bent et al. publication [1]. If your analysis used an earlier version, cite that version's DOI instead.

7. **STROBE Statement — Strengthening the Reporting of Observational Studies in Epidemiology.**  
   [STROBE checklist and guidance](https://www.strobe-statement.org/)  
   Relevance: reporting guidance for observational studies. STROBE is a reporting guideline, not a substitute for appropriate study design or statistical methods.

**Reference verification note:** Earlier exploratory searches surfaced purported 2026 papers on dynamic HRV and within-person/ between-person glycemic associations. Their exact bibliographic records were not independently verified in this drafting pass, so they have intentionally not been included as formal references. Do not cite them until their publisher records and full texts have been checked.

---

## Author checklist before submission

- [ ] Verify the exact dataset name, version, DOI, cohort size, and original protocol.
- [ ] Read and cite prior publications using the same dataset, especially the 2024 JMIR analysis.
- [ ] Confirm that the proposed novelty is not already covered by prior work.
- [ ] Finalize the feature list and definitions.
- [ ] Document synchronization, window boundaries, stride, and missing-data handling.
- [ ] Complete multiplicity and temporal-dependence sensitivity analyses.
- [ ] Define stability criteria before interpreting the final stability results.
- [ ] Use chronological calibration and held-out evaluation.
- [ ] Insert only verified numerical results and uncertainty estimates.
- [ ] Report null, negative, and inconsistent findings.
- [ ] Verify all references, DOI links, dataset terms, and ethics requirements.
- [ ] Ensure conclusions do not claim diagnosis of insulin resistance or clinical validation without appropriate evidence.
