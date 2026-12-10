# Phase 2 Code Challenge: SQL, Bayes, Normal Distribution and Hypothesis Testing

A timed data-science assessment (Moringa School, Phase 2). Every answer is computed in [`p2_code_challenge.ipynb`](p2_code_challenge.ipynb).

| Part | Question | Answer |
|---|---|---|
| **SQL** (Chinook music DB) | Last 10 artists alphabetically | `ORDER BY Name DESC LIMIT 10` → Zeca Pagodinho … |
| | All Led Zeppelin albums | `JOIN` Artist ↔ Album, filtered by name |
| | Artist with the most albums | **Iron Maiden, 21 albums** (`GROUP BY` + `COUNT`) |
| **Bayes** | P(positive test), with a 1% prevalence, 10% false-positive rate and 2% false-negative rate | **0.109** |
| | P(disease \| positive) | **0.090**. Most positives are false because the disease is rare |
| **Normal distribution** | z-score of a \$26 check (μ = \$20, σ = \$3) | **2.0** |
| | Share of checks under \$26 | **97.7%** |
| | 95% CI for a waiter's mean check (n = 100, x̄ = \$19, s = \$3) | **\$18.41 – \$19.59** |
| **Hypothesis test** | Do queso orders change spending? (2 × 1,000 checks) | Two-sample t-test (equal variances): t = 45.2, p ≈ 1e-307. **Reject H₀**: \$23.99 vs \$20.05 |

The notebook also includes short written answers on interpreting the confidence interval, stating hypotheses and what a Type I error would mean in this setting.

## Run it

```bash
pip install pandas numpy scipy
jupyter notebook p2_code_challenge.ipynb
```
