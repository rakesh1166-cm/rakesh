# Data Science — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam and data-science-interview numerical patterns (descriptive statistics, hypothesis testing, confidence intervals, A/B test lift, IQR/z-score outlier detection) — not claimed citations to specific papers. This subject overlaps with the Machine Learning question bank (evaluation metrics, PCA, imbalanced data) and with Data Engineering/DBMS (Spark partitioning, SQL window functions); those modules stay light here with a pointer to the fuller treatment elsewhere. Modules with little genuine numerical content (roles overview, chart-type selection, stakeholder communication) are flagged with a coverage note.

---

## Module 1: Data Science Fundamentals

**1.** A 200-hour project allocates lifecycle effort as: 40% data cleaning, 30% EDA, 20% modeling, 10% deployment. How many hours go to data cleaning?

A. 80 h
B. 60 h
C. 40 h
D. 20 h

<details><summary>Answer</summary>

**A — 80 h.** Effort allocation splits a fixed total budget into weighted shares — each lifecycle stage receives a fixed percentage of the total hours.

Formula: `hours for stage = total hours × stage %`

| Stage | % of effort | Hours |
|---|---|---|
| Data cleaning | 40% | 200 × 0.40 = 80 |
| EDA | 30% | 200 × 0.30 = 60 |
| Modeling | 20% | 200 × 0.20 = 40 |
| Deployment | 10% | 200 × 0.10 = 20 |

Final answer: data cleaning gets **80 hours**.

*Coverage note: the distinctions between data science, statistics, and ML, and the roles of data analyst/scientist/ML engineer, are conceptual — this module's calculable content is effort-allocation arithmetic, as above.*

</details>

---

## Module 2: Data Wrangling and Preprocessing

**2.** A dataset has 50,000 rows; one column has 7,500 missing values. What percentage of that column is missing?

A. 15%
B. 37.5%
C. 5%
D. 25%

<details><summary>Answer</summary>

**A — 15%.** The missing-value percentage is the fraction of a column's entries that are null, used to decide whether to impute or drop the column.

Formula: `% missing = (missing count / total rows) × 100`

Step 1: missing count = 7,500 → Step 2: total rows = 50,000 → Step 3: 7,500/50,000 = 0.15.

Final answer: **15% missing**.

</details>

**3.** A dataset has 10,000 rows; 2% are exact duplicates. How many duplicate rows are removed, and how many remain?

A. 200 removed; 9,800 remain
B. 2,000 removed; 8,000 remain
C. 100 removed; 9,900 remain
D. 9,800 removed; 200 remain

<details><summary>Answer</summary>

**A.** Exact-duplicate rows add no new information and are typically dropped before analysis; the removed and remaining counts must sum back to the original total.

Formula: `duplicates removed = total × duplicate rate`; `remaining = total − duplicates`

Step 1: 10,000 × 0.02 = 200 duplicates removed → Step 2: 10,000 − 200 = 9,800 remain.

Final answer: **200 removed; 9,800 remain**.

</details>

**4.** Using the IQR method: a feature has Q1=20, Q3=50 (IQR=30). Bounds are `Q1−1.5×IQR` and `Q3+1.5×IQR`. Is a value of 100 an outlier?

A. Yes — 100 > 95 (upper bound)
B. No — within bounds
C. Yes — exactly at the bound
D. Cannot be determined

<details><summary>Answer</summary>

**A.** The IQR method flags outliers as points beyond 1.5× the interquartile range from the quartiles — robust to extreme values because it doesn't depend on the mean or std.

Formula: `lower bound = Q1 − 1.5×IQR`; `upper bound = Q3 + 1.5×IQR`

| Quantity | Value |
|---|---|
| Q1 | 20 |
| Q3 | 50 |
| IQR = Q3 − Q1 | 30 |
| Lower bound = Q1 − 1.5×IQR | 20 − 45 = −25 |
| Upper bound = Q3 + 1.5×IQR | 50 + 45 = 95 |
| Test value | 100 |

Since 100 > 95 (upper bound), it is flagged as an outlier. Final answer: **Yes — outlier (100 > 95)**.

</details>

**5.** A feature has mean=100, std=15. Using a `|z|>3` outlier rule, what value range is considered non-outlier?

A. [55, 145]
B. [70, 130]
C. [40, 160]
D. [85, 115]

<details><summary>Answer</summary>

**A.** The `|z|>3` rule flags values more than 3 standard deviations from the mean as extreme/rare under a roughly normal distribution.

Formula: `non-outlier range = mean ± 3×std`

Step 1: 3 × 15 = 45 → Step 2: 100 − 45 = 55 and 100 + 45 = 145.

Final answer: **[55, 145]**.

</details>

**6.** A categorical column has 8 unique values. After full one-hot encoding, how many new binary columns are created?

A. 8
B. 7
C. 1
D. 64

<details><summary>Answer</summary>

**A — 8.** One-hot encoding represents each category as its own binary indicator column so models can use nominal (unordered) categories without implying a numeric order.

Formula: `new columns = number of unique categories` (full encoding)

Step: 8 unique values → 8 columns, one per category.

Final answer: **8 columns**.

</details>

**7.** A column stored as `object` dtype uses 8 bytes/entry (pointer overhead); converting to `category` dtype (5 unique values, integer-coded) reduces this to 1 byte/entry. For 1 million rows, what is the memory saving?

A. 7 MB saved
B. 8 MB saved
C. 1 MB saved
D. 0 (no savings)

<details><summary>Answer</summary>

**A.** Pandas' `category` dtype stores values as compact integer codes against a lookup table instead of repeating full-size objects, cutting per-row memory for low-cardinality columns.

Formula: `total memory = rows × bytes/entry`; `saving = before − after`

| dtype | bytes/entry | total for 1,000,000 rows |
|---|---|---|
| object | 8 | 1,000,000 × 8 = 8,000,000 bytes = 8 MB |
| category | 1 | 1,000,000 × 1 = 1,000,000 bytes = 1 MB |

Saving = 8 MB − 1 MB = **7 MB saved**.

</details>

**8.** A feature has values `[10,20,30,40,50]` (min=10, max=50, mean=30, std≈14.14). What is the min-max normalized value and the standardized (z-score) value for 30?

A. Normalized=0.5; standardized=0
B. Normalized=0; standardized=0.5
C. Normalized=1; standardized=1
D. Normalized=0.5; standardized=1

<details><summary>Answer</summary>

**A.** Min-max normalization rescales to [0,1] using the data's range, while z-score standardization rescales using the mean and standard deviation — both measure where 30 sits relative to the other values, just on different scales.

Formula: `normalized = (x−min)/(max−min)`; `standardized = (x−mean)/std`

| Method | Computation | Result |
|---|---|---|
| Min-max normalized | (30−10)/(50−10) = 20/40 | 0.5 |
| Standardized (z-score) | (30−30)/14.14 | 0 |

Final answer: **Normalized = 0.5; standardized = 0** (30 is exactly the mean, so its z-score is 0).

</details>

**9.** A dataset has 10 million rows; analysis needs a representative 5% sample. How many rows does this sample contain?

A. 500,000
B. 50,000
C. 5,000,000
D. 1,000,000

<details><summary>Answer</summary>

**A — 500,000.** A representative random sample preserves the proportional size of the full dataset, so the sample size is just the total rows times the sampling fraction.

Formula: `sample size = total rows × sampling %`

Step: 10,000,000 × 0.05 = 500,000.

Final answer: **500,000 rows**.

</details>

---

## Module 3: Exploratory Data Analysis (EDA)

**10.** Dataset `[4, 8, 15, 16, 23, 42]`. What are the mean and median?

A. Mean=18; median=15.5
B. Mean=15.5; median=18
C. Mean=18; median=18
D. Mean=16; median=15.5

<details><summary>Answer</summary>

**A.** The mean averages all values (sensitive to outliers); the median is the middle sorted value (robust to outliers) — for an even count, it's the average of the two middle values.

Formula: `mean = Σx/n`; `median (even n) = average of the two middle sorted values`

| Sorted values | 4 | 8 | 15 | 16 | 23 | 42 |
|---|---|---|---|---|---|---|

Sum = 4+8+15+16+23+42 = 108, n = 6 → mean = 108/6 = 18.
Two middle values are 15 and 16 → median = (15+16)/2 = 15.5.

Final answer: **Mean = 18; median = 15.5**.

</details>

**11.** Using the same dataset (mean=18), what are the population variance and standard deviation?

A. Variance≈151.67; std≈12.32
B. Variance=910; std=30.17
C. Variance=151.67; std=151.67
D. Variance=18; std=4.24

<details><summary>Answer</summary>

**A.** Variance measures the average squared distance of each point from the mean (spread); std is its square root, bringing the measure back into the original units.

Formula: `variance = Σ(x−mean)²/n`; `std = √variance`

| x | x − mean | (x − mean)² |
|---|---|---|
| 4 | −14 | 196 |
| 8 | −10 | 100 |
| 15 | −3 | 9 |
| 16 | −2 | 4 |
| 23 | 5 | 25 |
| 42 | 24 | 576 |

Sum of squared deviations = 196+100+9+4+25+576 = 910.
Variance = 910/6 ≈ 151.67. Std = √151.67 ≈ 12.32.

Final answer: **Variance ≈ 151.67; std ≈ 12.32**.

</details>

**12.** Dataset `[2,3,3,5,7,7,7,9]`. What is the mode?

A. 7
B. 3
C. 5
D. 9

<details><summary>Answer</summary>

**A — 7.** The mode is simply the most frequently occurring value — useful for categorical or discrete data where mean/median don't apply well.

Step: count occurrences — 2(1), 3(2), 5(1), 7(3), 9(1). 7 occurs most, 3 times.

Final answer: **Mode = 7**.

</details>

**13.** Two variables have a Pearson correlation coefficient `r = −0.85`. What does this indicate?

A. Strong negative correlation
B. Strong positive correlation
C. Weak correlation, near zero
D. No correlation

<details><summary>Answer</summary>

**A.** Pearson's r ranges from −1 to +1: its sign shows the direction of the relationship, and `|r|` shows its strength, with values near ±1 indicating a strong linear association.

Step: r = −0.85 → sign is negative, and `|r| = 0.85` is close to 1, so the relationship is strong.

Final answer: **Strong negative correlation**.

</details>

**14.** A study finds `r=0.9` between ice-cream sales and drowning incidents using just 12 months of data. Does this strong correlation prove ice cream sales *cause* drowning?

A. No — likely a confounding variable (warm weather), not direct causation
B. Yes, r=0.9 proves causation
C. Cannot be determined without more data
D. Yes, but only because n=12 is small

<details><summary>Answer</summary>

**A.** Correlation measures how two variables move together, not why — establishing causation requires evidence of a mechanism and ruling out alternatives such as a lurking (confounding) variable.

No formula here — this is a conceptual check, not a calculation.

Step 1: both ice-cream sales and drowning incidents rise in summer → Step 2: the shared driver is warm weather (more swimming, more ice cream), not one variable causing the other → Step 3: a high r (0.9) only says the two move together strongly, regardless of sample size.

Final answer: **No — likely a confounding variable (warm weather), not direct causation.**

</details>

**15.** Sorted dataset `[2,4,6,8,10,12,14,16]`. Using the median-of-halves method, what are Q1, Q3, and the IQR?

A. Q1=5; Q3=13; IQR=8
B. Q1=4; Q3=14; IQR=10
C. Q1=6; Q3=12; IQR=6
D. Q1=2; Q3=16; IQR=14

<details><summary>Answer</summary>

**A.** The median-of-halves method finds Q1 and Q3 as the medians of the lower and upper halves of the sorted data; IQR is then their spread.

Formula: `IQR = Q3 − Q1`

| Half | Values | Median |
|---|---|---|
| Lower half | 2, 4, 6, 8 | Q1 = (4+6)/2 = 5 |
| Upper half | 10, 12, 14, 16 | Q3 = (12+14)/2 = 13 |

IQR = 13 − 5 = 8.

Final answer: **Q1 = 5; Q3 = 13; IQR = 8**.

</details>

**16.** A dataset has mean=50, median=40 (mean > median). What does this suggest about the distribution's skew?

A. Right-skewed (positive skew)
B. Left-skewed (negative skew)
C. Perfectly symmetric
D. Cannot be determined

<details><summary>Answer</summary>

**A.** Comparing mean and median reveals skew direction: a mean pulled above the median signals a right tail of high-value outliers (positive/right skew); the reverse signals left skew.

Step: mean (50) > median (40) → the distribution's tail extends to the right.

Final answer: **Right-skewed (positive skew)**.

</details>

**17.** Two variables have covariance=45, with `std_x=5` and `std_y=9`. What is the Pearson correlation coefficient (`covariance/(std_x×std_y)`)?

A. 1.0
B. 0.45
C. 45
D. 5

<details><summary>Answer</summary>

**A — 1.0.** Pearson's r standardizes covariance by the two variables' standard deviations, producing a unitless measure of linear association between −1 and +1.

Formula: `r = covariance / (std_x × std_y)`

Step 1: std_x × std_y = 5 × 9 = 45 → Step 2: r = 45/45 = 1.0.

Final answer: **r = 1.0** — a perfect positive correlation.

</details>

**18.** A dataset has 12 numeric features. How many unique pairwise correlation values does a full correlation-matrix heatmap display (excluding the diagonal, counting each pair once)?

A. 66
B. 144
C. 132
D. 12

<details><summary>Answer</summary>

**A — 66.** A correlation matrix is symmetric with a diagonal of 1s; the number of distinct off-diagonal pairs is a combinations count, not all n² cells.

Formula: `pairs = n×(n−1)/2`

Step: 12×11/2 = 132/2 = 66.

Final answer: **66 unique pairs**.

</details>

---

## Module 4: Statistics and Probability for Data Science

**19.** A fair coin is tossed 10 times. What is the probability of exactly 6 heads?

A. ≈20.5%
B. 50%
C. 10%
D. 60%

<details><summary>Answer</summary>

**A — ≈20.5%.** The binomial distribution gives the probability of exactly k successes in n independent trials with success probability p — here, heads in coin flips.

Formula: `P(X=k) = C(n,k) × pᵏ × (1−p)ⁿ⁻ᵏ`

Step 1: C(10,6) = 210 → Step 2: 0.5¹⁰ = 1/1,024 → Step 3: 210/1,024 ≈ 0.205.

Final answer: **≈20.5%**.

</details>

**20.** A score of 85 comes from a distribution with mean=70, std=10. What is its z-score, and approximately what percent of scores fall below it?

A. z=1.5; ≈93.3% below
B. z=1.5; ≈50% below
C. z=15; ≈99.9% below
D. z=0.67; ≈75% below

<details><summary>Answer</summary>

**A.** The z-score expresses how many standard deviations a value is from the mean; converting it via the standard normal table gives the cumulative probability below that value.

Formula: `z = (x − mean)/std`

Step 1: z = (85−70)/10 = 1.5 → Step 2: standard normal table gives P(Z<1.5) ≈ 0.933.

Final answer: **z = 1.5; ≈93.3% of scores fall below it.**

</details>

**21.** A population has std=20; samples of size n=100 are drawn repeatedly. What is the standard error of the sample mean (`std/√n`)?

A. 2
B. 20
C. 0.2
D. 200

<details><summary>Answer</summary>

**A — 2.** The standard error of the mean quantifies how much sample means vary from the true population mean across repeated samples — it shrinks as sample size grows.

Formula: `SE = std/√n`

Step 1: √100 = 10 → Step 2: 20/10 = 2.

Final answer: **SE = 2**.

</details>

**22.** A call center receives an average of 5 calls/minute (`λ=5`). Using the Poisson formula `P(X=k) = e^-λ × λᵏ/k!`, what is the probability of exactly 3 calls in a given minute?

A. ≈14.04%
B. ≈20.8%
C. 5%
D. 60%

<details><summary>Answer</summary>

**A — ≈14.04%.** The Poisson distribution models the count of independent events in a fixed interval given an average rate λ — here, calls per minute.

Formula: `P(X=k) = e^(−λ) × λᵏ/k!`

| Step | Computation | Value |
|---|---|---|
| e^(−λ) | e^(−5) | ≈ 0.006738 |
| λᵏ | 5³ | 125 |
| k! | 3! | 6 |
| Result | 0.006738 × 125/6 | ≈ 0.1404 |

Final answer: **≈14.04%**.

</details>

**23.** A t-test comparing two group means yields p=0.03, at significance level α=0.05. Is this statistically significant, and what does it mean for the null hypothesis?

A. Yes — significant (p<α); reject the null hypothesis
B. No — not significant
C. Exactly at the boundary
D. Cannot be determined without sample size

<details><summary>Answer</summary>

**A.** The p-value is the probability of observing a result at least as extreme as the data if the null hypothesis were true; comparing it to the pre-set significance level α determines the decision.

Formula: `reject H0 if p < α`

Step 1: p = 0.03, α = 0.05 → Step 2: 0.03 < 0.05, so the result is significant.

Final answer: **Yes — significant (p<α); reject the null hypothesis.**

</details>

**24.** A chi-square test of independence on a contingency table with 4 rows and 3 columns has how many degrees of freedom (`(rows-1)×(cols-1)`)?

A. 6
B. 12
C. 7
D. 3

<details><summary>Answer</summary>

**A — 6.** Degrees of freedom for a chi-square test of independence reflect how many cell counts in the contingency table are free to vary once row/column totals are fixed.

Formula: `df = (rows−1) × (cols−1)`

Step: (4−1) × (3−1) = 3×2 = 6.

Final answer: **df = 6**.

</details>

**25.** A sample has mean=100, standard error=5. Using `z=1.96` for a 95% confidence level, what is the 95% confidence interval?

A. [90.2, 109.8]
B. [95, 105]
C. [85, 115]
D. [100, 109.8]

<details><summary>Answer</summary>

**A.** A confidence interval gives a range of plausible values for the true population parameter: the sample estimate plus/minus a margin of error scaled by the desired confidence level.

Formula: `CI = mean ± z × SE`

Step 1: 1.96 × 5 = 9.8 → Step 2: 100 − 9.8 = 90.2 and 100 + 9.8 = 109.8.

Final answer: **[90.2, 109.8]**.

</details>

**26.** Using significance level α=0.05, what is the probability of a Type I error (falsely rejecting a *true* null hypothesis), by construction of the test?

A. 5%
B. 95%
C. 50%
D. 0%

<details><summary>Answer</summary>

**A — 5%.** α is the significance level chosen before testing; it directly defines the long-run rate of incorrectly rejecting a true null hypothesis (a false positive).

Formula: `P(Type I error) = α`

Step: α = 0.05 → 5%.

Final answer: **5%**.

</details>

**27.** A/B test: Control (A) has 1,000 users, 50 conversions (5%). Treatment (B) has 1,000 users, 65 conversions (6.5%). What are the absolute and relative lift?

A. Absolute=1.5 pp; relative=30%
B. Absolute=1.5%; relative=1.5%
C. Absolute=15 pp; relative=300%
D. Absolute=30%; relative=1.5%

<details><summary>Answer</summary>

**A.** Absolute lift is the raw percentage-point difference in conversion rate; relative lift expresses that difference as a percentage of the baseline rate — both matter for interpreting an A/B test.

Formula: `absolute lift = rate_B − rate_A`; `relative lift = absolute lift / rate_A`

| Variant | Users | Conversions | Rate |
|---|---|---|---|
| Control (A) | 1,000 | 50 | 5% |
| Treatment (B) | 1,000 | 65 | 6.5% |

Absolute lift = 6.5% − 5% = 1.5 pp. Relative lift = 1.5/5 = 30%.

Final answer: **Absolute = 1.5 pp; relative = 30%**.

</details>

**28.** Using a common (informal) rule-of-thumb that an A/B test needs ≥100 conversions per group for a reliable read, and the results from MCQ 27 (A=50, B=65 conversions), does either group meet this guideline?

A. No — neither group reaches 100 conversions yet
B. Yes — both exceed 100
C. Only Group B qualifies
D. Only Group A qualifies

<details><summary>Answer</summary>

**A.** Small conversion counts make conversion-rate estimates noisy; practitioners often wait for a minimum count per group before trusting an A/B result, independent of the lift size itself.

No formula here — this is a threshold comparison, not a calculation.

Step: Group A has 50 conversions, Group B has 65 conversions; the guideline threshold is 100. Both fall short.

Final answer: **No — neither group reaches 100 conversions yet.**

</details>

---

## Module 5: Feature Engineering and Selection

**29.** PCA eigenvalues are `[12, 6, 3, 1]` (sum=22). What percentage of variance does the first component alone explain?

A. ≈54.5%
B. ≈27.3%
C. ≈18.2%
D. ≈45.5%

<details><summary>Answer</summary>

**A — ≈54.5%.** Each principal component's eigenvalue represents the variance it captures; dividing by the total variance (sum of all eigenvalues) gives the proportion explained by that component.

Formula: `% variance explained = eigenvalue / Σ(all eigenvalues)`

Step 1: sum = 12+6+3+1 = 22 → Step 2: 12/22 ≈ 0.545.

Final answer: **≈54.5%**.

</details>

**30.** A filter method drops any feature with `|correlation to target| < 0.1`. Of 50 candidate features, 38 fall below this threshold. How many survive?

A. 12
B. 38
C. 50
D. 19

<details><summary>Answer</summary>

**A — 12.** Filter methods for feature selection score each feature independently (e.g., correlation with the target) and discard those below a threshold, before any model is trained.

Formula: `surviving features = total − dropped`

Step: 50 − 38 = 12.

Final answer: **12 features survive**.

</details>

**31.** Recursive Feature Elimination (RFE) starts with 20 features, removing 1 per iteration until only 5 remain. How many iterations (removals) does this take?

A. 15
B. 5
C. 20
D. 4

<details><summary>Answer</summary>

**A — 15.** Recursive Feature Elimination repeatedly trains a model, ranks features by importance, and removes the weakest one — the iteration count equals how many features must be removed to reach the target count.

Formula: `iterations = starting features − target features`

Step: 20 − 5 = 15.

Final answer: **15 iterations**.

</details>

**32.** A fraud-detection dataset has 1,000,000 transactions, 0.2% fraudulent. How many fraudulent transactions exist?

A. 2,000
B. 200
C. 20,000
D. 2

<details><summary>Answer</summary>

**A — 2,000.** Class imbalance in fraud detection means the positive class is a small percentage of the total; the positive count follows from applying that rate to the total volume.

Formula: `fraud count = total transactions × fraud rate`

Step: 1,000,000 × 0.002 = 2,000.

Final answer: **2,000 fraudulent transactions**.

*Coverage note: PCA/feature-selection mechanics are covered in fuller depth, with more worked numerical examples, in the Machine Learning question bank's Modules 6 and 8 — this module stays light to avoid duplicating that ground.*

</details>

---

## Module 6: Modeling and Machine Learning Integration

**33.** A 50,000-sample dataset uses k=10-fold cross-validation. How many samples are in each fold's validation set?

A. 5,000
B. 10,000
C. 500
D. 45,000

<details><summary>Answer</summary>

**A — 5,000.** K-fold cross-validation splits data into k equal folds, using each in turn as the validation set while training on the rest — the fold size shrinks as k grows.

Formula: `fold size = total samples / k`

Step: 50,000/10 = 5,000.

Final answer: **5,000 samples**.

</details>

**34.** A disease-screening model (low threshold) catches 95 of 100 actual positives (recall=95%) but also flags 500 healthy patients as false positives. What is the precision?

A. ≈16%
B. 95%
C. 5%
D. 84%

<details><summary>Answer</summary>

**A — ≈16%.** Precision measures what fraction of positive predictions are actually correct — important when false positives (like unnecessary follow-up tests) are costly, distinct from recall which focuses on catching true positives.

Formula: `precision = TP/(TP+FP)`

| Quantity | Value |
|---|---|
| True positives (TP) | 95 |
| False positives (FP) | 500 |
| TP + FP | 595 |

Precision = 95/595 ≈ 0.16.

Final answer: **≈16%**.

*Coverage note: for a fuller treatment of evaluation metrics (ROC-AUC, F1, regression metrics) with more worked examples, see the Machine Learning question bank's Module 3 — this module stays light since it's a direct overview of that same ground, framed for the data-science lifecycle.*

</details>

---

## Module 7: Big Data and Tooling

**35.** A 50 GB file (too large for 8 GB of RAM) is processed in chunks of 2 GB. How many chunks are needed?

A. 25
B. 8
C. ≈6.25
D. 50

<details><summary>Answer</summary>

**A — 25.** When data exceeds available memory, it's processed in fixed-size chunks sequentially — the chunk count is simply the total size divided by chunk size.

Formula: `chunks = total size / chunk size`

Step: 50/2 = 25.

Final answer: **25 chunks**.

</details>

**36.** A 500-million-row dataset is too large to explore fully; a 0.01% sample is taken for initial EDA. How many rows does this sample contain?

A. 50,000
B. 5,000
C. 500,000
D. 5,000,000

<details><summary>Answer</summary>

**A — 50,000.** For very large datasets, a small random sampling fraction still yields a usable EDA sample; sample size scales linearly with the sampling percentage.

Formula: `sample size = total rows × sampling %`

Step: 500,000,000 × 0.0001 = 50,000.

Final answer: **50,000 rows**.

</details>

**37.** A 100 GB dataset is split into Spark partitions of 128 MB each. How many partitions result?

A. ≈782
B. ≈100
C. ≈128
D. ≈1,000

<details><summary>Answer</summary>

**A — ≈782.** Spark splits large datasets into partitions of a target size for parallel processing; the partition count is the total size divided by per-partition size, rounded up since a partial partition still counts as one.

Formula: `partitions = ⌈total size / partition size⌉`

Step 1: 100 GB = 100,000 MB → Step 2: 100,000/128 ≈ 781.25 → Step 3: round up → 782.

Final answer: **≈782 partitions**.

</details>

**38.** A sales table has 5 ordered rows with values `[10,20,15,25,30]`. What is the running total (`SUM() OVER (ORDER BY ...)`) through the 4th row?

A. 70
B. 25
C. 100
D. 40

<details><summary>Answer</summary>

**A — 70.** A SQL window function like `SUM() OVER (ORDER BY ...)` computes a running (cumulative) total up to each row, without collapsing rows the way `GROUP BY` would.

Formula: `running total through row n = sum of values from row 1 to row n`

| Row | Value | Running total |
|---|---|---|
| 1 | 10 | 10 |
| 2 | 20 | 30 |
| 3 | 15 | 45 |
| 4 | 25 | 70 |

Final answer: **70** (running total through row 4).

</details>

**39.** An ETL job processes 2 million records in 30 minutes. What is the processing rate (records/sec)?

A. ≈1,111 records/sec
B. ≈66,667 records/sec
C. ≈2,000 records/sec
D. ≈33,333 records/sec

<details><summary>Answer</summary>

**A — ≈1,111.** Throughput in records/sec is found by converting elapsed time to seconds and dividing the record count by it — a standard way to express ETL job performance.

Formula: `rate = records / time in seconds`

Step 1: 30 min × 60 = 1,800 sec → Step 2: 2,000,000/1,800 ≈ 1,111.

Final answer: **≈1,111 records/sec**.

*Coverage note: Spark partition/executor math and SQL window-function behavior are covered in greater depth in the Data Engineering and DBMS question banks respectively — this module stays light to avoid duplicating that ground.*

</details>

---

## Module 8: Data Visualization and Storytelling

**40.** A dashboard queries a database every 5 minutes, 24/7. How many queries run per day?

A. 288
B. 24
C. 1,440
D. 12

<details><summary>Answer</summary>

**A — 288.** A recurring job's daily frequency is found by dividing the total minutes in a day by the interval between runs.

Formula: `runs/day = (minutes per day) / interval`

Step: (24×60)/5 = 1,440/5 = 288.

Final answer: **288 queries/day**.

</details>

**41.** A dataset has 42 distinct categories; a chart groups the smallest ones into an "Other" bucket until only 15 bars remain (14 named + 1 "Other"). How many original categories were merged into "Other"?

A. 28
B. 27
C. 15
D. 14

<details><summary>Answer</summary>

**A — 28.** Grouping long-tail categories into an "Other" bucket keeps a chart readable; the merged count is simply the categories that didn't make the cut for their own bar.

Formula: `merged categories = total categories − named bars shown`

Step: 42 − 14 = 28.

Final answer: **28 categories merged into "Other"**.

*Coverage note: choosing the right chart type for the data/audience and communicating insights to non-technical stakeholders are judgment calls, not calculations — this module's calculable content is the query-volume/category-count arithmetic above.*

</details>

---

## Module 9: Model Deployment and MLOps Basics

**42.** A dataset version is 500 MB; the team keeps 10 historical versions for rollback/audit (no deduplication). What is the total storage for all versions?

A. 5 GB
B. 500 MB
C. 50 GB
D. 500 GB

<details><summary>Answer</summary>

**A — 5 GB.** Without deduplication, storing historical versions multiplies the per-version size by the retention count — a simple linear storage cost.

Formula: `total storage = size per version × number of versions kept`

Step: 500 MB × 10 = 5,000 MB = 5 GB.

Final answer: **5 GB**.

</details>

**43.** A drift-monitoring job checks every 6 hours. How many checks occur per week (7 days)?

A. 28
B. 4
C. 168
D. 24

<details><summary>Answer</summary>

**A — 28.** A recurring monitoring job's weekly frequency is the total hours in the period divided by the check interval.

Formula: `checks/week = (hours per week) / interval`

Step: (7×24)/6 = 168/6 = 28.

Final answer: **28 checks/week**.

*Coverage note: for a fuller treatment of model-serving latency, quantization, and drift-detection math, see the Machine Learning question bank's Module 11 — this module stays light to avoid duplicating that ground.*

</details>

---

## Module 10: Case Studies and Applied Problems

**44.** A fraud system flags 2% of all transactions, but only 10% of flagged transactions are actually fraudulent (precision=10%). Out of 1 million monthly transactions, how many are flagged, and how many of those are actually fraudulent?

A. 20,000 flagged; 2,000 actually fraudulent
B. 2,000 flagged; 20,000 fraudulent
C. 20,000 flagged; 20,000 fraudulent
D. 1,000,000 flagged; 100,000 fraudulent

<details><summary>Answer</summary>

**A.** This combines a flag rate (how many transactions get flagged) with precision (what fraction of flagged transactions are truly fraudulent) — two separate rates applied in sequence.

Formula: `flagged = total × flag rate`; `actual fraud among flagged = flagged × precision`

| Step | Computation | Result |
|---|---|---|
| Flagged transactions | 1,000,000 × 0.02 | 20,000 |
| Actually fraudulent (of flagged) | 20,000 × 0.10 | 2,000 |

Final answer: **20,000 flagged; 2,000 actually fraudulent**.

</details>

**45.** Demand forecasting: actual=[100,200,150], forecast=[110,180,160]. What is the Mean Absolute Percentage Error (MAPE)?

A. ≈8.89%
B. 10%
C. 6.67%
D. 26.67%

<details><summary>Answer</summary>

**A — ≈8.89%.** MAPE averages the absolute forecast error as a percentage of the actual value across periods, giving a scale-independent measure of forecast accuracy.

Formula: `MAPE = (1/n) × Σ(|actual − forecast|/actual) × 100`

| Period | Actual | Forecast | % Error |
|---|---|---|---|
| 1 | 100 | 110 | \|100−110\|/100 = 10% |
| 2 | 200 | 180 | \|200−180\|/200 = 10% |
| 3 | 150 | 160 | \|150−160\|/150 ≈ 6.67% |

Average = (10+10+6.67)/3 ≈ 8.89%.

Final answer: **≈8.89%**.

</details>

**46.** A customer has average annual revenue of $1,200 and an average 3-year retention tenure. What is the customer lifetime value (LTV), and if a retention campaign saves 50 customers from churning, what total LTV is preserved?

A. LTV=$3,600/customer; $180,000 total preserved
B. LTV=$3,600; $60,000 total
C. LTV=$1,200; $60,000 total
D. LTV=$1,200; $180,000 total

<details><summary>Answer</summary>

**A.** Customer lifetime value approximates the total revenue a business expects from a customer over their relationship, used here to quantify the value saved by a retention campaign.

Formula: `LTV = average annual revenue × average tenure (years)`; `total preserved = LTV × customers retained`

Step 1: LTV = $1,200 × 3 = $3,600 per customer → Step 2: 50 × $3,600 = $180,000.

Final answer: **LTV = $3,600/customer; $180,000 total preserved**.

*Coverage note: designing an end-to-end case study from raw data to a deployed insight is an open-ended exercise — this module's calculable content is the business-impact arithmetic above.*

</details>
