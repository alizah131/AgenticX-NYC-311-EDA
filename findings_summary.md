---
title: "Is the Bronx slower at fixing street lights?"
subtitle: "NYC 311 requests, October 2013"
---

## 1. Headline claim

**The data does not establish that the Bronx is slower than Brooklyn at handling street-light requests.** The apparent gap rests largely on records with impossible timelines: they were "closed" before they were created.

## 2. Why this is unexpected

A standard dashboard would show that 43% of Bronx requests were closed within 3 days, against 69% in Brooklyn. That is a gap of 26 points, and it looks like a clear service problem. Yet 43% of the Bronx requests carry a close date earlier than their creation date, against 18% in Brooklyn.

## 3. Evidence

We studied 5,049 street-light requests created 4 to 23 October in the five boroughs.

| How the impossible records are read | Bronx minus Brooklyn (95% interval) |
|---|---|
| As not closed | -26 points (-29 to -22) |
| Left out | -8 points (-12 to -5) |
| As already handled | -1 point (-3 to +2) |

For the last row, the rates are 86% in the Bronx and 87% in Brooklyn.

Among requests with a valid close date, the median time to close is 0 days in both boroughs. The means are 0.61 and 0.35 days, and the middle half runs from 0 to 1 day in the Bronx (n=506) and is 0 days in Brooklyn (n=1,002). These figures ignore every request without a valid date, so they flatter both.

**Manhattan is different.** It trails Brooklyn under all readings, by about 15 points or more in the main analysis. We noticed this after looking at the data, so treat it as a lead to check.

## Patterns that did not hold up

- **"Weekend requests are closed faster."** The raw gap is 9 points. Comparing the same complaint types, it is about 1 point. Police complaints, which close quickly, make up 31% of weekend requests and 12% of weekday ones.
- **"The Bronx is slower overall."** The raw gap of about 10 points shrinks to about 2 when complaint types are matched.

## 4. Could the collection process explain it?

| Check | Result |
|---|---|
| Missing data | The impossible records are far more common in the Bronx. This drives the gap. |
| Reporting lag | No street-light closure is dated after 25 October. Using only requests up to 18 October, the Bronx gap is -29 (not closed), -12 (left out) and -3 (handled). |
| Change over time | The first few days (4 to 6 October) have almost no impossible records. Dropping any one week leaves the gap large under "not closed" and small under "handled". |
| Category mix | Matching the type of light fault barely changes the gap. |
| Survivorship | Times based only on closed requests hide the unresolved ones. |
| Duplicates and batches | There are no exact duplicates. Keeping one request per location changes little. Most earlier close dates fall on Wednesday to Friday, especially Friday, which suggests batch processing. |

## 5. Caveats and next step

- **We do not know what these records mean.** They may be new reports of a fault that was already fixed, or a date entry error. Nearly all are still marked "Pending", which argues against counting them as fixed.
- The result is sensitive to the time window: leaving the records out gives a gap just below or just above our 10-point threshold.
- This is one month of one extract from 2013. It says nothing about service today.
- Our hypotheses were written after a first look at the data, so they are not a true advance registration.

**Next step:** ask the Department of Transportation what a "Pending" request with an earlier close date means. Until then, do not rank the Bronx on this measure. Then repeat the test on a different month, including the Manhattan lead.
