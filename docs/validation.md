# Veritas validation and receipt coverage

Veritas publishes **post-session validation receipts** for recorded sessions, including misses. The archive is an audit trail but not a complete, method-identical daily time series. Live current-day bands require an eligible trial or subscription.

Public archive: <https://aionanalytics.in/veritas/validation>

## Rolling scorecard and historical audit - 14 November 2026

The [current model page](https://aionanalytics.in/models/veritas) loads up to 30 completed trading sessions per selected index from the public receipt feed. A dynamically displayed rolling sample is not a post-calibration or independently validated accuracy cohort.

Keep the tests distinct:
- Reference-price inside the predicted band, which is **not** whole-window range containment
- Asserted directional outcomes for BULLISH and BEARISH calls
- NEUTRAL outcomes with their own eligibility
- Receipt-specific minute-test results, not full-range containment
- Missing, unverified and published-but-unscored results, excluded from scored denominators

The current rolling receipts do not provide the opening-window low/high needed for full-range containment, so that test is labelled **Not measured**. The [separate historical containment audit](https://aionanalytics.in/veritas/historical.html#containment) preserves its own definitions. A [13 November correction](https://aionanalytics.in/veritas/historical.html#correction) preserves superseded results alongside corrected eligibility counts.

The method changed during October 2026. Compare results only within the same method version; a rolling sample is not evidence of guaranteed future out-of-sample performance.

## What a receipt documents

A dated receipt can record the pre-open lower/upper band, the reported centre, direction and reliability, observed opening-window data, and separately scored range and direction outcomes. Read exact fields and judging rules from the dated receipt or its method version rather than assuming a universal definition.

The **8 November 2026 audit** identified **104 linked receipt files**, including the previously unlinked **26 June 2026** file. **66** linked receipts carry Day labels and **38** do not. Day labels are not the authoritative receipt count or number of eligible sessions.

The archive has **56 missing calendar dates from 24 July through 17 September 2026**, between the 23 July and 18 September receipts. This count **includes non-trading days**; it is not 56 missed trading sessions.

## Timing and method changes

The website states that bands are published by **08:55 IST** on trading days; the band refers to the **09:15 - 09:30 IST opening window** and is validated after that window closes. Publication times are targets, not a guarantee of delivery or a complete daily receipt archive.

Validation criteria changed over time. The **13 October 2026** revision affected centre/direction interpretation and the **14 October** revision changed first-window candle scoring. Historical comparisons must separate incompatible cohorts, identify exact observation windows, and report dated numerators, denominators and exclusions; archived receipts must not be silently rescored.

## Correction record: withdrawn headline figures

In the **8 November 2026 audit**, earlier headline figures (approximately 72% coverage and 84% STRONG directional accuracy) could not be reproduced over a single comparable public cohort, because their population, numerator, denominator and date range were not documented. They were **withdrawn** and must not be represented as established results. No measured accuracy rate is asserted. This note is kept so the correction stays on the record.

## How to interpret a validation result

- A generated forecast, successful relay, user-visible band, scored outcome and public receipt are separate states.
- Preserve misses, missing sessions, method revisions and publication gaps in any quantitative assessment.
- Score interval coverage and directional correctness separately; a weak or neutral direction does not establish a trade signal.
- Compare like-for-like date and index cohorts; do not silently pool incompatible scoring methods.
- No empirical accuracy or investment-return guarantee is asserted.

The forecasting methodology is proprietary and not published; this documentation describes the public validation record only. Research information only; **not investment advice**.
