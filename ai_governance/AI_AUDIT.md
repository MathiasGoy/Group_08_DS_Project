# AI_AUDIT.md - Catch and Correct report

Group: Esteban Frappier, Mathias Goy, Loan Lu-chi-vang, Reyane Maki Omar
AI tool: Claude (Anthropic), used as an assistant for data exploration, method checks, code and report drafting.

Each entry gives the AI output, the flaw, its root cause, how it was detected, the fix and how the fix was verified. The rule of the course asks for at least one entry written by each member: the column "Author" must be filled by the member who writes or takes over the entry.

| # | Topic | Flaw type | Caught by | Author |
|---|---|---|---|---|
| 1 | Target encoding of `sector_id` | Data leakage (cross-validation) | Mathias | Mathias Goy |
| 2 | Coded value 6 of the stability indices | Wrong preprocessing assumption | Claude, when checking our proposal | Mathias Goy |
| 3 | Confidence intervals by bootstrap on seasons | Invalid statistical procedure | Claude, when planning the code | Reyane Maki Omar |
| 4 | RF2 data set described as resampled | Unverified claim about the data | Claude, when reading the article | Loan Lu-chi-vang |
| 5 | README announced on the data portal | Hallucinated resource | Mathias | Mathias Goy |
| 6 | "No open data set" for metamaterials | Over-generalised search result | Mathias | Mathias Goy |
| 7 | Scores of level 5 in folds without level 5 | Biased evaluation metric | Claude, when reading the confusion matrix | Esteban Frappier |
| 8 | Bootstrap interval of the macro F1 on the test set | Invalid uncertainty estimate | Claude, when copying the intervals into the report | Reyane Maki Omar |

---

## 1. Target encoding of `sector_id` without grouped out-of-fold encoding

- **AI output.** For `sector_id`, which has 91 categories, the AI proposed a smoothed target encoding computed inside each fold, on the training part of the fold.
- **Flaw.** It is not enough. Each row must be encoded out of fold, otherwise its own label is in its encoding. The inner folds must also be grouped by winter. Indeed, the stations of a same sector share the danger level of the day. With random inner folds, the mean of the sector given to a row contains the labels of its neighbours of the same day, which is almost its own label.
- **Root cause.** The AI applied the general rule, which is to fit the encoder on the training fold, without taking into account that the rows of a same day are dependent.
- **Detection.** I noticed when reading the proposal that the encoding had to be done out of fold and by winter.
- **Fix.** I chose not to use `sector_id` as a feature. The gain was probably small against a high risk of leakage. The large regions `warnreg` (7 categories) are only kept for the analysis of the errors.
- **Verification.** `sector_id` is still in the cleaned file, but it is in none of the three feature groups of `feature_groups.json`.

## 2. The value 6 of the stability indices read as a single "no weak layer" code

- **AI output.** The AI compared the medians of `sk38_pwl_100` and `ccl_pwl_100` for each value of the flag `pwl_100`. It concluded that 6.0 and 4.0 are codes for "no weak layer detected". We then proposed to replace them by the median.
- **Flaw.** We observe with a cross-table that `sk38_pwl_100` is equal to 6 in 23,739 rows where a weak layer is detected. So the value 6 has two meanings. Either there is no weak layer, or the value is censored, which means that the index is at least 6 and the layer is very stable. Replacing all of them by the median would give an average instability to the most stable cases.
- **Root cause.** The conclusion came from a median, and not from a full cross-table of the two columns.
- **Detection.** The AI made the cross-table when it checked our proposal of the median. I then checked the table in notebook 01.
- **Fix.** We use two treatments in notebook 01. When the four indices of a layer are at their cap at the same time, there is no weak layer. We set them to missing and add an indicator `no_pwl_100` or `no_pwl`. The missing values are filled later by the median of the training folds, in notebook 02. Otherwise the value is censored. We keep 6 (or 4 m) and add an indicator `<variable>_censored`.
- **Verification.** In notebook 01, the absence pattern matches `pwl_100 = 0` in 99,153 of 99,237 rows. The 84 other rows are an inconsistency of the data, which we report.

## 3. Confidence intervals by bootstrap on the seasons of the test set

- **AI output.** The report draft said that the confidence intervals would be obtained "by bootstrap on the winter seasons".
- **Flaw.** The test set contains only two winters (2018/19 and 2019/20). A bootstrap on two seasons gives no usable interval.
- **Root cause.** The rule "resample independent units" was applied without checking the number of units in the test set.
- **Detection.** The AI noticed it when planning notebook 04.
- **Fix.** We resample whole days instead of winters. Each bootstrap draw picks 359 test days with replacement, and each drawn day brings all its stations. We do not resample single rows, because the stations of the same day share the weather and the danger level. They are not independent, and resampling rows would give intervals that are far too narrow. On the training set, we do not resample: we look at the out-of-fold scores of the 21 winters of the cross-validation, one by one.
- **Verification.** In cell 5 of notebook 04, `np.unique` finds 359 test days, and `daily_cms` builds one confusion matrix per day (shape 359 x 5 x 5). We draw 1,000 resamples with the fixed seed 42. The intervals are saved in `outputs/tables/test_confidence_intervals.csv`. The central values are equal to the scores of notebook 03 (F2 of 0.556 and MAE of 0.287 for the soft voting). The interval widths look sensible: wide for the F2, which relies on few high-danger days, and narrow for the MAE.

## 4. RF2 described as a resampled data set

- **AI output.** In RF2, levels 1, 2 and 3 have almost the same share (31%, 32% and 33%). From this, the AI suggested that the authors had rebalanced RF2 by resampling.
- **Flaw.** This is wrong. The method section of Pérez-Guillén et al. (2022) shows that RF2 is a selection of cases whose danger level was checked by the forecasters. The authors did not resample: they tried under- and over-sampling, saw no gain, and used class weights instead.
- **Root cause.** The AI guessed the origin of the data from its class distribution, without checking the source.
- **Detection.** The AI corrected itself when it read the method section of the article.
- **Fix.** The report describes RF2 as a selection of quality-checked cases, not representative of the bulletin, and never as a resampled set. RF2 is only kept for an optional experiment, and our models use class weights, like the authors.
- **Verification.** Section 3 of the report, checked against the method section of the article.

## 5. README announced on the data portal

- **AI output.** The AI said that the EnviDat page of the data set has a third resource, a README which describes the variables.
- **Flaw.** The page has only two resources. The README came from an old version of the page, seen in a search index.
- **Root cause.** The AI used a search result as a source, without opening the current page.
- **Detection.** I opened the EnviDat page and found no README.
- **Fix.** We describe the variables with Tables C1 and C2 of the article (`nhess-22-2031-2022-t05.xlsx` and `t06.xlsx`), which notebook 01 reads.
- **Verification.** Notebook 01 links every variable to these tables, and it stops if a column is unknown.

## 6. "No open data set" for mechanical metamaterials

- **AI output.** When we chose the topic, the AI concluded that there was no open data set of mechanical metamaterials, and that we would have to simulate the data.
- **Flaw.** Several open data sets exist, for example 90,245 2D microstructures with their homogenised stiffness (Wang et al., figshare).
- **Root cause.** The conclusion came from one page only.
- **Detection.** I asked "Do you really not find any data set?", which led to a wider search.
- **Fix.** We corrected the comparison of the topics. This error did not change the final topic, which is the avalanche danger.
- **Verification.** I checked the page of the data set.

## 7. Recall and F1 of level 5 counted as 0 in folds without level 5

- **AI output.** First draft of the evaluation code treated missing class recall in a fold as 0.0.
- **Flaw.** Level 5 is missing from several validation folds, so turning an undefined recall into 0 pulled the averages down.
- **Root cause.** Absent labels hit a division-by-zero / missing-value path that defaulted to 0 instead of NaN.
- **Detection.** Checking per-fold scores flagged an odd drop on rare classes, with persistence macro F1 sitting at 0.581.
- **Fix.** Masked absent classes with `np.nan` and used `zero_division=np.nan` in macro F1 so empty folds are skipped.
- **Verification.** Re-checked the notebook logic and reference numbers. Persistence macro F1 moves from 0.581 to 0.611 without changing the splits.

## 8. Bootstrap interval of the macro F1 on the test set

- **AI output.** The first run of notebook 04 gave a 95% bootstrap interval for the macro F1 of each model. For the gradient boosting, it gave 0.530 [0.517, 0.671].
- **Flaw.** The point value sits almost at the bottom of its own interval, so the interval makes no sense. Level 5 has only 28 rows in the test set, on a few days. In many resamples, these days are not drawn. Level 5 then has no true and no predicted row, so it is left out of the mean. The macro F1 becomes a mean over 4 levels instead of 5, and it jumps up.
- **Root cause.** We reused a rule from notebook 02: leave out a level that is absent from a fold (`zero_division=np.nan`). This rule is right for cross-validation folds. It is wrong in a bootstrap, where the set of levels changes from one resample to another.
- **Detection.** The AI noticed the asymmetric intervals when it copied the results into the report.
- **Fix.** We give no interval for the macro F1, only its value on the full test set. We keep the intervals for the F2 on high danger, the mean absolute error, the balanced accuracy between levels 2 and 3 and the accuracy. These metrics do not depend on whether level 5 is drawn.
- **Verification.** After a rerun of notebook 04, `test_confidence_intervals.csv` has no macro F1 row. The macro F1 of the soft voting on the full test set (0.561) is the same as in scikit-learn.
