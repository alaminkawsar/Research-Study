# Paper 3 Reading Guide

## Paper

**Phillips NE, Collet T-H, Naef F. (2023). _Uncovering personalized glucose responses and circadian rhythms from multiple wearable biosensors with Bayesian dynamical modeling._ Cell Reports Methods, 3(8), 100545.**

- Published: August 28, 2023
- DOI: https://doi.org/10.1016/j.crmeth.2023.100545
- Publisher full text: https://www.sciencedirect.com/science/article/pii/S2667237523001820
- PubMed Central full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC10475794/
- PubMed record: https://pubmed.ncbi.nlm.nih.gov/37671030/
- Authors' code and data: https://github.com/naef-lab/MultiSensor
- Zenodo archive: https://doi.org/10.5281/zenodo.8028677

**Why this is Paper 3:** This study is highly relevant to your broader research vision because it models individual glucose dynamics and integrates food intake, circadian rhythms, physical activity, heart rate (HR), and heart-rate variability (HRV). It is not the same PhysioNet cohort you are analyzing. It uses a separate study of 25 participants monitored for 14 days.

**Purpose of this guide:** Understand how the authors personalize physiological/glucose models, what they mean by individual parameters, how their Bayesian dynamical approach differs from your correlation-based feature selection, and what research questions remain relevant to your project.

---

# 1. Why this paper matters to your project

This paper is important because it demonstrates that personalization can mean much more than selecting the feature with the largest correlation for each person.

The authors learn individual-specific parameters describing:
- Glucose response kinetics after food and drink intake.
- Circadian patterns in baseline glucose.
- Circadian patterns in physical activity and cardiovascular signals.
- Relationships between physical activity, HR, and HRV.
- How activity, HR, and HRV may contribute to glucose dynamics.

Their approach uses a mathematical dynamical model and Bayesian inference to estimate personal parameters and uncertainty.

**Main lesson:** Personalized metabolic monitoring could potentially track changes in interpretable physiological parameters over time, rather than relying only on correlations or a single prediction score.

However, the study does not establish a clinically validated metabolic-health index or diagnose insulin resistance.

---

# 2. Study design and participants

## 2.1 Cohort

The authors monitored **25 participants for approximately 14 days** in free-living conditions.

Reported participant characteristics:
- 16 men and 9 women.
- Mean age: 33.0 years (SD 11.0).
- Mean BMI: 22.7 kg/m² (SD 2.8).
- Mean systolic blood pressure: 117.6 mmHg (SD 11.4).
- Mean diastolic blood pressure: 75.3 mmHg (SD 7.9).

The cohort was generally young and healthy. One participant had a previous diagnosis of diabetes but was managed with lifestyle measures rather than glucose-lowering medication; that participant also had hypertension treated with perindopril.

**Why this matters:** This is a different cohort and dataset from your 16-person BIG IDEAs Lab/PhysioNet dataset. Do not describe the Phillips study as using your dataset. It provides a methodological comparison, not a direct reanalysis of the same participants.

## 2.2 Data collection

The study combined:
- Continuous glucose monitoring.
- Food and drink intake recorded in a smartphone application.
- Physical activity.
- Heart rate.
- Heart-rate variability.

Participants recorded food and drink consumption using the myCircadianClock application. Ingestion events were time-stamped, with adherence to the study's meal-recording criterion reported as above 83% for all participants.

## 2.3 Sensors and sampling

The study used:
- **Abbott FreeStyle Libre Pro CGM**, recording interstitial glucose every 15 minutes for approximately two weeks.
- Wearable measurement of physical activity, HR, and HRV.
- Smartphone-based recording of meal and drink events.

Five participants wore two CGM sensors on different arms to assess consistency of inferred model parameters between sensors.

Read the full Methods and supplementary methods for exact wearable hardware, preprocessing, sampling, and the definition of each HRV measure.

**Important comparison with your project:** Your dataset has CGM observations every five minutes, whereas this study used a 15-minute CGM interval. The temporal resolution, wearable modalities, and analysis objectives are therefore different.

---

# 3. What problem were the authors trying to solve?

The authors wanted to understand how glucose dynamics vary between people and how those dynamics relate to:
- Meal and drink ingestion.
- Time of day and circadian rhythms.
- Physical activity.
- Heart rate.
- Heart-rate variability.

They were not simply asking whether HR or HRV correlates with glucose. They wanted to infer interpretable personal parameters describing how the physiological system evolves over time.

Their central methodological idea was to build a parsimonious mathematical model with interpretable components and fit it separately for each participant using Bayesian inference.

---

# 4. The three-model framework

The authors built three successive models. Understand the difference between them before interpreting the results.

## Model 1 — Glucose, ingestion events, and circadian rhythm

This model describes glucose dynamics using:
- Meal and drink events as external perturbations.
- A 24-hour circadian baseline component.
- A dynamical response describing how glucose rises and returns toward baseline.
- Random fluctuations and measurement noise.

### Important personalized parameters

**Glucose response half-time**

This describes how quickly glucose returns toward baseline following a standardized modeled increase. The paper defines the parameter through the model-predicted time to return halfway after a standardized increase of 1 mmol/L.

**Circadian glucose amplitude and phase**

The model includes a 24-hour sinusoidal component. Its amplitude and peak timing can differ between individuals.

### Main findings

- Slower glucose decay kinetics were associated with larger postprandial glucose spikes.
- Some individuals showed a substantial circadian rhythm in baseline glucose.
- The amplitude and timing of these patterns differed between participants.

**Why it matters:** The authors produce interpretable personal parameters, not merely a list of correlations. A future monitoring system could investigate whether such parameters change within the same person over time.

## Model 2 — Physical activity, HR, HRV, and circadian rhythm

This model describes the relationships among:
- Physical activity.
- Heart rate.
- Heart-rate variability.
- Circadian patterns.

The authors investigated how much activity and time of day could explain HR and HRV variation.

### Main findings

- Circadian rhythm and physical activity explained approximately **40%–65% of HR variance** across participants.
- The variance explained for HRV was more heterogeneous, approximately **20%–80%**.
- The relationship between HR and HRV differed substantially between individuals.
- In one example, HR explained substantial additional HRV variation; in another participant, adding HR provided little improvement.

**Why it matters:** The same wearable feature does not necessarily behave the same way in every person. It also shows that activity and circadian context can be important when interpreting HR and HRV.

## Model 3 — Integrating glucose, ingestion, activity, HR, HRV, and circadian rhythm

This model connects the glucose model with the physical/heart activity model.

The authors first estimated the activity/heart model parameters and then fixed those parameters at their posterior mean values to simplify the final model. They added three parameters representing the influence of:
- Physical activity on glucose.
- HR on glucose.
- HRV on glucose.

These coefficients were allowed to be positive, negative, or zero.

### Main findings

- The modeled effect of physical activity on glucose was generally negative.
- The modeled effect of HR was generally positive.
- The modeled effect of HRV was typically close to neutral.
- Adding physical activity, HR, and HRV explained up to **15% additional glucose variability in some participants**, although the improvement was modest for most participants.

The authors also observed that exercise could coincide with glucose increases in some periods. They investigated this apparent discrepancy with simpler models and discussed the combined influences of activity and HR.

**Interpretation caution:** Model coefficients describe relationships within the specified model. They do not prove that physical activity or HR causally changes glucose in the direction of the estimated coefficient.

---

# 5. How did the authors personalize the analysis?

This is one of the most important sections for your research.

The authors:
1. Fit the model separately for each participant.
2. Used Bayesian inference to estimate participant-specific parameters.
3. Used Markov chain Monte Carlo (MCMC) to sample parameter posterior distributions.
4. Reported uncertainty for each individual's inferred parameters.
5. Compared parameter distributions across individuals.

Their model is based on a linear Gaussian state-space framework, with stochastic differential equations describing the time evolution of latent physiological variables. A Kalman-filtering framework is used for likelihood evaluation, and Hamiltonian Monte Carlo is used for posterior sampling.

### What is being personalized?

| Personalized quantity | Meaning |
|---|---|
| Glucose response half-time | How quickly modeled glucose returns toward baseline |
| Circadian glucose amplitude | Strength of the modeled daily glucose rhythm |
| Circadian glucose phase | Time of day of the modeled rhythm's peak |
| HR/activity relationship | Individual response of HR to activity and circadian patterns |
| HRV dynamics | Individual variability and relationships with activity/HR |
| Activity/HR/HRV effects on glucose | Model-specific coefficients linking these signals to glucose |

### Important distinction from your work

This is **personalized parameter estimation**, not conventional personalized feature selection.

They did not simply calculate a correlation matrix and choose the highest-correlating physiological feature for each participant. They specified a mechanistic/statistical model and inferred individual parameters from time-series data.

This is an important distinction when describing the literature.

---

# 6. Statistical and computational methods to understand

While reading the Methods and Supplementary Methods, pay attention to:

- Linear Gaussian state-space models.
- Stochastic differential equations (SDEs).
- Latent physiological states.
- Kalman filtering.
- Bayesian parameter estimation.
- Prior distributions.
- Markov chain Monte Carlo (MCMC).
- Hamiltonian Monte Carlo (HMC).
- Posterior uncertainty.
- Bayesian Information Criterion (BIC) for model comparison.
- Variance explained and cross-correlation analyses.

You do not need to implement this full model for your current study. The immediate value is to understand what makes their personalization framework different from correlation-based feature selection.

The authors' implementation is available in the MultiSensor GitHub repository, which includes three model workflows and tutorials.

---

# 7. What are the limitations?

## 7.1 Limitations explicitly stated by the authors

The Discussion identifies important limitations:

1. **Young and generally healthy cohort:** The population was not a diverse clinical cohort.
2. **Lack of clinical metabolic measurements:** The study lacked more detailed health information and standard clinical metrics such as HbA1c.
3. **Small-scale methodological study:** The authors focused on demonstrating a modeling framework and individual differences rather than relating the inferred parameters to good or poor health outcomes.
4. **Linear dynamical model:** The model may not capture more complex physiological phenomena, such as changes in hepatic glucose production during prolonged exercise.
5. **Need for larger and more diverse cohorts:** The authors suggest future studies should relate personal parameters to lifestyle, environmental, or genetic factors.
6. **Future clinical relevance:** The authors suggest investigating whether individuals who benefit from adding activity and heart signals to glucose modeling can be identified in advance.

## 7.2 Additional questions for your critical appraisal

These are questions to investigate, not automatically confirmed weaknesses:

- How sensitive are inferred parameters to the chosen model structure and prior distributions?
- How well do parameters reproduce when estimated from different subsets of the same participant's days?
- How stable are personal parameters over longer periods?
- Can the method distinguish a real physiological change from changes in sleep, activity, meals, illness, or device quality?
- How would the model perform in people with prediabetes or type 2 diabetes?
- How do inferred parameters relate to repeated HbA1c, fasting insulin, HOMA-IR, or lipid measurements?
- Does the model generalize to a new participant without a substantial calibration period?
- How robust are the results to missing wearable measurements and inaccurate meal logs?

The paper is a methodological demonstration. It does not establish that its personal parameters are validated metabolic-health biomarkers.

---

# 8. What can you learn for your research?

## Insight A — Personalization can be more than selecting a feature

Your current approach identifies physiological features associated with CGM for each person. Phillips et al. show a different route: infer interpretable parameters that describe personal glucose and physiological dynamics.

This suggests two possible future directions:
- Personalized feature selection, which is your current project.
- Personalized physiological parameter estimation, which could be a later extension.

Do not try to implement both at once with your current small dataset.

## Insight B — Context matters when interpreting wearable signals

HR and HRV are influenced by physical activity and circadian rhythms. If a feature is associated with CGM, the association may partly reflect time of day, activity, meals, or other context.

For your current dataset, consider whether activity and time-of-day features should be included as contextual variables or examined in sensitivity analyses.

## Insight C — Individual variability is a substantive result

The authors found substantial between-person differences in HRV predictability and personalized glucose parameters.

This supports investigating heterogeneity rather than relying only on pooled correlations.

However, your study should distinguish:
- Between-person differences: why participants differ from one another.
- Within-person associations: how a person's physiology and CGM vary together over time.

## Insight D — Interpretability may be valuable for future metabolic monitoring

A future system might track:
- Personal physiological baseline.
- Changes in recovery or activity patterns.
- Personal glucose-response dynamics.
- Circadian patterns.
- Changes relative to a personal calibration period.

These would be candidate monitoring features, not clinical diagnoses.

## Insight E — Clinical validation is still missing

The authors explicitly note the absence of HbA1c and other standard clinical health metrics.

This is directly relevant to your long-term goal. Your future clinical study could collect repeated HbA1c, fasting glucose, fasting insulin, lipid profile, and other clinically appropriate measures to investigate whether wearable-derived personal parameters correspond to meaningful metabolic changes.

---

# 9. How does this paper differ from your current project?

| Dimension | Phillips et al. (2023) | Your current/proposed project |
|---|---|---|
| Dataset | Separate study; 25 participants | BIG IDEAs Lab PhysioNet cohort; 16 participants |
| Duration | Approximately 14 days | Approximately 9 days |
| CGM interval | 15 minutes | 5 minutes |
| Population | Generally young and healthy | Cohort characteristics per BIG IDEAs Lab |
| Wearable signals | Physical activity, HR, HRV | Empatica E4 signals available in your dataset; specify those used |
| Food data | Time-stamped ingestion logs | Verify availability/use in your analysis |
| Main objective | Personalized glucose and physiological dynamics | Subject-specific physiological–CGM associations |
| Main method | Bayesian dynamical/state-space modeling | Feature extraction and Spearman association analysis |
| Personalization | Individual model parameters | Individual feature selection proposed |
| Circadian modeling | Explicit 24-hour components | Not currently a primary analysis |
| Temporal stability | Not the main stated objective; verify any robustness analyses | Explicit short-term stability analysis proposed |
| Clinical index validation | No HbA1c or standard clinical metrics in this study | Not available in current PhysioNet analysis |
| Main contribution | Interpretable personalized dynamical parameters | Reproducibility and selection of personalized physiological features |

The methods are different enough that this paper does not duplicate your current analysis. However, it establishes that personalized glucose dynamics and interindividual physiological heterogeneity are already important research topics.

---

# 10. Candidate research gaps relevant to your project

These are possible extensions to investigate across the literature. Do not claim that they are entirely unexplored based on this paper alone.

## Candidate gap A — Feature selection versus parameter estimation

The authors infer personal parameters from a specified dynamical model. Your work could investigate whether a transparent feature-selection method identifies stable physiological summaries for each person.

Potential question:

> Can a stability-aware feature-selection approach identify a small, interpretable set of physiological features for each individual that replicates in later observations?

## Candidate gap B — Temporal reproducibility of personalized parameters/features

The authors estimate personalized parameters over the recording period. Your proposed work could explicitly test how feature selection changes when calibration periods are varied.

Potential question:

> Does a feature selected in an early calibration period remain associated with CGM in a later period?

This is short-term reproducibility with your current nine-day data, not long-term biomarker stability.

## Candidate gap C — Window duration and feature representation

Your 15-, 20-, and 30-minute windows can test how feature-aggregation duration influences subject-specific associations.

Potential question:

> Does each participant have a preferred physiological aggregation window, and does that choice replicate in later data?

The value of this analysis must be demonstrated beyond reporting which window has the largest training correlation.

## Candidate gap D — Clinical relevance of personalized features

Phillips et al. explicitly lack standard clinical metabolic metrics.

Your future study could investigate whether wearable-derived personal features or model parameters relate to repeated clinical measurements.

Potential question:

> Do longitudinal changes in personalized wearable features correspond to changes in clinically measured metabolic health?

This requires a new longitudinal clinical dataset; the current PhysioNet data cannot answer it.

## Candidate gap E — Context-aware personalized monitoring

Because activity and circadian rhythms influence HR and HRV, your future framework could evaluate whether contextual information improves interpretation of physiological–glucose associations.

Potential question:

> Are subject-specific wearable–CGM associations still present after accounting for activity and time-of-day context?

This is a possible sensitivity analysis if the required data are available and sufficiently reliable.

---

# 11. Questions to answer after reading

1. What is the key difference between personalized feature selection and personalized parameter estimation?
2. Why did the authors build three separate but connected models?
3. What does the glucose response half-time represent?
4. Why is the 24-hour circadian component included?
5. Why does activity explain a substantial portion of HR variance?
6. Why is HRV predictability more heterogeneous between individuals?
7. Why did the authors fix some Model 2 parameters before fitting Model 3?
8. What does “up to 15% additional glucose variability explained” mean, and why should it not be interpreted as a 15% improvement for everyone?
9. Why is the absence of HbA1c and other clinical measurements important for your long-term research goal?
10. What would you need to demonstrate before calling a wearable-derived personal parameter a metabolic-health biomarker?

---

# 12. Your reading worksheet

## Paper summary

- Main research question:
- Cohort and participant characteristics:
- Monitoring duration:
- CGM device and sampling interval:
- Wearable signals:
- Food-intake measurement:
- Model 1 purpose:
- Model 2 purpose:
- Model 3 purpose:
- Bayesian inference method:
- Personalized parameters:
- Main findings:

## Critical appraisal

- Strongest methodological contribution:
- Most important author-stated limitation:
- Additional limitation or open question:
- How is personalization implemented?
- Does the paper select features or estimate model parameters?
- How is uncertainty represented?
- Are parameters evaluated across separate time periods?
- Are clinical metabolic outcomes available?
- What is the difference from my current pipeline?

## Candidate extension

- Candidate research gap:
- Evidence from the paper:
- Evidence that might contradict the gap:
- Analysis possible with my current dataset:
- Additional data required:
- What result would support the extension?
- What claim would be too strong?

## One-paragraph reading summary

Complete this template:

> Phillips et al. (2023) studied 25 generally healthy participants over approximately 14 days, combining CGM, meal logs, physical activity, HR, and HRV. They developed three connected Bayesian dynamical models to infer personalized glucose-response, circadian, and activity/heart parameters. Their results showed individual variation in glucose kinetics and circadian patterns; activity and circadian rhythms explained 40%–65% of HR variance, while HRV predictability varied substantially. Adding activity, HR, and HRV explained up to 15% additional glucose variability in some participants, with modest gains for most. The authors noted the lack of standard clinical metrics such as HbA1c, the healthy and relatively young cohort, and limitations of a linear dynamical model. My study differs by [specific verified differences] and will investigate [specific feature-selection/reproducibility question]. The current dataset cannot establish [clinical metabolic-health claim].

---

# 13. Practical implications for your four research milestones

### Milestone 1 — Finalize association results
- Clearly distinguish your Spearman association approach from Bayesian dynamical modeling.
- Report subject-specific signed correlations and uncertainty.
- Check whether activity and time-of-day context may influence selected associations.
- Avoid interpreting associations as causal effects.

### Milestone 2 — Temporal stability
- Examine whether subject-specific feature associations replicate across chronological segments.
- Report changes in direction and magnitude.
- Distinguish short-term reproducibility from long-term stability.

### Milestone 3 — Personalized feature selection
- Compare universal, personalized, and hybrid selection.
- Consider stability-aware selection as a candidate method.
- Use calibration-only feature selection and normalization.
- Evaluate on later, untouched data.
- Do not claim superiority unless held-out comparisons support it.

### Milestone 4 — Future clinical study
- Collect repeated clinical measures such as HbA1c, fasting glucose and insulin, and lipid profile, where appropriate.
- Record lifestyle and contextual variables.
- Investigate whether personal wearable features or dynamical parameters track clinical changes.
- Validate any proposed metabolic-health index before clinical interpretation.

---

# 14. Key lessons to retain

1. Personalized glucose modeling is already established; your novelty cannot simply be “personalization.”
2. Personal parameter estimation and personalized feature selection are different research methods.
3. HR and HRV need contextual interpretation because activity and circadian patterns influence them.
4. Individual physiological variability can be scientifically important even when a universal relationship is weak.
5. The paper's up-to-15% additional explained glucose variability was not a uniform improvement across participants.
6. The study did not validate its inferred parameters against HbA1c or a comprehensive metabolic-health index.
7. Your strongest immediate opportunity remains rigorous subject-specific feature selection and short-term temporal reproducibility.
8. Your long-term opportunity is to connect validated personalized wearable patterns with repeated clinical metabolic measurements.

---

# 15. Source and citation

Phillips NE, Collet T-H, Naef F. Uncovering personalized glucose responses and circadian rhythms from multiple wearable biosensors with Bayesian dynamical modeling. *Cell Reports Methods*. 2023;3(8):100545.

- DOI: https://doi.org/10.1016/j.crmeth.2023.100545
- Publisher: https://www.sciencedirect.com/science/article/pii/S2667237523001820
- PubMed Central: https://pmc.ncbi.nlm.nih.gov/articles/PMC10475794/
- PubMed: https://pubmed.ncbi.nlm.nih.gov/37671030/
- Code and study data: https://github.com/naef-lab/MultiSensor
- Zenodo archive: https://doi.org/10.5281/zenodo.8028677

---

## Suggested next action

Read the paper's Introduction, Results (especially the three-model framework), Discussion, and STAR Methods. Then inspect the GitHub repository's overview and tutorials to see how the models are implemented.

**The most important question to carry forward:**

> Can personalized physiological features selected from wearable data be shown to remain reproducibly associated with CGM over subsequent time periods, and could such features later complement interpretable personal parameters and clinical measurements in a metabolic-health monitoring system?

This is a candidate research direction. Compare it with the remaining literature before making a first-ever or novelty claim.
