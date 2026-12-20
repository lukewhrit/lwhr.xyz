---
title: "Comparing different models to predict credit card defaults"
date: 2026-12-10
math: true
---

For my final project in WPI's **DS 2010: Statistical Modeling and Analysis** class, my group put together a tool to predict credit card defaults for 30,000 bank clients by comparing 5 different prediction models.

## Problem and Data

We took the role of a bank's data science team. Our question was, using six months of account history, can we tell which credit card clients are going to default on next month's payment, and was our data useful enough to be actionable for the bank? The dataset covers 30,000 clients of one Taiwanese bank in 2005 (Yeh, 2009). Each record has the credit limit, sex, education level, marital status, age, and six months (April to September) of repayment status, bill amounts, and payment amounts, plus a yes/no default flag for the following month. There are no missing values.

Cleaning the data was simple. All we did was rename `PAY_0` to `PAY_1` so all monthly columns line up (with month 1 = September). Three undocumented education codes (0, 5, 6; 345 clients) and one undocumented marital code (0; 54 clients) were folded into each field's "other" category. Repayment status runs from -2 (card not used) and -1 (paid in full) through 0 (revolving credit) to 1–8 (months late).

The classes are imbalanced: 22.1% of clients defaulted. A classifier that always predicts "no default" is 77.9% accurate and catches nobody, so accuracy alone can't judge our models. We focus on recall on defaulters and ROC AUC.

## Exploratory Analysis

Before modeling we tested four conjectures. For each, we compared default rates across groups and ran a chi-square test of independence on the group-by-default contingency table.

| Conjecture | Comparison | Default rates | $\chi^2$ | Verdict |
|---|---|---|---|---|
| 1. Late last month → more default | Late in Sept vs. not late | 50.3% vs 13.8% | 4,063 | True |
| 2. Lower limit → more default | Lowest vs. highest limit quartile | 31.8% vs. 14.0% | 819 | True |
| 3. Under 30 → more default | Under 30 vs. 30+ | 22.8% vs. 21.8% | 4.2 (p = 0.04) | Mostly false |
| 4. Higher utilization → more default | 60–90% vs. 10–30% of limit used | 27.6% vs. 16.8% | 279 | Mostly true |

### Payment history dominates

Clients late in September defaulted at 3.6 times the rate of everyone else, and more than half of all defaulters (3,429 of 6,636) were already late the month before. Risk climbs with the delay: 33.9% at one month late, 69.1% at two, 75.8% at three. Credit limit also matters, with default falling at every quartile from 31.8% to 14.0%. We read this partly as the bank's earlier judgment showing through, since banks give larger limits to clients they already trust.

### Age is the instructive failure

The under-30 gap is statistically significant only because n = 30,000; a one-point difference is useless for a credit decision. Finer age bands show a mild U shape (27.2% at 20-24, 19.3% at 30-34, 28.3% at 60+). Utilization (September bill ÷ limit) rises from 16.8% to 27.6% but isn't monotonic; the under-10% group (18.8%) is the largest at 11,242 clients and mixes inactive cards with careful payers. Men defaulted more than women (24.2% vs 20.8%, $\chi^2 = 47.7$). We report this but excluded sex from all models, since we don't want that influencing credit decisions.

<figure>
  <div class="twofig">
    <img src="/images/credit-cards-1.png" alt="Default rate by September repayment code">
    <img src="/images/credit-cards-2.png" alt="Default rate by credit limit quartile">
  </div>
  <figcaption>Figure 1. Default rate by September repayment code (left) and by credit limit quartile (right). Dashed line = overall rate of 22.1%.</figcaption>
</figure>

## Conjectures to Classification

The conjectures describe groups; a bank needs a decision about each client. We therefore restated the problem as binary classification: the label is whether a client defaults next month (1 = yes, 0 = no), and the inputs are everything known at the end of September. Each conjecture became one or more features. Conjecture 1 became September repayment status (`PAY_1`) plus two summaries of the whole six months, months late out of six and worst delay. Conjecture 2 is the credit limit itself, conjecture 3 is age (kept as a number, so a model can find the U shape on its own), and conjecture 4 is utilization. The model then tests the conjectures jointly instead of one at a time.

## Modeling Approach

The models used 28 inputs: the 22 original predictors other than sex, plus six engineered features (utilization, average bill, average payment, months late out of six, worst delay, and share of September's bill paid). The last three compress the six highly correlated monthly columns into fewer signals. Education and marital status were one-hot encoded; numeric features were standardized, which KNN needs and logistic regression benefits from. A stratified 80/20 split (24,000 train, 6,000 test) kept the 22.1% default rate in both sets.

We fit logistic regression, LDA, KNN, a decision tree, and a random forest (300 trees). KNN's number of neighbors and the tree's maximum depth were tuned by 5-fold stratified cross-validated AUC on the training set only (Figure 2). KNN improved steadily up to $k = 100$ (CV AUC 0.769, up from 0.756 at $k = 25$) and then flattened; the tree peaked at depth 5, with shallower trees underfitting and deeper ones overfitting. Each final model was scored once on the test set. We also retrained every model without `BILL_AMT2`–`BILL_AMT6`; CV AUC changed by at most 0.001, confirming those columns are redundant.

<figure>
  <img src="/images/credit-cards-3.png" alt="Cross-validated AUC for KNN by k and for the decision tree by maximum depth">
  <figcaption>Figure 2. Cross-validated AUC on the training set for KNN by k (left) and the decision tree by maximum depth (right). Dashed lines mark the chosen values.</figcaption>
</figure>

## Results

| Model | Accuracy | Caught (of 1,327) | Recall | Precision | F1 | Test AUC | CV AUC |
|---|---|---|---|---|---|---|---|
| Baseline (always no) | 77.9% | 0 | 0.0% | – | – | 0.500 | – |
| Logistic regression | 80.8% | 389 | 29.3% | 64.3% | 0.403 | 0.743 | 0.758 |
| LDA | 80.7% | 444 | 33.5% | 62.0% | 0.435 | 0.739 | 0.755 |
| KNN ($k = 100$) | 81.5% | 459 | 34.6% | 65.2% | 0.452 | 0.762 | 0.769 |
| Decision tree (depth 5) | 81.8% | 454 | 34.2% | 67.3% | 0.454 | 0.760 | 0.766 |
| **Random forest** | **81.7%** | **484** | **36.5%** | **65.2%** | **0.468** | **0.772** | **0.781** |

Scores are on the test set (6,000 clients) at the default 0.5 cutoff. CV AUC is the 5-fold mean on the training data (SD 0.004–0.011).

The random forest is the best model. It leads on test AUC, cross-validated AUC, recall, and F1, and its CV score varies least across folds. Tuning moved KNN into second place, but it still trails the forest. The decision tree's 0.1-point accuracy edge is noise. Every model beats the baseline by only three to four points of accuracy, and at the 0.5 cutoff even the forest misses 843 of 1,327 defaulters.

The models agree on what drives the predictions. The forest's most important input by a wide margin is September repayment status, followed by months late, worst delay, and utilization; age ranks eighth and credit limit eleventh. In logistic regression the largest risk-raising coefficients are months late, worst delay, and September status, and a higher limit lowers risk. The single largest coefficient, the "other" education group lowering risk, rests on 468 clients partly built from undefined codes, so we don't trust it.

<figure>
  <div class="twofig">
    <img src="/images/credit-cards-4.png" alt="ROC curves for all five models on the test set">
    <img src="/images/credit-cards-5.png" alt="Top 15 random forest feature importances">
  </div>
  <figcaption>Figure 3. ROC curves on the test set (left) and random forest feature importances (right).</figcaption>
</figure>

## Tuning the Cutoff

A 0.5 cutoff is a software default, not a business decision, and with a 22% base rate it is too strict. Using the random forest, we swept cutoffs from 0.10 to 0.60 on cross-validated probabilities from the training data, so the test set stayed untouched, and chose the cutoff with the best F1: 0.30 (Figure 4). We then applied it to the test set once.

| Random forest | Caught | Missed | False alarms | Precision | Accuracy |
|---|---|---|---|---|---|
| Cutoff 0.50 | 484 (36%) | 843 | 258 | 65% | 81.7% |
| Cutoff 0.30 | 753 (57%) | 574 | 695 | 52% | 78.9% |

The lower cutoff catches 269 more defaulters, raising recall from 36% to 57%, and F1 rises from 0.47 to 0.54. Accuracy drops to about the baseline's level, which is expected and acceptable. Each extra defaulter caught costs about 1.6 extra false alarms (437 more false alarms for 269 more catches), so the lower cutoff pays off whenever a missed default costs the bank more than about 1.6 times what an unneeded review costs. For comparison, an earlier run of the same search on logistic regression chose 0.25 and caught a similar 754 defaulters, but with 874 false alarms, so the forest reaches the same recall with about 180 fewer.

<figure>
  <img src="/images/credit-cards-6.png" alt="Recall, precision and F1 by classification cutoff for the random forest">
  <figcaption>Figure 4. Recall, precision, and F1 by cutoff for the random forest, from cross-validated predictions on the training set.</figcaption>
</figure>

## Challenges

- **Undocumented codes.** `EDUCATION` and `MARRIAGE` contained values the data description never defines. Rather than drop 399 clients, we folded them into the existing "other" categories and noted the effect on interpretation.
- **Misleading accuracy.** With only 22% defaulters, a model can look 78% accurate while doing nothing. We added an always-"no" baseline and judged models on recall, F1, and AUC, then lowered the cutoff so the model catches most defaulters.
- **Redundant bill columns.** The six monthly bills are almost perfectly correlated, which destabilizes logistic coefficients. We built summary features (average bill, months late, worst delay) and checked that dropping five bill columns costs nothing.
- **Choosing settings fairly.** Picking $k$, depth, or the cutoff by looking at test results would overstate performance. All of these were chosen by cross-validation on the training set; the test set was used once at the end.
- **Significant but meaningless.** With 30,000 rows, even the one-point age gap passed a chi-square test. We judged conjectures by the size of the difference as well as the p-value, which is why conjecture 3 is "mostly false."
- **Fairness.** Sex is predictive but shouldn't decide credit, so we reported it in the analysis and excluded it from every model.

## Limitations

The data comes from one bank in one year (Taiwan, 2005), so any bank using this approach would need to retrain on its own clients. Even at the tuned cutoff the model misses 574 defaulters (43%), and 695 of the 1,448 flagged clients (48%) go on to pay. Sex was excluded, but age, education, and marital status remain and may act as partial proxies; we did not compare error rates across groups. The monthly bill columns are highly correlated, which makes individual logistic coefficients unstable. Finally, the cutoff was chosen to maximize F1, which treats both kinds of error as equally costly; a bank's real costs are almost certainly unequal.

## Recommendations

Recent payment behavior should anchor the bank's early-warning system. Any late payment should trigger a review: one month late carries a one-in-three default risk, two months late better than two-in-three. The bank should score every client monthly with the random forest and flag well below 50%; at 0.30 it sees 57% of next month's defaulters in time to call them or lower a limit, and about half of the clients it flags really do default. The final cutoff should come from the bank's own cost of a missed default versus an unneeded review, rather than F1. Next steps are a longer payment history, a check of error rates by sex and age group, and stronger tree ensembles such as gradient boosting.

## Credits

This was a group project with Nathan Hackett and John McGrory. Nathan proposed the project, wrote the proposal, did the first round of cleaning and the conjecture tests, and built our presentation. John wrote the written report this post is adapted from. I organized our meetings and built the Jupyter notebook, carrying the analysis through feature engineering, modeling, tuning, and the cutoff analysis.

Our work is available on Github: [lukewhrit/credit-card-defaults](https://github.com/lukewhrit/credit-card-defaults).

## Reference

Yeh, I. (2009). *Default of credit card clients* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C55S3H>
