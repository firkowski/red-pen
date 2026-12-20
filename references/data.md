# Data

Data analysis, statistics, experiment design, ML training and evaluation, and plots. For the analysis code, also read `code.md`. For a write-up of results, also read `writing.md`.

## Pin down first

- The question the analysis answers, and what decision or claim depends on it.
- Where the data came from, how it was sampled, and what one row represents.
- For experiments: the hypothesis, the outcome measure, and what was decided before seeing the data.

## Say directly

- Conclusions headed for decision-makers or publication that the analysis doesn't support: causal claims from observational data, a significant result that disappears under a correct test, cherry-picked subsets.
- Personal or sensitive data exposed or used carelessly.
- Numbers that look fabricated, mistyped or inconsistent with the source.

## What to check

### Draft: the core idea and approach

- The analysis actually answers the question asked.
- The method fits the data and question (the kind of test or model, the comparison being made).
- The design can support the intended claim (an experiment for a causal claim, enough data for the effect size).
- For ML: the split strategy matches how the model will be used, and a sensible baseline exists.

### Standard adds

**The data**
- Missing values: how many, where, how handled. Dropping rows can bias the result.
- Duplicates, impossible values, outliers, unit or scale mismatches between sources.
- Leakage: outcome, future or test information in the features or preprocessing (scaling or imputing before splitting).
- Time ordering: shuffled time series, joins on timestamps from different clocks.
- Selection: survivorship, non-response, filtering on the outcome.

**Statistics**
- The test's assumptions hold: paired vs unpaired, independence (repeated measures, clusters), distributions, equal variances, counts or proportions treated as continuous.
- Multiple comparisons without correction or a pre-registered primary outcome.
- Effect sizes and confidence intervals alongside p-values; statistical vs practical significance.
- p-values interpreted correctly; a non-significant result isn't evidence of no effect.
- Power: can the study detect the effect it's looking for?
- Confounding, Simpson's paradox, regression to the mean, collider bias.
- Causal language backed by a design that supports it.
- Regression: coefficient interpretation, multicollinearity, extrapolation, residuals.

**Experiment design**
- Control or comparison condition, randomization, blinding where it matters.
- Built-in confounds: order effects, operator or batch differences, time of day.

**ML evaluation**
- No overlap between splits; no tuning on the test set.
- Metrics that fit the problem: accuracy on imbalanced classes, averages hiding poor performance on small groups, calibration when probabilities matter.
- Variance across seeds and splits before claiming an improvement.
- Distribution shift between training data and deployment.

**Plots:** labelled axes with units, honest ranges (no exaggerating truncated axes), consistent scales across compared panels, defined error bars, and a plot that supports the claim made about it.

### Strict adds

- Reproducibility: seeds, software versions, data versions, a clear path from raw data to every reported number.
- Every number in tables and text matches the analysis output, with consistent rounding.
- Plots publication-ready: readable fonts, colour-blind-safe palettes, legends, captions with n.
- Assumption checks reported, sensitivity analyses for key choices, limitations stated.

## Checks you can run

- Recompute a key number from the raw data or reported values.
- Count rows before and after each filter or join.
- Check group sizes and balance.
- Rerun with another reasonable choice (another test, with and without outliers) and see if the conclusion survives.
- Simulate data under the null and run their pipeline on it. A "significant" result on noise points to a bug or leakage.

## Re-reviews

Diff the analysis code or notebook, then rerun from the earliest changed step. A change in cleaning or preprocessing affects every downstream number, so check that the reported results were regenerated rather than left from the old run.

## Example hints

- "Are these two measurements from the same subjects?"
- "How many comparisons did you run before this one came out significant?"
- "Was the scaler fit before or after the train-test split?"
- "What would this plot look like if the effect were zero?"
- "Does the design let you say 'causes' here?"
- "What's n for each bar?"

## Skeleton

An analysis plan with the key choices left blank: question, outcome measure, comparison, then "test: ___ (given paired measurements)", "handling of missing values: ___".

## Plan review

The question, outcome measure, comparison, test, handling of missing data and outliers, and what result would change their mind, all before running anything.

## Sources

- Docs for the library and function they used (scikit-learn's "Common pitfalls and recommended practices", statsmodels or R docs for the test).
- The original paper or a standard text for the method (Gelman and Hill for regression; Hernán and Robins, *Causal Inference: What If*, for causal claims).
- Known pitfalls: the ASA statement on p-values (Wasserstein and Lazar, 2016); Kaufman et al., "Leakage in data mining" (2012); Cumming, Fidler and Vaux, "Error bars in experimental biology" (2007).
- Reporting guidelines where they apply: CONSORT, STROBE, TRIPOD.

## Fast mode

Examples: plot styling, reshaping data, loading boilerplate, formatting tables. Still flag any change that affects the numbers.
