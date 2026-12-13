# Machine Learning — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam and ML-interview numerical patterns (confusion-matrix metrics, gradient-descent traces, entropy/Gini/information-gain calculations, kernel/distance math, Bayes' theorem posteriors, PCA variance explained) — not claimed citations to specific papers. Modules with little genuine numerical content (ML workflow overview, ensemble-technique definitions) are flagged with a coverage note rather than padded with filler.

---

## Module 1: Introduction to Machine Learning

**1.** A dataset of 10,000 samples is split 80/20 into train/test sets. How many samples go to each?

A. 8,000 train; 2,000 test
B. 5,000; 5,000
C. 9,000; 1,000
D. 2,000; 8,000

<details><summary>Answer</summary>

**A.** `10,000 × 0.8 = 8,000`; `10,000 × 0.2 = 2,000`.

</details>

**2.** Manually labeling 1,000 samples for a supervised-learning dataset costs $0.50/label. What is the total labeling cost?

A. $500
B. $50
C. $5,000
D. $1,000

<details><summary>Answer</summary>

**A — $500.** `1,000 × $0.50 = $500`.

*Coverage note: the conceptual distinction between supervised/unsupervised/reinforcement learning, and the stages of the ML workflow, is definitional — this module's calculable content is data-volume/cost arithmetic, as above.*

</details>

---

## Module 2: Linear Models

**3.** Linear regression predictions=[3,5,7], actual=[2,5,8]. What is the Mean Squared Error (MSE)?

A. ≈0.667
B. 2
C. 0.33
D. 1

<details><summary>Answer</summary>

**A.** Errors `=[1,0,-1]`, squared `=[1,0,1]`. `MSE = (1+0+1)/3 = 2/3 ≈ 0.667`.

</details>

**4.** For cost `J(w)=w²` (so `dJ/dw=2w`), current `w=5`, learning rate=0.1. What is `w` after one gradient-descent update?

A. 4
B. 5
C. 3
D. 4.5

<details><summary>Answer</summary>

**A — 4.** `w_new = w − lr×gradient = 5 − 0.1×(2×5) = 5 − 1 = 4`.

</details>

**5.** Continuing the same update rule (`w ← w − 0.1×2w`) from `w=5`, what is `w` after exactly 3 updates?

A. 2.56
B. 4
C. 3.2
D. 1

<details><summary>Answer</summary>

**A — 2.56.** `w₀=5 → w₁=5−0.1×10=4 → w₂=4−0.1×8=3.2 → w₃=3.2−0.1×6.4=2.56`.

</details>

**6.** For logistic regression with linear combination `z=2`, what is `sigmoid(z) = 1/(1+e^-z)`?

A. ≈0.881
B. 0.5
C. ≈0.731
D. ≈0.953

<details><summary>Answer</summary>

**A — ≈0.881.** `1/(1+e^-2) = 1/(1+0.1353) ≈ 0.881`.

</details>

**7.** A sample has predicted probability=0.62. At threshold=0.5, how is it classified? At threshold=0.65 (same probability), how is it classified?

A. Positive at threshold 0.5; negative at threshold 0.65
B. Positive in both cases
C. Negative in both cases
D. Negative at 0.5; positive at 0.65

<details><summary>Answer</summary>

**A.** `0.62 > 0.5` → positive. `0.62 < 0.65` → negative. The same probability flips classification purely based on the chosen threshold.

</details>

**8.** Weights=[2,-3,1], Ridge (L2) `λ=0.1`. What is the L2 penalty (`λ × Σw²`)?

A. 1.4
B. 14
C. 0.14
D. 140

<details><summary>Answer</summary>

**A — 1.4.** `0.1 × (4+9+1) = 0.1×14 = 1.4`.

</details>

**9.** Same weights=[2,-3,1], Lasso (L1) `λ=0.1`. What is the L1 penalty (`λ × Σ|w|`)?

A. 0.6
B. 6
C. 0.06
D. 60

<details><summary>Answer</summary>

**A — 0.6.** `0.1 × (2+3+1) = 0.1×6 = 0.6`.

</details>

**10.** A 5-class classification problem uses the one-vs-rest (OvR) strategy. How many binary classifiers does this require?

A. 5
B. 10
C. 4
D. 25

<details><summary>Answer</summary>

**A — 5.** One binary classifier per class ("this class vs. all others").

</details>

**11.** A softmax layer outputs `[0.1, 0.3, 0.4, 0.2]` for 4 classes. Do these sum to 1 (a valid probability distribution)?

A. Yes — sum = 1.0
B. No — sum = 0.9
C. No — sum = 1.1
D. Cannot be determined

<details><summary>Answer</summary>

**A.** `0.1+0.3+0.4+0.2 = 1.0`.

</details>

**12.** Elastic Net combines L1 and L2 with `L1 ratio=0.5`, `λ=0.1`, weights=[2,-3,1]. What is the combined penalty (`λ×(0.5×Σ|w| + 0.5×Σw²)`)?

A. 1.0
B. 0.6
C. 1.4
D. 2.0

<details><summary>Answer</summary>

**A — 1.0.** `0.1 × (0.5×6 + 0.5×14) = 0.1 × (3+7) = 0.1×10 = 1.0`.

</details>

---

## Module 3: Model Evaluation

**13.** Confusion matrix: TP=40, FP=10, FN=5, TN=45. What is the accuracy?

A. 85%
B. 80%
C. 90%
D. 75%

<details><summary>Answer</summary>

**A — 85%.** `(40+45)/100 = 85%`.

</details>

**14.** Using the same matrix, what is the precision?

A. 80%
B. 89%
C. 85%
D. 50%

<details><summary>Answer</summary>

**A — 80%.** `TP/(TP+FP) = 40/50 = 80%`.

</details>

**15.** Using the same matrix, what is the recall?

A. ≈88.9%
B. 80%
C. 85%
D. 90%

<details><summary>Answer</summary>

**A — ≈88.9%.** `TP/(TP+FN) = 40/45 ≈ 0.889`.

</details>

**16.** Using precision=80% and recall≈88.9% (MCQs 14–15), what is the F1 score?

A. ≈84.2%
B. 84.5%
C. 80%
D. 88.9%

<details><summary>Answer</summary>

**A — ≈84.2%.** `F1 = 2×(P×R)/(P+R) = 2×(0.8×0.889)/(0.8+0.889) ≈ 2×0.7112/1.689 ≈ 0.842`.

</details>

**17.** A 10,000-sample dataset uses 5-fold cross-validation. How many samples are in each fold's validation set, and how many are used for training per iteration?

A. 2,000 validation; 8,000 training
B. 5,000; 5,000
C. 1,000; 9,000
D. 2,000; 10,000

<details><summary>Answer</summary>

**A.** `10,000/5 = 2,000` per fold (held out for validation); the remaining `10,000−2,000=8,000` are used for training in that iteration.

</details>

**18.** Predictions=[10,20,30], actual=[12,18,33]. What are the MSE and RMSE?

A. MSE≈5.67; RMSE≈2.38
B. MSE=17; RMSE=4.12
C. MSE=5; RMSE=2.24
D. MSE=9; RMSE=3

<details><summary>Answer</summary>

**A.** Errors `=[-2,2,-3]`, squared `=[4,4,9]`, sum=17. `MSE=17/3≈5.67`. `RMSE=√5.67≈2.38`.

</details>

**19.** Using the same errors `[-2,2,-3]`, what is the Mean Absolute Error (MAE)?

A. ≈2.33
B. 5.67
C. 7
D. 2.38

<details><summary>Answer</summary>

**A — ≈2.33.** `(2+2+3)/3 = 7/3 ≈ 2.33`.

</details>

**20.** Actual=[2,4,6], predicted=[3,4,5], mean(actual)=4. What is R² (`1 − SS_res/SS_tot`)?

A. 0.75
B. 0.25
C. 0.5
D. 1.0

<details><summary>Answer</summary>

**A — 0.75.** `SS_res = (2-3)²+(4-4)²+(6-5)² = 1+0+1 = 2`. `SS_tot = (2-4)²+(4-4)²+(6-4)² = 4+0+4 = 8`. `R² = 1 − 2/8 = 0.75`.

</details>

**21.** A classifier has ROC-AUC = 0.5. What does this indicate about its predictive power?

A. Equivalent to random guessing (no skill)
B. A perfect classifier
C. The worst possible classifier
D. 70% accurate

<details><summary>Answer</summary>

**A.** `AUC=0.5` means the classifier distinguishes classes no better than chance; `AUC=1.0` would be perfect.

</details>

---

## Module 4: Tree-Based Methods

**22.** A node has 10 samples: 6 class A, 4 class B. What is the Gini impurity (`1 − Σp²`)?

A. 0.48
B. 0.52
C. 0.24
D. 0.6

<details><summary>Answer</summary>

**A — 0.48.** `1 − ((0.6)² + (0.4)²) = 1 − (0.36+0.16) = 1 − 0.52 = 0.48`.

</details>

**23.** Using the same node (6A/4B), what is the entropy (`−Σp log₂p`)?

A. ≈0.971
B. 0.48
C. 0.52
D. 1.0

<details><summary>Answer</summary>

**A — ≈0.971.** `−(0.6×log₂0.6 + 0.4×log₂0.4) = −(0.6×(−0.737) + 0.4×(−1.322)) ≈ 0.971`.

</details>

**24.** Splitting the node (parent entropy≈0.971) into a left child (5 samples, 5A/0B, entropy=0) and right child (5 samples, 1A/4B, entropy≈0.722). What is the Information Gain?

A. ≈0.61
B. ≈0.971
C. ≈0.361
D. 0.5

<details><summary>Answer</summary>

**A — ≈0.61.** Weighted child entropy `= 0.5×0 + 0.5×0.722 = 0.361`. `IG = 0.971 − 0.361 ≈ 0.61`.

</details>

**25.** A random forest draws `√p` features per split from a dataset with 100 features. How many features are considered at each split?

A. 10
B. 100
C. 50
D. 33

<details><summary>Answer</summary>

**A — 10.** `√100 = 10`.

</details>

**26.** Bootstrap sampling (with replacement) from N samples, as N grows large, leaves what fraction of samples "out-of-bag" (never selected) for a given tree, using the limit `(1-1/N)^N ≈ 1/e`?

A. ≈36.8%
B. 50%
C. 63.2%
D. 10%

<details><summary>Answer</summary>

**A — ≈36.8%.** `1/e ≈ 0.368`.

</details>

**27.** AdaBoost: for a weak learner with error rate=0.2, the boosting weight `α = 0.5×ln((1-error)/error) = 0.5×ln(4) ≈ 0.693`. What factor does a misclassified sample's weight get multiplied by (`e^α`)?

A. ≈2.0× (weight roughly doubles)
B. ≈1.0× (no change)
C. ≈4.0×
D. ≈0.5×

<details><summary>Answer</summary>

**A — ≈2.0×.** `e^0.693 = e^(0.5×ln4) = 4^0.5 = 2`.

</details>

**28.** A boosting ensemble reduces error from 40% (learner 1) to 15% (learner 3, after reweighting). What is the absolute percentage-point drop, and the relative reduction?

A. 25 pp absolute drop; 62.5% relative reduction
B. 15 pp drop; 37.5% relative
C. 25 pp drop; 25% relative
D. 40 pp drop; 100% relative

<details><summary>Answer</summary>

**A.** Absolute `= 40−15 = 25` pp. Relative `= 25/40 = 62.5%`.

</details>

**29.** A tree model assigns raw feature-importance scores `[3, 5, 2]` (sum=10). What are the normalized importance percentages?

A. [30%, 50%, 20%]
B. [3%, 5%, 2%]
C. [33%, 33%, 33%]
D. [60%, 100%, 40%]

<details><summary>Answer</summary>

**A.** Each score divided by the sum of 10: `3/10=30%`, `5/10=50%`, `2/10=20%`.

</details>

---

## Module 5: SVM and Instance-Based Methods

**30.** A linear SVM has weight vector `w=(3,4)`. The margin width is `2/||w||`. What is the margin?

A. 0.4
B. 2.5
C. 5
D. 0.8

<details><summary>Answer</summary>

**A — 0.4.** `||w|| = √(3²+4²) = 5`. `margin = 2/5 = 0.4`.

</details>

**31.** kNN: query point=(2,3), training point=(5,7). What is the Euclidean distance between them?

A. 5
B. 7
C. 25
D. 4

<details><summary>Answer</summary>

**A — 5.** `√((5-2)²+(7-3)²) = √(9+16) = √25 = 5`.

</details>

**32.** With k=3, the 3 nearest neighbors have classes `[A, A, B]`. What is the kNN majority-vote classification?

A. A (2 of 3 votes)
B. B
C. Tie
D. Cannot be determined

<details><summary>Answer</summary>

**A.** A wins 2 of 3 votes.

</details>

**33.** With k=5, the 5 nearest neighbors have classes `[A, A, B, B, C]`. What is the majority-vote result?

A. Tie between A and B (2 each)
B. Clear majority for A
C. Clear majority for B
D. C wins with 1 vote

<details><summary>Answer</summary>

**A.** A and B are tied at 2 votes each; C has only 1 — no outright majority exists.

</details>

**34.** For binary classification, why is k usually chosen as an odd number? With k=4 and votes `[A,A,B,B]`, what happens? With k=5 (odd), can a 2-way tie ever occur?

A. k=4 can tie 2-2; k=5 (odd) can never tie in a binary vote
B. k=4 always works fine
C. Odd k is arbitrary, with no mathematical reason
D. Even k is always better

<details><summary>Answer</summary>

**A.** An even k can split evenly between exactly 2 classes (as `[A,A,B,B]` does), forcing a tie-break; an odd total can never split evenly between just 2 groups, so odd k avoids ties entirely in binary classification.

</details>

**35.** A polynomial kernel `K(x,y)=(x·y+1)²` for `x=(1,2)`, `y=(3,1)`. What is `K(x,y)`?

A. 36
B. 25
C. 6
D. 49

<details><summary>Answer</summary>

**A — 36.** `x·y = 1×3+2×1 = 5`. `K = (5+1)² = 36`.

</details>

**36.** An RBF kernel `K(x,y)=e^(-γ||x-y||²)`, `γ=0.5`, `x=(0,0)`, `y=(1,1)`. What is `K(x,y)`?

A. ≈0.368
B. 0.5
C. 1.0
D. ≈0.135

<details><summary>Answer</summary>

**A — ≈0.368.** `||x-y||² = 1+1 = 2`. `K = e^(-0.5×2) = e^-1 ≈ 0.368`.

</details>

**37.** A trained linear SVM on 100 training points has only 12 points lying on or inside the margin (the support vectors). What fraction of the training data actually influences the decision boundary?

A. 12%
B. 100%
C. 50%
D. 88%

<details><summary>Answer</summary>

**A — 12%.** `12/100 = 12%` — non-support-vector points contribute zero to the learned weight vector.

</details>

---

## Module 6: Unsupervised Learning

**38.** A k-means cluster has 3 points: (1,2), (3,4), (5,6). What is the updated centroid (mean of each coordinate)?

A. (3, 4)
B. (5, 6)
C. (1, 2)
D. (3, 3)

<details><summary>Answer</summary>

**A — (3,4).** `((1+3+5)/3, (2+4+6)/3) = (3, 4)`.

</details>

**39.** A k-means run converges after 7 iterations; each iteration takes 50 ms. What is the total clustering time?

A. 350 ms
B. 50 ms
C. 700 ms
D. 7,000 ms

<details><summary>Answer</summary>

**A — 350 ms.** `7 × 50 = 350`.

</details>

**40.** WCSS values for k=2,3,4,5 are 500, 300, 280, 270. Using the "elbow method," which k would typically be chosen?

A. k=3 (biggest marginal drop — the elbow)
B. k=2 (fewest clusters)
C. k=5 (lowest WCSS)
D. k=4

<details><summary>Answer</summary>

**A.** The drop from k=2→3 is `500−300=200`, versus much smaller drops afterward (`300→280=20`, `280→270=10`) — k=3 is where the "elbow" (diminishing returns) appears.

</details>

**41.** As a dendrogram's cut height decreases (a stricter similarity requirement for merging), what happens to the number of resulting clusters?

A. It increases (lower cut height → more, smaller clusters)
B. It decreases
C. It stays the same
D. It depends only on dataset size

<details><summary>Answer</summary>

**A.** A lower cut height requires more similarity to merge, leaving more (and smaller) distinct clusters unmerged.

</details>

**42.** DBSCAN uses `minPts=5`. A point has 7 other points within its `eps` radius (8 including itself). Using the convention that the point itself counts toward `minPts`, is it a core point?

A. Yes — it has enough neighbors within eps (8 ≥ 5)
B. No — insufficient neighbors
C. Cannot be determined
D. It is only a border point

<details><summary>Answer</summary>

**A.** With 8 points (itself + 7 neighbors) ≥ `minPts=5`, this qualifies as a core point.

</details>

**43.** PCA eigenvalues of the covariance matrix are `[8, 5, 2, 1]` (sum=16) for 4 original features. What percentage of total variance is explained by the first 2 principal components?

A. 81.25%
B. 50%
C. 62.5%
D. 93.75%

<details><summary>Answer</summary>

**A — 81.25%.** `(8+5)/16 = 13/16 = 0.8125`.

</details>

**44.** Using the same eigenvalues, to retain at least 90% of variance, how many principal components must be kept?

A. 3 components (93.75% cumulative, first to exceed 90%)
B. 2 components (81.25%, insufficient)
C. 1 component
D. 4 components (all, 100%)

<details><summary>Answer</summary>

**A.** Cumulative variance: PC1=50%, PC1+2=81.25%, PC1+2+3=`(8+5+2)/16=93.75%` — the first point exceeding 90%.

</details>

---

## Module 7: Probabilistic and Generative Models

**45.** A spam dataset has 1,000 emails: 300 spam, 700 not spam. What is the prior probability `P(spam)`?

A. 30%
B. 70%
C. 50%
D. 3%

<details><summary>Answer</summary>

**A — 30%.** `300/1,000 = 30%`.

</details>

**46.** Among the 300 spam emails, 180 contain the word "free." What is `P(free | spam)`?

A. 60%
B. 18%
C. 30%
D. 40%

<details><summary>Answer</summary>

**A — 60%.** `180/300 = 60%`.

</details>

**47.** Using `P(spam)=0.3`, `P(free|spam)=0.6`, `P(free)=0.25` (overall), what is `P(spam|free)` via Bayes' theorem?

A. 72%
B. 60%
C. 30%
D. 18%

<details><summary>Answer</summary>

**A — 72%.** `P(spam|free) = P(free|spam)×P(spam)/P(free) = (0.6×0.3)/0.25 = 0.18/0.25 = 0.72`.

</details>

**48.** Naive Bayes assumes conditional independence given the class. With `P(free|spam)=0.6` and `P(money|spam)=0.5`, what is the joint likelihood `P(free, money | spam)` under this "naive" assumption?

A. 30% (0.6 × 0.5)
B. 110% (sum, incorrect)
C. 0.6 (max, incorrect)
D. 0.05

<details><summary>Answer</summary>

**A — 30%.** `P(free,money|spam) = P(free|spam) × P(money|spam) = 0.6 × 0.5 = 0.3` — the independence assumption that gives Naive Bayes its name (and that may not actually hold).

</details>

**49.** A Gaussian Mixture Model (GMM) has 3 components. How many mean vectors and covariance matrices does the model learn in total (one of each per component)?

A. 3 means and 3 covariance matrices
B. 1 mean and 1 covariance matrix
C. 3 means only (no covariance, like k-means)
D. 9 means

<details><summary>Answer</summary>

**A.** Each GMM component has its own mean vector and covariance matrix — 3 of each for a 3-component GMM.

</details>

**50.** A Hidden Markov Model has 4 hidden states. How many entries does its state-transition matrix contain (from each state to every other, including self-transitions)?

A. 16
B. 4
C. 8
D. 12

<details><summary>Answer</summary>

**A — 16.** `4 × 4 = 16`.

</details>

---

## Module 8: Feature Engineering and Data Preparation

**51.** A feature has mean=50, std=10. What is the z-score for a value of 65?

A. 1.5
B. 0.15
C. 15
D. 1.0

<details><summary>Answer</summary>

**A — 1.5.** `(65−50)/10 = 1.5`.

</details>

**52.** A feature ranges from min=20 to max=80. What is the min-max normalized value for 50?

A. 0.5
B. 0.3
C. 0.625
D. 0.375

<details><summary>Answer</summary>

**A — 0.5.** `(50−20)/(80−20) = 30/60 = 0.5`.

</details>

**53.** A dataset has 10,000 rows; one feature has 1,500 missing values. What percentage of that feature's values are missing?

A. 15%
B. 5%
C. 1.5%
D. 30%

<details><summary>Answer</summary>

**A — 15%.** `1,500/10,000 = 15%`.

</details>

**54.** SMOTE balances a dataset of 900 majority-class and 100 minority-class samples to a 1:1 ratio. How many synthetic minority samples must be created?

A. 800 (minority becomes 900)
B. 100
C. 900
D. 9

<details><summary>Answer</summary>

**A — 800.** `900 − 100 = 800` new samples bring the minority class up to 900, matching the majority.

</details>

**55.** Using inverse-frequency class weighting (`weight = total/(classes × class_count)`) on the same 900:100 dataset, what weight is assigned to the minority class?

A. 5 (versus ≈0.556 for the majority)
B. 0.556
C. 1 (equal weighting)
D. 9 (simple ratio, incorrect)

<details><summary>Answer</summary>

**A — 5.** `weight_minority = 1,000/(2×100) = 5`. (For comparison, `weight_majority = 1,000/(2×900) ≈ 0.556`.)

</details>

**56.** A dataset starts with 200 features; a selection method retains 35 as most predictive. What percentage of original features are dropped?

A. 82.5%
B. 17.5%
C. 35%
D. 65%

<details><summary>Answer</summary>

**A — 82.5%.** Dropped `= 200−35 = 165`. `165/200 = 82.5%`.

</details>

**57.** A categorical feature has 12 distinct categories. Using full one-hot encoding, how many new binary columns are created? Using drop-first encoding instead, how many?

A. 12 (full) or 11 (drop-first)
B. 1 column
C. 144 columns
D. 24 columns

<details><summary>Answer</summary>

**A.** Full one-hot: one column per category `= 12`. Drop-first (avoiding the dummy-variable trap): `12−1 = 11`.

</details>

**58.** 1 million rows of 5-category data are sampled at 0.05% for quick exploration. How many rows does the sample contain?

A. 500
B. 5,000
C. 50,000
D. 50

<details><summary>Answer</summary>

**A — 500.** `1,000,000 × 0.0005 = 500`.

*Coverage note: the qualitative discussion of handling-missing-data strategies and feature-scaling choice (standardization vs. normalization) is conceptual — this module's calculable content is the percentage/ratio arithmetic above.*

</details>

---

## Module 9: Model Selection and Hyperparameter Tuning

**59.** A grid search tests `learning_rate ∈ {0.01,0.1,1}` (3 values), `max_depth ∈ {3,5,7,9}` (4 values), `n_estimators ∈ {50,100}` (2 values). How many total combinations does an exhaustive grid search evaluate?

A. 24
B. 9
C. 12
D. 18

<details><summary>Answer</summary>

**A — 24.** `3 × 4 × 2 = 24`.

</details>

**60.** Using the 24-combination grid from MCQ 59 with 5-fold cross-validation per combination, how many total model-fitting operations occur?

A. 120
B. 24
C. 5
D. 29

<details><summary>Answer</summary>

**A — 120.** `24 × 5 = 120`.

</details>

**61.** Grid search (24 combos × 2 min/fit, ignoring CV folds for simplicity) takes 48 minutes total. Random search samples only 10 random combinations. How long does random search take, and what time is saved?

A. 20 min; 28 min saved
B. 24 min; 24 min saved
C. 10 min; 38 min saved
D. Equal time

<details><summary>Answer</summary>

**A.** `10 × 2 = 20 min`. Saved `= 48 − 20 = 28 min`.

</details>

**62.** A stacking ensemble's 3 base learners predict probabilities `[0.6, 0.8, 0.7]` for a sample; the meta-learner simply averages them. What is the combined prediction?

A. 0.7
B. 0.8
C. 2.1
D. 0.233

<details><summary>Answer</summary>

**A — 0.7.** `(0.6+0.8+0.7)/3 = 2.1/3 = 0.7`.

</details>

**63.** A single model has prediction variance=4. Bagging with 10 independent models (averaged) reduces variance by a factor of N under the idealized independence assumption. What is the new variance?

A. 0.4
B. 4
C. 40
D. 0.04

<details><summary>Answer</summary>

**A — 0.4.** `4/10 = 0.4`.

</details>

**64.** Fitting a feature scaler on all 10,000 samples (including the test set) *before* the train/test split causes data leakage. The correct approach fits the scaler only on the 80% training split. How many samples correctly determine the scaling parameters, versus the leaky approach?

A. Correct=8,000 (training only); leaky=10,000 (all)
B. Correct=10,000; leaky=8,000
C. Both use the same 8,000
D. Both use the same 10,000

<details><summary>Answer</summary>

**A.** The correct pipeline fits the scaler on only the 8,000 training samples; fitting on all 10,000 (including test data) leaks test-set statistics into training.

*Coverage note: Bayesian optimization as a tuning strategy is described conceptually in the syllabus — this module's calculable content is combinatorics/time-budget arithmetic, as above.*

</details>

---

## Module 10: Introduction to Reinforcement Learning

**65.** Rewards at steps 1,2,3 are `[10,5,2]`, discount factor `γ=0.9`. What is the discounted return `G = r1 + γr2 + γ²r3`?

A. 16.12
B. 17
C. 10
D. 16

<details><summary>Answer</summary>

**A — 16.12.** `10 + 0.9×5 + 0.81×2 = 10 + 4.5 + 1.62 = 16.12`.

</details>

**66.** Q-learning update: `Q(s,a)=2`, `α=0.5`, reward=3, `γ=0.9`, `max Q(s',a')=4`. What is the updated `Q(s,a)`?

A. 4.3
B. 2
C. 4.6
D. 6.6

<details><summary>Answer</summary>

**A — 4.3.** `Q_new = Q + α×(reward + γ×maxQ' − Q) = 2 + 0.5×(3+3.6−2) = 2 + 0.5×4.6 = 4.3`.

</details>

**67.** An agent uses ε-greedy exploration with `ε=0.1`. Over 1,000 action selections, how many are expected to be random (exploratory) versus greedy?

A. 100 random; 900 greedy
B. 500; 500
C. 10; 990
D. 900; 100

<details><summary>Answer</summary>

**A.** `1,000 × 0.1 = 100` random; the remaining `900` greedy.

</details>

**68.** An MDP has 5 states and 3 possible actions per state. How many total state-action pairs exist (e.g., the size of a Q-table)?

A. 15
B. 8
C. 5
D. 3

<details><summary>Answer</summary>

**A — 15.** `5 × 3 = 15`.

</details>

**69.** Value iteration's max state-value change ("delta") halves each iteration: `10→5→2.5→1.25`. Convergence is declared once delta<0.1. How many *more* iterations are needed after reaching 1.25?

A. 4 more iterations
B. 1
C. 2
D. 7

<details><summary>Answer</summary>

**A — 4.** `1.25→0.625→0.3125→0.15625→0.078125` (now below 0.1) — 4 more halvings.

</details>

---

## Module 11: ML Systems and Deployment

**70.** A neural network has 10 million parameters, each stored as a 32-bit float (4 bytes). What is the serialized model file size?

A. 40 MB
B. 10 MB
C. 80 MB
D. 4 MB

<details><summary>Answer</summary>

**A — 40 MB.** `10,000,000 × 4 bytes = 40,000,000 bytes = 40 MB`.

</details>

**71.** The same model is quantized from 32-bit floats to 8-bit integers (4× smaller per parameter). What is the new file size?

A. 10 MB
B. 20 MB
C. 5 MB
D. 40 MB

<details><summary>Answer</summary>

**A — 10 MB.** `40 MB / 4 = 10 MB`.

</details>

**72.** Batch inference processes 10,000 samples in 5 seconds total. Real-time inference costs 20 ms overhead + 0.5 ms compute per individual request. For the same 10,000 samples, how much longer does real-time inference take in total?

A. 200 sec longer
B. 195 sec longer
C. 20 sec longer
D. 0 (same)

<details><summary>Answer</summary>

**A.** Real-time `= 10,000 × 20.5 ms = 205,000 ms = 205 sec`. Batch `= 5 sec`. Difference `= 200 sec`.

</details>

**73.** A monitoring system flags drift if a feature's mean shifts by more than 2 standard deviations from baseline (mean=50, std=5). Production data currently shows a mean of 63. Is this flagged as drift, and by how many standard deviations does it exceed the bound?

A. Yes — flagged; 2.6 standard deviations from baseline
B. No — within bounds
C. Yes — exactly at 2.0 std
D. Cannot be determined

<details><summary>Answer</summary>

**A.** `(63−50)/5 = 2.6` standard deviations, exceeding the 2-std threshold.

</details>

**74.** A model-serving API handles 500 predictions/sec at 20 ms average latency, with 20 concurrent worker threads. Theoretical max throughput `= workers/latency = 20/0.02 = 1,000` predictions/sec. Does the system have headroom?

A. Yes — 500 < the 1,000 theoretical max; the system has headroom
B. No — 500 exceeds capacity
C. Exactly at capacity
D. Cannot be determined

<details><summary>Answer</summary>

**A.** `500 < 1,000` — plenty of headroom at the current load.

</details>

**75.** Model A converts 5% of users; Model B converts 5.5%. What is the absolute lift versus the relative lift, and which framing makes the result sound larger?

A. Relative lift (10%) sounds larger; absolute lift (0.5 pp) is the same underlying change
B. Absolute lift (0.5) is larger
C. Both are identical framings
D. Relative lift is 0.5%

<details><summary>Answer</summary>

**A.** Absolute lift `= 5.5%−5% = 0.5` percentage points. Relative lift `= 0.5/5 = 10%` — the same change, described two ways, with very different "impressiveness."

</details>

---

## Module 12: Applied Problems and Case Studies

**76.** A dataset is 95% ham, 5% spam. A "dumb" classifier that always predicts "ham" achieves what accuracy, despite catching zero spam?

A. 95% — misleadingly high despite 0% spam recall
B. 50%
C. 5%
D. 0%

<details><summary>Answer</summary>

**A.** It is correct whenever the true label is "ham" (95% of the data), yielding 95% accuracy while being completely useless for catching spam — the classic argument against trusting accuracy alone on imbalanced data.

</details>

**77.** A churn campaign correctly flags 1,400 true churners plus 500 false positives (1,900 contacted total) at $10/contact. It successfully retains 50% of the flagged true churners (700 retained), saving $200/customer retained. What is the net benefit?

A. $121,000 net benefit
B. $140,000
C. $19,000
D. $102,000

<details><summary>Answer</summary>

**A.** Campaign cost `= 1,900 × $10 = $19,000`. Revenue saved `= 700 × $200 = $140,000`. Net `= $140,000 − $19,000 = $121,000`.

</details>

**78.** A credit model approves a loan if predicted default probability < 10%. Of 1,000 applicants, 850 fall below this threshold. What is the approval rate?

A. 85%
B. 15%
C. 10%
D. 90%

<details><summary>Answer</summary>

**A — 85%.** `850/1,000 = 85%`.

</details>

**79.** A recommender system's top-10 list for a user results in 4 actual interactions (clicks/likes). What is precision@10?

A. 40%
B. 4%
C. 60%
D. 10%

<details><summary>Answer</summary>

**A — 40%.** `4/10 = 40%`.

*Coverage note: designing a full end-to-end pipeline for a given business problem is an open-ended design exercise — this module's calculable content is the metric/cost-benefit arithmetic above.*

</details>
