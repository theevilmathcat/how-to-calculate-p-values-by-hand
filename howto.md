# How to calculate P-Values in Hypothesis Testing

P-values help determine if your observed data is statistically significant under the null hypothesis (H0). A low p-value (typically < 0.05) suggests rejecting H0 in favor of the alternative hypothesis (Ha).

**Key Steps for Calculating P-Values (General):**
1. State H0 and Ha.
2. Calculate the test statistic (e.g., z-score: z = (sample mean - population mean) / (standard deviation / sqrt(sample size))).
3. Find the probability (p-value) using a standard normal table, software, or a calculator.
4. Interpret: If p-value < alpha (e.g., 0.05), reject H0.

Imagine you're a coach analyzing bench press data.

## Two-Tailed Test
A two-tailed test checks for a difference in **either direction** (greater or less than). Use this when you're unsure about the direction of the effect.

**Hypotheses:**
- H0: No difference (e.g., mean lift = expected value).
- Ha: Difference exists (mean lift ≠ expected value).

**How to Calculate P-Value:**
1. Compute the z-score.
2. Find the area in **both tails** of the normal distribution beyond |z| (absolute value).
3. P-value = 2 * P(Z > |z|) (or 2 * (1 - P(Z ≤ |z|)) from a cumulative table).

**Example: Weightlifting Bench Press**
Suppose the population average bench press is 100 kg with a standard deviation of 15 kg. You sample 30 lifters and get a mean of 108 kg. Is this significantly different?

- H0: Mean = 100 kg
- Ha: Mean ≠ 100 kg
- z = (108 - 100) / (15 / sqrt(30)) = 8 / (15 / 5.477) ≈ 8 / 2.738 ≈ 2.92
- From a standard normal table, P(Z ≤ 2.92) ≈ 0.9982, so P(Z > 2.92) ≈ 1 - 0.9982 = 0.0018
- P-value = 2 * 0.0018 = 0.0036

Since 0.0036 < 0.05, reject H0. The sample mean is significantly different.

## One-Tailed Right Test
A one-tailed right test checks if something is **greater than** expected. Use this when you only care about increases.

**Hypotheses:**
- H0: No increase (mean ≤ expected value).
- Ha: Increase exists (mean > expected value).

**How to Calculate P-Value:**
1. Compute the z-score.
2. Find the area in the **right tail** only.
3. P-value = P(Z > z) (or 1 - P(Z ≤ z)).

**Example: Weightlifting Deadlift Improvement**
Suppose the average deadlift after training is claimed to be no more than 150 kg (population std dev = 20 kg). You sample 25 lifters post-training and get a mean of 158 kg. Is it significantly higher?

- H0: Mean ≤ 150 kg
- Ha: Mean > 150 kg
- z = (158 - 150) / (20 / sqrt(25)) = 8 / (20 / 5) = 8 / 4 = 2.00
- From a standard normal table, P(Z ≤ 2.00) ≈ 0.9772, so P(Z > 2.00) ≈ 1 - 0.9772 = 0.0228
- P-value = 0.0228

Since 0.0228 < 0.05, reject H0. The deadlifts are significantly higher.

## One-Tailed Left Test
A one-tailed left test checks if something is **less than** expected. Use this when you only care about decreases.

**Hypotheses:**
- H0: No decrease (mean ≥ expected value).
- Ha: Decrease exists (mean < expected value).

**How to Calculate P-Value:**
1. Compute the z-score (it will be negative if sample mean < population mean).
2. Find the area in the **left tail** only.
3. P-value = P(Z < z) (or just the cumulative probability for z, since it's negative).

**Example: Weightlifting Squat Fatigue**
Suppose rested squat average is at least 120 kg (population std dev = 18 kg). After a tough workout, you sample 36 lifters and get a mean of 112 kg. Is it significantly lower?

- H0: Mean ≥ 120 kg
- Ha: Mean < 120 kg
- z = (112 - 120) / (18 / sqrt(36)) = -8 / (18 / 6) = -8 / 3 ≈ -2.67
- From a standard normal table, P(Z ≤ -2.67) ≈ 0.0038
- P-value = 0.0038

Since 0.0038 < 0.05, reject H0. The squats are significantly lower due to fatigue.

## Notes
- For small samples (<30) or unknown population std dev, use t-distribution instead (replace z with t = (sample mean - pop mean) / (sample std dev / sqrt(n)), and use t-tables).
- Tools like Python (scipy.stats), R, or Excel can compute these automatically.
- Always check assumptions: normality, independence, etc.
- P-values don't measure effect size—use confidence intervals for that.

## Questions?
Bruh, buy me cat food: 
evilmathcat@yandex.com
