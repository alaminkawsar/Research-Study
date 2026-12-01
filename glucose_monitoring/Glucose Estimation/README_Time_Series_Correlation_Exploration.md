# Correlation Analysis of Two Time Series with Different Sampling Rates

## 1. Objective

Develop a systematic experimental framework to investigate meaningful
relationships between two time series sampled at different rates,
compare analytical methods, and select approaches that are
scientifically defensible and useful for interpretation or prediction.

-   **Fast series (A):** 60 samples per minute = 1 sample/second (1 Hz).
-   **Slow series (B):** 1 sample every 5 minutes (300 seconds).
-   **Primary goal:** explore correlations, relationships, patterns,
    lags, and predictive value while retaining potentially meaningful
    local structure in A.
-   **Constraint discussed:** consecutive measured values in B may
    transition by at most approximately -3 to +3. Clarify whether this
    is a bound on the *difference between adjacent samples*, an absolute
    rate-of-change bound, or another domain-specific constraint before
    applying it as a modeling assumption.

> Important: interpolation estimates values between observations. It
> does not create additional measured information or independent
> observations.

------------------------------------------------------------------------

## 2. Data and Assumptions

### 2.1 Required input

Both datasets should contain:

-   Timestamp
-   Measured value
-   Optional quality/status flags
-   Optional activity, event, or contextual variables

Example files:

-   `fast.csv`: timestamp, value
-   `slow.csv`: timestamp, value

### 2.2 Sampling

-   Fast signal: nominally every 1 second.
-   Slow signal: nominally every 300 seconds.
-   Verify actual timestamp spacing, missing data, duplicate timestamps,
    time zones, clock drift, and acquisition delays.

### 2.3 Transition constraint for slow series

Investigate the stated transition limit:

\[ -3 `\le `{=tex}B\_{k+1}-B_k `\le 3`{=tex} \]

Check units and interpretation. If the bound applies per 5-minute
interval, it is not automatically equivalent to a per-second rate limit.
Do not impose a constraint on interpolated trajectories unless it is
physically or empirically justified.

------------------------------------------------------------------------

## 3. Data Quality and Preprocessing

Before analysis:

1.  Parse timestamps and sort chronologically.
2.  Confirm time zones and synchronize clocks.
3.  Inspect timestamp irregularities and actual sampling intervals.
4.  Identify duplicate timestamps.
5.  Identify missing samples and gaps.
6.  Identify outliers, sensor faults, saturation, and clipping.
7.  Check whether each measurement represents:
    -   an instantaneous sample,
    -   an interval average,
    -   an accumulated value,
    -   or a delayed measurement.
8.  Examine measurement units and scaling.
9.  Plot both series against time.
10. Plot the fast series at its native resolution.
11. Plot the slow series and mark the actual observations.
12. Document any filtering, exclusions, transformations, or corrections.

Do not silently fill large gaps. Define gap handling and report it.

------------------------------------------------------------------------

## 4. Exploratory Visualization

Create the following plots:

-   Fast signal alone at native 1 Hz.
-   Slow signal alone at native 5-minute resolution.
-   Both series on a common time axis (with appropriate scales).
-   Slow series with interpolated curves overlaid and actual slow
    measurements marked.
-   Fast signal divided into 5-minute windows, with each window shown or
    summarized.
-   Scatter plots of each candidate fast-series feature against B.
-   Correlation heatmap of fast-series features versus B.
-   Time-lagged correlation plots.
-   Rolling/segment-level plots where meaningful.
-   Residual plots for fitted models.

Use separate axes or normalized values where units and scales differ;
avoid misleading visual comparisons.

------------------------------------------------------------------------

## 5. Alignment Approaches

### Approach A --- Align using the original slow timestamps

Use only A values or features associated with actual B measurement
times. Depending on measurement semantics, extract A at the exact time,
or summarize a short window around that time.

**Pros:** avoids inventing B values.

**Cons:** may be sensitive to timestamp alignment and may miss
information in A between slow measurement times.

### Approach B --- Aggregate A into 5-minute intervals

Partition A into corresponding 5-minute windows and compute one or more
summaries per interval. Match those summaries with the original B
observations.

Use careful interval boundaries and define whether windows are:

-   left-closed/right-open,
-   centered,
-   aligned to clock boundaries,
-   or anchored to the B acquisition timestamps.

Possible summaries include:

-   Mean
-   Median
-   Standard deviation
-   Variance
-   Minimum
-   Maximum
-   Range (max - min)
-   Peak-to-peak amplitude
-   RMS
-   Mean absolute value
-   Quantiles/percentiles
-   Skewness
-   Kurtosis
-   Number of peaks/events
-   Peak amplitude
-   Peak duration
-   Time above/below thresholds
-   First and last value
-   Linear trend/slope
-   Trend residuals
-   Change in level
-   Derivative statistics
-   Autocorrelation features
-   Frequency-domain features
-   Wavelet features

**Pros:** simple, transparent, avoids interpolating B.

**Cons:** a single mean can discard local patterns, bursts,
oscillations, and dynamics.

### Approach C --- Interpolate B to a 1-second grid

Construct an estimated B curve at 1 Hz to align with A.

**Pros:** convenient for pointwise comparisons, plots, lag analysis, and
exploratory modeling.

**Cons:** estimated values are not measurements; interpolation can
smooth, distort, or invent trajectories; the effective information
content remains limited by B's original sampling rate.

Keep the original B measurements visible in plots.

### Approach D --- Feature-based alignment

Extract multiple features from A over the corresponding 5-minute
interval and compare each feature with B. This is often a strong
baseline and can preserve meaningful aspects of A without treating
interpolated B values as independent observations.

### Approach E --- Activity-informed modeling

If an activity, event, or contextual variable is known to drive B,
consider using it to model or explain B's within-interval trajectory.
Activity-informed interpolation or a state-space model may be more
meaningful than purely geometric interpolation. Avoid assuming causal
direction without evidence.

------------------------------------------------------------------------

## 6. Interpolation Methods to Experiment With

Use methods as alternatives, not as interchangeable truth. Compare their
behavior, assumptions, and robustness.

### 6.1 Linear interpolation

Connect adjacent measured points with straight segments.

\[ `\hat `{=tex}B(t)=B_k+ `\frac{B_{k+1}-B_k}{t_{k+1}-t_k}`{=tex}(t-t_k)
\]

**Useful when:** a simple piecewise-linear approximation is reasonable.

**Limitations:** assumes a constant rate between endpoints and can
underrepresent nonlinear dynamics.

### 6.2 Cubic spline interpolation

Fit piecewise cubic polynomials, usually with continuity of first and
second derivatives.

**Useful when:** a smooth trajectory is plausible.

**Limitations:** may overshoot, create artificial extrema, or produce
unrealistic values between observations.

### 6.3 PCHIP (shape-preserving piecewise cubic Hermite interpolation)

Shape-preserving cubic interpolation designed to reduce overshoot around
monotonic segments.

**Useful when:** smoothness is desired but artificial oscillations or
overshoot are undesirable.

**Limitations:** shape preservation does not establish the true
underlying trajectory; behavior depends on the data.

### 6.4 Akima interpolation

An interpolation approach using local slopes designed to produce
visually smooth curves and reduce some overshoot issues.

**Useful when:** a locally smooth curve is desired and spline artifacts
are a concern.

**Limitations:** still estimates unobserved values and requires
validation.

### 6.5 Smoothing spline

Fit a smooth curve that balances fidelity to the observed points and
smoothness rather than forcing the curve through every observation.

**Useful when:** B contains measurement noise and the goal is an
underlying trend.

**Limitations:** smoothing parameter selection matters; too much
smoothing can suppress real changes and too little can retain noise.

### 6.6 Polynomial interpolation (limited use)

Experiment with low-degree polynomials only as a diagnostic or in
well-justified settings.

**Risks:** high-degree global polynomials may oscillate strongly,
particularly near boundaries. Avoid high-degree polynomial interpolation
as a default.

### 6.7 Constrained interpolation

Investigate methods that impose physically justified constraints, such
as:

-   Value range constraints
-   Monotonicity over intervals known to be monotonic
-   Derivative/rate-of-change constraints
-   Maximum/minimum slope
-   Nonnegativity
-   Domain-specific constraints

The stated -3 to +3 transition bound must be correctly interpreted. A
bound on differences between sampled endpoints does not uniquely
constrain the within-interval curve. If it is a rate-of-change bound,
convert units appropriately and formulate the constraint in those units.

### 6.8 Activity-informed interpolation/modeling

If B depends on a known activity:

-   Include activity level and transitions as explanatory variables.
-   Consider activity-specific curve shapes.
-   Consider lagged activity effects.
-   Consider piecewise models around activity events.
-   Consider state-space/dynamic models.
-   Compare with purely time-based interpolation.

Do not infer causation from correlation alone.

------------------------------------------------------------------------

## 7. Correlation and Association Metrics

Calculate more than one metric when appropriate. Choose metrics based on
the relationship you expect and the data properties.

### 7.1 Pearson correlation

Measures linear association between paired values.

\[ r=`\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}`{=tex} \]

Use for linear relationships. It can be sensitive to outliers and does
not imply causation.

### 7.2 Spearman rank correlation

Measures monotonic association based on ranks. Useful when the
relationship is monotonic but not linear, or when distributions/outliers
make Pearson less suitable.

### 7.3 Kendall's tau

Rank-based measure of concordance. Consider when sample sizes or rank
relationships warrant it.

### 7.4 Robust correlation

Consider robust association methods when outliers or contamination are
present.

### 7.5 Correlation of changes/differences

Compare:

-   A and B levels
-   First differences
-   Changes over 5-minute intervals
-   Detrended series

This may help distinguish shared trends from associations in short-term
variation.

### 7.6 Partial correlation

If a known activity or confounder may influence both series, consider
partial correlation or regression adjustment, subject to appropriate
assumptions and data availability.

### 7.7 Nonlinear association

If the relationship is nonlinear, consider:

-   Scatterplots and nonlinear regression
-   Mutual information (carefully estimated)
-   Generalized additive models
-   Other domain-appropriate methods

Do not rely on a single nonlinear metric without validation.

------------------------------------------------------------------------

## 8. Fast-Series Feature Extraction per 5-Minute Window

Calculate a feature matrix for A, with one row per slow-series interval
and columns for features.

### 8.1 Time-domain features

-   Mean
-   Median
-   Standard deviation
-   Variance
-   RMS
-   Minimum
-   Maximum
-   Range
-   Peak-to-peak
-   Mean absolute value
-   Percentiles (e.g., 5th, 25th, 75th, 95th)
-   Skewness
-   Kurtosis
-   First value
-   Last value
-   Linear slope
-   Trend intercept
-   Residual variance from a trend fit
-   First-difference mean
-   First-difference standard deviation
-   Total variation
-   Number of threshold crossings
-   Number of local peaks
-   Peak height
-   Peak prominence
-   Peak duration
-   Time above threshold
-   Time below threshold
-   Burst/event count
-   Burst duration and intensity

### 8.2 Frequency-domain features

Depending on signal characteristics and window length:

-   FFT/periodogram power
-   Dominant frequency
-   Power in selected frequency bands
-   Spectral centroid
-   Spectral spread
-   Spectral entropy
-   Band-power ratios
-   Autocorrelation at selected lags

Account for sampling rate, windowing, leakage, stationarity assumptions,
and filtering.

### 8.3 Wavelet/time-frequency features

For signals with localized or transient patterns:

-   Wavelet coefficients
-   Scale-specific energy
-   Scale-specific variance
-   Wavelet entropy
-   Time-frequency energy summaries

Choose wavelets and scales based on signal characteristics and avoid
excessive feature selection without validation.

### 8.4 Feature selection and dimensionality

If many features are calculated:

-   Inspect feature-feature correlation.
-   Avoid redundant features where possible.
-   Use domain-informed selection.
-   Use regularized regression or carefully validated feature selection.
-   Do selection only within training folds when evaluating predictive
    performance.

------------------------------------------------------------------------

## 9. Cross-Correlation and Lag Analysis

Explore whether one series leads or lags the other.

### 9.1 Lag definitions

Define lag convention explicitly, for example:

-   Positive lag: A leads B (A's changes precede B's).
-   Negative lag: B leads A.

Use a consistent convention in code, plots, and documentation.

### 9.2 Lag analysis on aligned/interpolated data

Explore correlation at multiple lags, but remember interpolated B is
smooth and not newly observed. Report the interpolation method and lag
grid.

### 9.3 Lag analysis using interval-level features

For each A feature, investigate its association with B at:

-   Same interval
-   Previous intervals
-   Subsequent intervals

For example, lag steps may correspond to 5-minute increments. Also
consider smaller lags only if justified by the measurement process and
alignment assumptions.

### 9.4 Cross-correlation function (CCF)

Use a cross-correlation function to inspect the pattern of correlation
over a range of lags. Interpret carefully in the presence of trends,
autocorrelation, and nonstationarity.

### 9.5 Prewhitening and detrending

When appropriate, remove or model autocorrelation/trend from one or both
series before cross-correlation analysis. Document transformations and
their effects.

------------------------------------------------------------------------

## 10. Trends, Stationarity, and Spurious Correlation

Two trending series can correlate strongly even without a meaningful
direct relationship.

Explore:

-   Plotting and visual inspection
-   Linear or nonlinear detrending
-   First differences
-   Seasonal or periodic decomposition, if relevant
-   Stationarity diagnostics, where appropriate
-   Segment-specific analysis
-   Correlation of residuals after modeling trends
-   Comparison of raw-level and change-based correlations

Do not treat detrending as automatically correct: it can remove real
signal. Compare methods and justify them.

------------------------------------------------------------------------

## 11. Statistical Inference and Autocorrelation

### 11.1 Independence issue

A 1-Hz interpolated B series contains many repeated/estimated values
derived from a small number of original measurements. It does **not**
create 300 independent B observations per 5-minute interval.

Standard correlation p-values and confidence intervals may be overly
optimistic if autocorrelation and effective sample size are ignored.

### 11.2 Consider

-   Block bootstrap
-   Time-series-aware permutation methods
-   Effective sample size approximations
-   Autocorrelation-adjusted inference
-   Robust confidence intervals
-   Independent or held-out time periods for validation

Choose the inference method to fit the time-series structure and
research question.

### 11.3 Report

-   Correlation coefficient
-   Number of original slow observations
-   Time coverage
-   Interpolation method (if used)
-   Feature definition (if used)
-   Lag definition and lag selected
-   Confidence interval/inference method
-   Missing-data handling
-   Autocorrelation considerations

------------------------------------------------------------------------

## 12. Regression and Predictive Exploration

If the goal goes beyond descriptive correlation and includes prediction:

### 12.1 Simple regression

Regress B on one feature from A.

### 12.2 Multiple regression

Use multiple features from A to explain or predict B.

### 12.3 Nonlinear regression

Explore nonlinear relationships using methods appropriate to the data.

### 12.4 Regularization

Consider ridge, lasso, or elastic-net regression when many correlated
features are available.

### 12.5 Flexible models

Consider models such as generalized additive models or other
machine-learning models only if sample size and validation design
support them.

### 12.6 Dynamic models

Depending on the physical process:

-   Distributed-lag models
-   State-space models
-   Dynamic regression
-   Autoregressive models with exogenous features
-   System identification

Use the domain context to choose a model; avoid model complexity that
the number of slow observations cannot support.

### 12.7 Predictive validation

-   Use chronological train/test splits.
-   Avoid random splitting of highly autocorrelated time-series samples.
-   Consider rolling-origin or walk-forward validation.
-   Keep feature selection inside training data.
-   Compare against simple baselines.
-   Report out-of-sample metrics, not just in-sample correlation.

------------------------------------------------------------------------

## 13. Suggested Experiment Matrix

Run and document experiments systematically.

  --------------------------------------------------------------------------------------------------
  ID             Method                  B representation A representation  Metric/analysis
  -------------- ----------------------- ---------------- ----------------- ------------------------
  E01            Direct alignment        Original B       A at matched      Pearson/Spearman
                                                          timestamps        

  E02            Window aggregation      Original B       A mean            Pearson/Spearman

  E03            Window aggregation      Original B       A median          Pearson/Spearman

  E04            Window aggregation      Original B       A standard        Pearson/Spearman
                                                          deviation         

  E05            Window aggregation      Original B       A RMS             Pearson/Spearman

  E06            Window aggregation      Original B       A extrema/range   Pearson/Spearman

  E07            Window aggregation      Original B       A percentiles     Pearson/Spearman

  E08            Window aggregation      Original B       A trend/slope     Pearson/Spearman

  E09            Window aggregation      Original B       A peak/burst      Pearson/Spearman
                                                          features          

  E10            Window aggregation      Original B       A frequency       Pearson/Spearman
                                                          features          

  E11            Window aggregation      Original B       A wavelet         Pearson/Spearman
                                                          features          

  E12            Linear interpolation    Interpolated B   A at 1 Hz         Pearson/Spearman
                                         at 1 Hz                            

  E13            Cubic spline            Interpolated B   A at 1 Hz         Pearson/Spearman
                                         at 1 Hz                            

  E14            PCHIP                   Interpolated B   A at 1 Hz         Pearson/Spearman
                                         at 1 Hz                            

  E15            Akima                   Interpolated B   A at 1 Hz         Pearson/Spearman
                                         at 1 Hz                            

  E16            Smoothing spline        Smoothed B at 1  A at 1 Hz         Pearson/Spearman
                                         Hz                                 

  E17            Constrained             Constrained      A at 1 Hz         Association and
                 interpolation           estimated B                        constraint checks

  E18            Activity-informed       Activity-based B A or A features   Association/regression
                                         model                              

  E19            Lag analysis            Original B or    A/features        Lagged correlation
                                         estimated B                        

  E20            Detrended/differenced   Both transformed Both transformed  Correlation

  E21            Partial correlation     B                A feature(s),     Adjusted association
                                                          controls          

  E22            Regression              B                Feature matrix    Out-of-sample
                                                          from A            performance

  E23            Dynamic modeling        B                Features/lagged A Time-series validation
  --------------------------------------------------------------------------------------------------

This is an initial experiment catalog. Modify, extend, or remove
approaches based on the scientific question, signal characteristics, and
sample size.

------------------------------------------------------------------------

## 14. Interpolation Validation and Sensitivity Analysis

Because the true within-interval B trajectory is not observed, evaluate
sensitivity to the interpolation choice.

1.  Compare linear, cubic spline, PCHIP, Akima, and smoothing spline
    where appropriate.
2.  Plot each method over actual B observations.
3.  Check range violations and overshoot.
4.  Check derivative/slope behavior.
5.  Check any domain-specific constraints.
6.  Compare correlations and lag patterns across interpolation methods.
7.  Compare interpolation-based results with original-B interval-level
    feature analyses.
8.  Conduct sensitivity analyses using different smoothing parameters.
9.  Avoid choosing a method solely because it produces the largest
    correlation.
10. Prefer conclusions that are stable across reasonable methods or
    supported by domain-specific validation.

### Gap handling

Do not extrapolate beyond observed slow-series endpoints without
explicit justification. For long gaps, consider leaving values missing
or modeling the gap separately.

------------------------------------------------------------------------

## 15. Recommended Workflow

1.  Validate and synchronize timestamps.
2.  Inspect raw data and sampling quality.
3.  Plot both signals.
4.  Establish a direct-alignment baseline.
5.  Create A's 5-minute feature matrix.
6.  Correlate each feature with original B.
7.  Explore rank-based and robust correlation measures.
8.  Explore trend, difference, and detrended analyses.
9.  Explore lag relationships.
10. Interpolate B using multiple methods (linear, spline, PCHIP, Akima,
    smoothing spline as appropriate).
11. Compare interpolated-B correlations with interval-feature
    correlations.
12. Check interpolation artifacts and constraints.
13. Explore activity-informed models if activity data are available.
14. Explore regression/predictive approaches if the objective warrants
    them.
15. Use time-series-aware validation and inference.
16. Compare results across approaches.
17. Select the method based on scientific plausibility, stability,
    interpretability, and validation---not simply the largest
    correlation.
18. Document limitations and reproducibility details.

------------------------------------------------------------------------

## 16. Results Log Template

For each experiment, record:

-   Experiment ID
-   Date
-   Data version
-   Time range
-   Preprocessing
-   Alignment method
-   A feature/representation
-   B representation/interpolation method
-   Interpolation settings
-   Lag range and convention
-   Association metric
-   Correlation coefficient(s)
-   Number of original B observations
-   Number of aligned pairs
-   Confidence interval/inference approach
-   Train/test or validation setup (if applicable)
-   Visualizations
-   Findings
-   Limitations
-   Decision/next experiment

------------------------------------------------------------------------

## 17. Interpretation Guidelines

-   Correlation is not causation.
-   A high correlation may be driven by common trends, autocorrelation,
    confounding, or interpolation.
-   Interpolation creates estimates, not new measurements.
-   The slow series' original sample count governs how much independent
    temporal information is available about B.
-   Fast-series features can preserve local structure without pretending
    B was measured at 1 Hz.
-   The largest correlation is not necessarily the most meaningful
    result.
-   Favor domain plausibility, stability across methods, validation, and
    transparency.

------------------------------------------------------------------------

## 18. Initial Recommended Baselines

Begin with these three and expand:

1.  **Baseline 1:** A's 5-minute mean versus original B.
2.  **Baseline 2:** A's feature matrix (standard deviation, RMS, range,
    peaks, slope, and frequency features) versus original B.
3.  **Baseline 3:** A at 1 Hz versus B interpolated with PCHIP and cubic
    spline, with actual B measurements shown and interpolation
    sensitivity documented.

Then explore lag analysis, detrending, robust/rank correlations,
activity-informed methods, and validated regression/dynamic models.

------------------------------------------------------------------------

## 19. Final Selection Criteria

Choose a method that:

-   Matches the physical meaning of both measurements.
-   Preserves the fast series' potentially relevant local structure.
-   Makes reasonable assumptions about the slow series' within-interval
    behavior.
-   Avoids interpolation artifacts.
-   Is robust to plausible preprocessing and interpolation choices.
-   Accounts for time dependence and autocorrelation.
-   Has transparent limitations.
-   Produces reproducible results.
-   Supports the intended descriptive or predictive goal.

**Do not select an approach solely because it produces the highest
correlation coefficient.**
