### Finding Fraud in Mobile-Money Transactions (PaySim)

**Author:** _your name_

#### Executive summary
This project builds a model that ranks mobile-money transactions by fraud risk, so a fraud team can decide how many transactions to review and how much fraud that catches. On PaySim, a synthetic dataset of 6.36M transactions (0.13% fraud), the best model, XGBoost, catches about **72% of fraud while flagging the top 1% of transactions**, roughly 600 a day. About 3 in 10 of those flags are real fraud. It does much worse on small transactions. The smallest 40% of frauds (typical amounts of about 44K and 177K) are caught under a quarter of the time.

#### Rationale
Missed fraud is lost money. Wrongly blocked customers leave. Manual review costs analyst time. A single yes/no model hides those trade-offs. A risk ranking lets a team choose its own review capacity and see what that buys.

#### Research Question
Using only what a payment system would know at the time of a transaction (type, amount, time, account history), how much fraud can we catch at a given review workload?

#### Data Sources
[PaySim on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1): 6,362,620 simulated transactions, 8,213 of them fraud. It is synthetic and comes from one source, so the results show what the method can do, not how it would perform on real payments.

#### Methodology
- **Explore** ([notebook 1](notebooks/01_eda.ipynb)): fraud appears only in `TRANSFER` and `CASH_OUT`, and fraud amounts are much larger (median about 441K vs 75K).
- **Prepare** ([notebook 2](notebooks/02_preparation_features.ipynb)): features are amount, hour of day, transaction type, and how many earlier transactions the sender and receiver had. Train on the earliest 70% of the timeline, tune on the next 15%, test on the last 15%.
- **Model** ([notebooks 3 and 4](notebooks/)): Logistic Regression, Random Forest, scikit-learn Gradient Boosting and XGBoost, tuned with time-ordered cross-validation.
- **Left out on purpose:** the account balance columns. They make the model look nearly perfect, but PaySim's own documentation says they reflect the simulated fraud outcome, which a real system would not know in advance.

#### Results
Tested on the final 15% of the timeline (918,617 transactions, 4,006 fraud):

| Review workload | Flagged per day | Fraud caught | Share of flags that are fraud |
|---|---|---|---|
| Top 0.1% | 60 | 22% | 97% |
| Top 0.5% | 302 | 57% | 50% |
| Top 1% | 604 | 72% | 31% |
| Top 2% | 1,208 | 83% | 18% |

- XGBoost ranks fraud far better than a Logistic Regression baseline (PR-AUC 0.60 vs 0.24). It is about tied with scikit-learn's Gradient Boosting (0.59), so the choice between those two is not meaningful.
- Tuning settings helped only a little (+0.02 to +0.03 PR-AUC). Choosing a tree model over Logistic Regression mattered far more.
- The model is weak on small frauds. It catches 23% of the smallest fifth by amount and 79% of the largest fifth. Better features would be needed to close that gap.
- The test period has more fraud (0.44%) than the training period (0.08%), so test scores are not directly comparable with training-period scores.

![Precision and recall of tuned models](images/tuned_pr_and_scores.png)

#### Next steps
- Pick review cutoffs from real costs (fraud loss, review cost), which PaySim does not provide.
- Add features aimed at small-amount fraud, such as transaction velocity and sender-receiver history.
- Re-test on a different or real dataset before drawing any conclusions about production use.

#### Outline of project

- [Notebook 1: EDA](notebooks/01_eda.ipynb)
- [Notebook 2: Data preparation and features](notebooks/02_preparation_features.ipynb)
- [Notebook 3: Baseline models](notebooks/03_modeling_evaluation.ipynb)
- [Notebook 4: Tuning, final model and error analysis](notebooks/04_tuning_and_error_analysis.ipynb)

##### Contact and Further Information
_your name / email_
