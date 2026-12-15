
# Cookie Cats: does moving the first gate hurt retention?

**Result:** moving the first gate from level 30 to level 40 lowered 7-day retention 
from 19.0% to 18.2% (p = 0.0016). **Recommendation: keep the gate at level 30.**

![D7 retention by group](d7_retention.png)

## Context
Cookie Cats is a mobile puzzle game. At certain levels players hit a gate: to continue, 
they must wait or make a purchase. In an A/B test, ~90,000 new players were randomly 
assigned to a version with the first gate at level 30 (control) or level 40 (test).

## Approach
- **Primary metric:** 7-day retention (D7); secondary: 1-day retention (D1), game rounds played
- **Data quality checks:** removed one physically implausible user (49,854 rounds in a week); 
  checked group balance with a Sample Ratio Mismatch test
- **Statistical tests:** z-test for proportions (D7, D1), Mann–Whitney U (game rounds, 
  heavily skewed distribution), minimum detectable effect (MDE) for test sensitivity

## Key results

| Metric | Control (gate 30) | Test (gate 40) | p-value | Significant |
|---|---|---|---|---|
| **D7 retention** | 19.0% | 18.2% | 0.0016 | Yes |
| D1 retention | 44.8% | 44.2% | 0.074 | No |
| Game rounds (median) | 17 | 16 | 0.051 | No |

- D7 dropped by ~0.8 p.p. (≈ −4% relative), above the test's MDE of 0.73 p.p.
- All three metrics move in the same direction, consistent with a real negative effect.

![Distribution of game rounds](rounds_distribution.png)

## Limitations
- Group sizes deviate from the intended 50/50 split (SRM, p = 0.008), so results 
  should be interpreted with caution.
- The data contains only weekly aggregates: it shows *what* happened, not *why*.

## Next steps
- Use level-progression data to test why retention dropped (boredom vs. frustration at the gate)
- Test an earlier gate (e.g. level 20) to find the optimal placement

## Files
- [`ab_cookie_cats.ipynb`](ab_cookie_cats.ipynb) — full analysis with code and reasoning
- Data: [Cookie Cats dataset on Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib
