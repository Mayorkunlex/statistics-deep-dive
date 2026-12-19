# Statistics Deep-Dive: Palmer Penguins

A complete statistical workflow on 333 penguins from Antarctica: assumption checks, hypothesis tests with effect sizes, a chi-square test, a Simpson's paradox demonstration, and a multiple regression with diagnostics.

**Tools:** Python, scipy, statsmodels, pandas, matplotlib · **Notebook:** [`statistics_deep_dive.ipynb`](statistics_deep_dive.ipynb)

## Results

| Question | Test | Result |
|---|---|---|
| Are male Gentoo heavier than females? | Welch's t-test | +805 g (95% CI 697 to 913), p < 0.001, Cohen's d = 2.7 |
| Does flipper length differ by species? | One-way ANOVA + Tukey HSD | F(2, 330) = 567, p < 0.001, eta squared = 0.77; all pairs differ |
| Is species linked to island? | Chi-square test | chi-square = 285, p < 0.001, Cramér's V = 0.65 |
| What predicts body mass? | OLS regression | Adjusted R² = 0.865; +20 g per mm of flipper, males +530 g |

## Simpson's paradox

Pooled across species, bill length and bill depth look **negatively** correlated (r = -0.23). Within every species the correlation is **positive** (r = 0.39 to 0.65). Ignoring the grouping variable reverses the conclusion.

![Simpson's paradox](images/simpsons_paradox.png)

## Regression diagnostics

Residuals are normal (Shapiro-Wilk p = 0.82) with no strong heteroscedasticity (Breusch-Pagan p = 0.06). VIFs around 6 for Gentoo and flipper length show moderate overlap, as expected since Gentoo have the longest flippers.

![Regression diagnostics](images/regression_diagnostics.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook statistics_deep_dive.ipynb
```

**Data source:** [palmerpenguins](https://allisonhorst.github.io/palmerpenguins/) (Horst, Hill and Gorman, 2020), originally collected by Dr. Kristen Gorman and Palmer Station LTER.
