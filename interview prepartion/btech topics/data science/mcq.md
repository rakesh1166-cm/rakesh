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

**A — 80 h.** `200 × 0.4 = 80`.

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

**A — 15%.** `7,500/50,000 = 15%`.

</details>

**3.** A dataset has 10,000 rows; 2% are exact duplicates. How many duplicate rows are removed, and how many remain?

A. 200 removed; 9,800 remain
B. 2,000 removed; 8,000 remain
C. 100 removed; 9,900 remain
D. 9,800 removed; 200 remain

<details><summary>Answer</summary>

**A.** `10,000 × 0.02 = 200` duplicates; `10,000 − 200 = 9,800` remain.

</details>

**4.** Using the IQR method: a feature has Q1=20, Q3=50 (IQR=30). Bounds are `Q1−1.5×IQR` and `Q3+1.5×IQR`. Is a value of 100 an outlier?

A. Yes — 100 > 95 (upper bound)
B. No — within bounds
C. Yes — exactly at the bound
D. Cannot be determined

<details><summary>Answer</summary>

**A.** Lower bound `= 20−45=−25`. Upper bound `= 50+45=95`. Since `100 > 95`, it's flagged as an outlier.

</details>

**5.** A feature has mean=100, std=15. Using a `|z|>3` outlier rule, what value range is considered non-outlier?

A. [55, 145]
B. [70, 130]
C. [40, 160]
D. [85, 115]

<details><summary>Answer</summary>

**A.** `100 ± 3×15 = 100 ± 45 = [55, 145]`.

</details>

**6.** A categorical column has 8 unique values. After full one-hot encoding, how many new binary columns are created?

A. 8
B. 7
C. 1
D. 64

<details><summary>Answer</summary>

**A — 8.** One column per unique category.

</details>

**7.** A column stored as `object` dtype uses 8 bytes/entry (pointer overhead); converting to `category` dtype (5 unique values, integer-coded) reduces this to 1 byte/entry. For 1 million rows, what is the memory saving?

A. 7 MB saved
B. 8 MB saved
C. 1 MB saved
D. 0 (no savings)

<details><summary>Answer</summary>

**A.** Before `= 1,000,000×8 = 8,000,000 bytes = 8 MB`. After `= 1,000,000×1 = 1 MB`. Saving `= 8−1 = 7 MB`.

</details>

**8.** A feature has values `[10,20,30,40,50]` (min=10, max=50, mean=30, std≈14.14). What is the min-max normalized value and the standardized (z-score) value for 30?

A. Normalized=0.5; standardized=0
B. Normalized=0; standardized=0.5
C. Normalized=1; standardized=1
D. Normalized=0.5; standardized=1

<details><summary>Answer</summary>

**A.** Normalized `= (30−10)/(50−10) = 20/40 = 0.5`. Standardized `= (30−30)/14.14 = 0` (since 30 is exactly the mean).

</details>

**9.** A dataset has 10 million rows; analysis needs a representative 5% sample. How many rows does this sample contain?

A. 500,000
B. 50,000
C. 5,000,000
D. 1,000,000

<details><summary>Answer</summary>

**A — 500,000.** `10,000,000 × 0.05 = 500,000`.

</details>

---

## Module 3: Exploratory Data Analysis (EDA)

**10.** Dataset `[4, 8, 15, 16, 23, 42]`. What are the mean and median?

A. Mean=18; median=15.5
B. Mean=15.5; median=18
C. Mean=18; median=18
D. Mean=16; median=15.5

<details><summary>Answer</summary>

**A.** Mean `= 108/6 = 18`. Median (sorted, even count) `= (15+16)/2 = 15.5`.

</details>

**11.** Using the same dataset (mean=18), what are the population variance and standard deviation?

A. Variance≈151.67; std≈12.32
B. Variance=910; std=30.17
C. Variance=151.67; std=151.67
D. Variance=18; std=4.24

<details><summary>Answer</summary>

**A.** Squared deviations: `[196,100,9,4,25,576]`, sum=910. `Variance = 910/6 ≈ 151.67`. `Std = √151.67 ≈ 12.32`.

</details>

**12.** Dataset `[2,3,3,5,7,7,7,9]`. What is the mode?

A. 7
B. 3
C. 5
D. 9

<details><summary>Answer</summary>

**A — 7.** It appears 3 times, the most of any value.

</details>

**13.** Two variables have a Pearson correlation coefficient `r = −0.85`. What does this indicate?

A. Strong negative correlation
B. Strong positive correlation
C. Weak correlation, near zero
D. No correlation

<details><summary>Answer</summary>

**A.** `r` close to `−1` indicates a strong *negative* (inverse) relationship.

</details>

**14.** A study finds `r=0.9` between ice-cream sales and drowning incidents using just 12 months of data. Does this strong correlation prove ice cream sales *cause* drowning?

A. No — likely a confounding variable (warm weather), not direct causation
B. Yes, r=0.9 proves causation
C. Cannot be determined without more data
D. Yes, but only because n=12 is small

<details><summary>Answer</summary>

**A.** This is the classic confounding-variable example: both rise in summer due to warm weather, with no direct causal link between them — correlation never proves causation, regardless of sample size.

</details>

**15.** Sorted dataset `[2,4,6,8,10,12,14,16]`. Using the median-of-halves method, what are Q1, Q3, and the IQR?

A. Q1=5; Q3=13; IQR=8
B. Q1=4; Q3=14; IQR=10
C. Q1=6; Q3=12; IQR=6
D. Q1=2; Q3=16; IQR=14

<details><summary>Answer</summary>

**A.** Lower half `[2,4,6,8]` → Q1=`(4+6)/2=5`. Upper half `[10,12,14,16]` → Q3=`(12+14)/2=13`. IQR `=13−5=8`.

</details>

**16.** A dataset has mean=50, median=40 (mean > median). What does this suggest about the distribution's skew?

A. Right-skewed (positive skew)
B. Left-skewed (negative skew)
C. Perfectly symmetric
D. Cannot be determined

<details><summary>Answer</summary>

**A.** A few high outliers pull the mean above the median, characteristic of right (positive) skew.

</details>

**17.** Two variables have covariance=45, with `std_x=5` and `std_y=9`. What is the Pearson correlation coefficient (`covariance/(std_x×std_y)`)?

A. 1.0
B. 0.45
C. 45
D. 5

<details><summary>Answer</summary>

**A — 1.0.** `45/(5×9) = 45/45 = 1.0` — a perfect positive correlation.

</details>

**18.** A dataset has 12 numeric features. How many unique pairwise correlation values does a full correlation-matrix heatmap display (excluding the diagonal, counting each pair once)?

A. 66
B. 144
C. 132
D. 12

<details><summary>Answer</summary>

**A — 66.** `12×11/2 = 66`.

</details>

---

## Module 4: Statistics and Probability for Data Science

**19.** A fair coin is tossed 10 times. What is the probability of exactly 6 heads?

A. ≈20.5%
B. 50%
C. 10%
D. 60%

<details><summary>Answer</summary>

**A — ≈20.5%.** `C(10,6) × 0.5¹⁰ = 210/1,024 ≈ 0.205`.

</details>

**20.** A score of 85 comes from a distribution with mean=70, std=10. What is its z-score, and approximately what percent of scores fall below it?

A. z=1.5; ≈93.3% below
B. z=1.5; ≈50% below
C. z=15; ≈99.9% below
D. z=0.67; ≈75% below

<details><summary>Answer</summary>

**A.** `z = (85−70)/10 = 1.5`. The standard normal table gives `P(Z<1.5) ≈ 93.3%`.

</details>

**21.** A population has std=20; samples of size n=100 are drawn repeatedly. What is the standard error of the sample mean (`std/√n`)?

A. 2
B. 20
C. 0.2
D. 200

<details><summary>Answer</summary>

**A — 2.** `20/√100 = 20/10 = 2`.

</details>

**22.** A call center receives an average of 5 calls/minute (`λ=5`). Using the Poisson formula `P(X=k) = e^-λ × λᵏ/k!`, what is the probability of exactly 3 calls in a given minute?

A. ≈14.04%
B. ≈20.8%
C. 5%
D. 60%

<details><summary>Answer</summary>

**A — ≈14.04%.** `e^-5 × 5³/3! ≈ 0.006738 × 125/6 ≈ 0.1404`.

</details>

**23.** A t-test comparing two group means yields p=0.03, at significance level α=0.05. Is this statistically significant, and what does it mean for the null hypothesis?

A. Yes — significant (p<α); reject the null hypothesis
B. No — not significant
C. Exactly at the boundary
D. Cannot be determined without sample size

<details><summary>Answer</summary>

**A.** `0.03 < 0.05`, so the result is significant and the null hypothesis (no real difference) is rejected.

</details>

**24.** A chi-square test of independence on a contingency table with 4 rows and 3 columns has how many degrees of freedom (`(rows-1)×(cols-1)`)?

A. 6
B. 12
C. 7
D. 3

<details><summary>Answer</summary>

**A — 6.** `(4−1)×(3−1) = 3×2 = 6`.

</details>

**25.** A sample has mean=100, standard error=5. Using `z=1.96` for a 95% confidence level, what is the 95% confidence interval?

A. [90.2, 109.8]
B. [95, 105]
C. [85, 115]
D. [100, 109.8]

<details><summary>Answer</summary>

**A.** `100 ± 1.96×5 = 100 ± 9.8`.

</details>

**26.** Using significance level α=0.05, what is the probability of a Type I error (falsely rejecting a *true* null hypothesis), by construction of the test?

A. 5%
B. 95%
C. 50%
D. 0%

<details><summary>Answer</summary>

**A — 5%.** α is defined as exactly the Type I error rate.

</details>

**27.** A/B test: Control (A) has 1,000 users, 50 conversions (5%). Treatment (B) has 1,000 users, 65 conversions (6.5%). What are the absolute and relative lift?

A. Absolute=1.5 pp; relative=30%
B. Absolute=1.5%; relative=1.5%
C. Absolute=15 pp; relative=300%
D. Absolute=30%; relative=1.5%

<details><summary>Answer</summary>

**A.** Absolute `= 6.5%−5% = 1.5` pp. Relative `= 1.5/5 = 30%`.

</details>

**28.** Using a common (informal) rule-of-thumb that an A/B test needs ≥100 conversions per group for a reliable read, and the results from MCQ 27 (A=50, B=65 conversions), does either group meet this guideline?

A. No — neither group reaches 100 conversions yet
B. Yes — both exceed 100
C. Only Group B qualifies
D. Only Group A qualifies

<details><summary>Answer</summary>

**A.** Both 50 and 65 are below the 100-conversion heuristic threshold — more data is needed before trusting this result.

</details>

---

## Module 5: Feature Engineering and Selection

**29.** PCA eigenvalues are `[12, 6, 3, 1]` (sum=22). What percentage of variance does the first component alone explain?

A. ≈54.5%
B. ≈27.3%
C. ≈18.2%
D. ≈45.5%

<details><summary>Answer</summary>

**A — ≈54.5%.** `12/22 ≈ 0.545`.

</details>

**30.** A filter method drops any feature with `|correlation to target| < 0.1`. Of 50 candidate features, 38 fall below this threshold. How many survive?

A. 12
B. 38
C. 50
D. 19

<details><summary>Answer</summary>

**A — 12.** `50 − 38 = 12`.

</details>

**31.** Recursive Feature Elimination (RFE) starts with 20 features, removing 1 per iteration until only 5 remain. How many iterations (removals) does this take?

A. 15
B. 5
C. 20
D. 4

<details><summary>Answer</summary>

**A — 15.** `20 − 5 = 15`.

</details>

**32.** A fraud-detection dataset has 1,000,000 transactions, 0.2% fraudulent. How many fraudulent transactions exist?

A. 2,000
B. 200
C. 20,000
D. 2

<details><summary>Answer</summary>

**A — 2,000.** `1,000,000 × 0.002 = 2,000`.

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

**A — 5,000.** `50,000/10 = 5,000`.

</details>

**34.** A disease-screening model (low threshold) catches 95 of 100 actual positives (recall=95%) but also flags 500 healthy patients as false positives. What is the precision?

A. ≈16%
B. 95%
C. 5%
D. 84%

<details><summary>Answer</summary>

**A — ≈16%.** `TP/(TP+FP) = 95/(95+500) = 95/595 ≈ 0.16`.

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

**A — 25.** `50/2 = 25`.

</details>

**36.** A 500-million-row dataset is too large to explore fully; a 0.01% sample is taken for initial EDA. How many rows does this sample contain?

A. 50,000
B. 5,000
C. 500,000
D. 5,000,000

<details><summary>Answer</summary>

**A — 50,000.** `500,000,000 × 0.0001 = 50,000`.

</details>

**37.** A 100 GB dataset is split into Spark partitions of 128 MB each. How many partitions result?

A. ≈782
B. ≈100
C. ≈128
D. ≈1,000

<details><summary>Answer</summary>

**A — ≈782.** `100,000 MB / 128 MB ≈ 781.25`, rounded up to 782 partitions.

</details>

**38.** A sales table has 5 ordered rows with values `[10,20,15,25,30]`. What is the running total (`SUM() OVER (ORDER BY ...)`) through the 4th row?

A. 70
B. 25
C. 100
D. 40

<details><summary>Answer</summary>

**A — 70.** `10+20+15+25 = 70`.

</details>

**39.** An ETL job processes 2 million records in 30 minutes. What is the processing rate (records/sec)?

A. ≈1,111 records/sec
B. ≈66,667 records/sec
C. ≈2,000 records/sec
D. ≈33,333 records/sec

<details><summary>Answer</summary>

**A — ≈1,111.** `2,000,000 / (30×60) = 2,000,000/1,800 ≈ 1,111`.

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

**A — 288.** `(24×60)/5 = 288`.

</details>

**41.** A dataset has 42 distinct categories; a chart groups the smallest ones into an "Other" bucket until only 15 bars remain (14 named + 1 "Other"). How many original categories were merged into "Other"?

A. 28
B. 27
C. 15
D. 14

<details><summary>Answer</summary>

**A — 28.** `42 − 14 = 28` categories merged into the single "Other" bucket.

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

**A — 5 GB.** `500 MB × 10 = 5,000 MB = 5 GB`.

</details>

**43.** A drift-monitoring job checks every 6 hours. How many checks occur per week (7 days)?

A. 28
B. 4
C. 168
D. 24

<details><summary>Answer</summary>

**A — 28.** `(7×24)/6 = 28`.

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

**A.** Flagged `= 1,000,000 × 0.02 = 20,000`. Actual fraud among those `= 20,000 × 0.10 = 2,000`.

</details>

**45.** Demand forecasting: actual=[100,200,150], forecast=[110,180,160]. What is the Mean Absolute Percentage Error (MAPE)?

A. ≈8.89%
B. 10%
C. 6.67%
D. 26.67%

<details><summary>Answer</summary>

**A — ≈8.89%.** Percentage errors: `|100-110|/100=10%`, `|200-180|/200=10%`, `|150-160|/150≈6.67%`. Average `= (10+10+6.67)/3 ≈ 8.89%`.

</details>

**46.** A customer has average annual revenue of $1,200 and an average 3-year retention tenure. What is the customer lifetime value (LTV), and if a retention campaign saves 50 customers from churning, what total LTV is preserved?

A. LTV=$3,600/customer; $180,000 total preserved
B. LTV=$3,600; $60,000 total
C. LTV=$1,200; $60,000 total
D. LTV=$1,200; $180,000 total

<details><summary>Answer</summary>

**A.** `LTV = $1,200 × 3 = $3,600` per customer. `50 × $3,600 = $180,000` total LTV preserved.

*Coverage note: designing an end-to-end case study from raw data to a deployed insight is an open-ended exercise — this module's calculable content is the business-impact arithmetic above.*

</details>
