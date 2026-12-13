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

**A — 8,000 train; 2,000 test.** A train/test split sets aside a portion of the data to evaluate a model on unseen samples, keeping evaluation honest by never training on the test portion.

Formula: `train = N × split_train`, `test = N × split_test`

| Split | Fraction | Samples |
|---|---|---|
| Train | 0.8 | 10,000 × 0.8 = 8,000 |
| Test | 0.2 | 10,000 × 0.2 = 2,000 |

Final answer: 8,000 train / 2,000 test.

</details>

**2.** Manually labeling 1,000 samples for a supervised-learning dataset costs $0.50/label. What is the total labeling cost?

A. $500
B. $50
C. $5,000
D. $1,000

<details><summary>Answer</summary>

**A — $500.** Labeling cost is a straightforward unit-cost calculation important for budgeting supervised-learning data collection.

Formula: `total cost = N × cost_per_label`

Step 1 → N = 1,000 samples, cost/label = $0.50
Step 2 → 1,000 × $0.50 = $500

Final answer: $500.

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

**A — ≈0.667.** MSE measures the average squared difference between predicted and actual values; squaring penalizes larger errors more heavily and keeps the metric differentiable for optimization.

Formula: `MSE = (1/n) × Σ(actual − predicted)²`

| Sample | Actual | Predicted | Error | Error² |
|---|---|---|---|---|
| 1 | 2 | 3 | -1 | 1 |
| 2 | 5 | 5 | 0 | 0 |
| 3 | 8 | 7 | 1 | 1 |
| Sum | | | | 2 |

MSE = 2/3 ≈ 0.667.

Final answer: MSE ≈ 0.667.

</details>

**4.** For cost `J(w)=w²` (so `dJ/dw=2w`), current `w=5`, learning rate=0.1. What is `w` after one gradient-descent update?

A. 4
B. 5
C. 3
D. 4.5

<details><summary>Answer</summary>

**A — 4.** Gradient descent updates a parameter by moving it against the gradient (direction of steepest increase) of the cost function, scaled by a learning rate, to iteratively reduce the cost.

Formula: `w_new = w − lr × dJ/dw`

Step 1 → gradient at w=5: dJ/dw = 2×5 = 10
Step 2 → w_new = 5 − 0.1×10 = 5 − 1 = 4

Final answer: w = 4.

</details>

**5.** Continuing the same update rule (`w ← w − 0.1×2w`) from `w=5`, what is `w` after exactly 3 updates?

A. 2.56
B. 4
C. 3.2
D. 1

<details><summary>Answer</summary>

**A — 2.56.** Repeated gradient-descent updates progressively shrink the parameter toward the minimum of the convex cost function `J(w)=w²`; each step's gradient depends on the current value of w.

Formula: `w_{t+1} = w_t − lr × (2w_t)`

| Iteration | w (start) | Gradient (2w) | Update (lr×grad) | w (end) |
|---|---|---|---|---|
| 1 | 5 | 10 | 1 | 4 |
| 2 | 4 | 8 | 0.8 | 3.2 |
| 3 | 3.2 | 6.4 | 0.64 | 2.56 |

Final answer: w = 2.56 after 3 updates.

</details>

**6.** For logistic regression with linear combination `z=2`, what is `sigmoid(z) = 1/(1+e^-z)`?

A. ≈0.881
B. 0.5
C. ≈0.731
D. ≈0.953

<details><summary>Answer</summary>

**A — ≈0.881.** The sigmoid function squashes any real-valued input into the (0,1) range, letting logistic regression interpret its output as a probability.

Formula: `sigmoid(z) = 1/(1+e^-z)`

Step 1 → e^-2 ≈ 0.1353
Step 2 → 1/(1+0.1353) ≈ 0.881

Final answer: sigmoid(2) ≈ 0.881.

</details>

**7.** A sample has predicted probability=0.62. At threshold=0.5, how is it classified? At threshold=0.65 (same probability), how is it classified?

A. Positive at threshold 0.5; negative at threshold 0.65
B. Positive in both cases
C. Negative in both cases
D. Negative at 0.5; positive at 0.65

<details><summary>Answer</summary>

**A.** Classification threshold is the probability cutoff above which a model outputs the positive class; it is a modeling choice, not something learned directly from the data, and shifting it trades off precision against recall.

Formula: `predict positive if P(y=1|x) ≥ threshold`

| Threshold | Probability | Comparison | Classification |
|---|---|---|---|
| 0.5 | 0.62 | 0.62 > 0.5 | Positive |
| 0.65 | 0.62 | 0.62 < 0.65 | Negative |

Final answer: Positive at threshold 0.5; negative at threshold 0.65 — the same probability flips classification purely based on the chosen threshold.

</details>

**8.** Weights=[2,-3,1], Ridge (L2) `λ=0.1`. What is the L2 penalty (`λ × Σw²`)?

A. 1.4
B. 14
C. 0.14
D. 140

<details><summary>Answer</summary>

**A — 1.4.** L2 (Ridge) regularization adds a penalty proportional to the sum of squared weights, discouraging large coefficients and reducing overfitting without forcing any weight exactly to zero.

Formula: `L2 penalty = λ × Σw²`

| Weight | w² |
|---|---|
| 2 | 4 |
| -3 | 9 |
| 1 | 1 |
| Sum | 14 |

penalty = 0.1 × 14 = 1.4.

Final answer: 1.4.

</details>

**9.** Same weights=[2,-3,1], Lasso (L1) `λ=0.1`. What is the L1 penalty (`λ × Σ|w|`)?

A. 0.6
B. 6
C. 0.06
D. 60

<details><summary>Answer</summary>

**A — 0.6.** L1 (Lasso) regularization penalizes the sum of absolute weight values; unlike L2, it can shrink some weights exactly to zero, performing implicit feature selection.

Formula: `L1 penalty = λ × Σ|w|`

| Weight | &#124;w&#124; |
|---|---|
| 2 | 2 |
| -3 | 3 |
| 1 | 1 |
| Sum | 6 |

penalty = 0.1 × 6 = 0.6.

Final answer: 0.6.

</details>

**10.** A 5-class classification problem uses the one-vs-rest (OvR) strategy. How many binary classifiers does this require?

A. 5
B. 10
C. 4
D. 25

<details><summary>Answer</summary>

**A — 5.** One-vs-rest (OvR) decomposes a multi-class problem into several independent binary classifiers, each trained to separate one class from all the others combined.

Formula: `number of classifiers = number of classes`

Step 1 → 5 classes → 5 "this class vs. rest" classifiers.

Final answer: 5 classifiers.

</details>

**11.** A softmax layer outputs `[0.1, 0.3, 0.4, 0.2]` for 4 classes. Do these sum to 1 (a valid probability distribution)?

A. Yes — sum = 1.0
B. No — sum = 0.9
C. No — sum = 1.1
D. Cannot be determined

<details><summary>Answer</summary>

**A.** Softmax converts a vector of raw scores (logits) into a probability distribution over classes: every output is non-negative and the outputs sum to exactly 1 by construction.

Formula: `Σ softmax(z_i) = 1`

| Class | Probability |
|---|---|
| 1 | 0.1 |
| 2 | 0.3 |
| 3 | 0.4 |
| 4 | 0.2 |
| Sum | 1.0 |

Final answer: Yes, sum = 1.0 — a valid probability distribution.

</details>

**12.** Elastic Net combines L1 and L2 with `L1 ratio=0.5`, `λ=0.1`, weights=[2,-3,1]. What is the combined penalty (`λ×(0.5×Σ|w| + 0.5×Σw²)`)?

A. 1.0
B. 0.6
C. 1.4
D. 2.0

<details><summary>Answer</summary>

**A — 1.0.** Elastic Net blends L1 and L2 penalties via a mixing ratio, combining Lasso's feature-selection sparsity with Ridge's stability when features are correlated.

Formula: `penalty = λ × (ratio×Σ|w| + (1-ratio)×Σw²)`

| Term | Value |
|---|---|
| Σ&#124;w&#124; | 6 |
| Σw² | 14 |
| 0.5×Σ&#124;w&#124; | 3 |
| 0.5×Σw² | 7 |
| Sum | 10 |

penalty = 0.1 × 10 = 1.0.

Final answer: 1.0.

</details>

---

## Module 3: Model Evaluation

**13.** Confusion matrix: TP=40, FP=10, FN=5, TN=45. What is the accuracy?

A. 85%
B. 80%
C. 90%
D. 75%

<details><summary>Answer</summary>

**A — 85%.** Accuracy measures the overall fraction of correct predictions across all classes; it can be misleading on imbalanced data but is a natural starting metric here.

Formula: `Accuracy = (TP+TN)/(TP+TN+FP+FN)`

| | Predicted Positive | Predicted Negative |
|---|---|---|
| Actual Positive | TP = 40 | FN = 5 |
| Actual Negative | FP = 10 | TN = 45 |

Accuracy = (40+45)/100 = 85%.

Final answer: 85%.

</details>

**14.** Using the same matrix, what is the precision?

A. 80%
B. 89%
C. 85%
D. 50%

<details><summary>Answer</summary>

**A — 80%.** Precision measures what fraction of predicted-positive cases are actually positive — it penalizes false positives and matters when false alarms are costly.

Formula: `Precision = TP/(TP+FP)`

| | Predicted Positive | Predicted Negative |
|---|---|---|
| Actual Positive | TP = 40 | FN = 5 |
| Actual Negative | FP = 10 | TN = 45 |

Precision = 40/(40+10) = 40/50 = 80%.

Final answer: 80%.

</details>

**15.** Using the same matrix, what is the recall?

A. ≈88.9%
B. 80%
C. 85%
D. 90%

<details><summary>Answer</summary>

**A — ≈88.9%.** Recall (sensitivity) measures what fraction of actual positives the model successfully catches — it penalizes false negatives and matters when missed positives are costly.

Formula: `Recall = TP/(TP+FN)`

| | Predicted Positive | Predicted Negative |
|---|---|---|
| Actual Positive | TP = 40 | FN = 5 |
| Actual Negative | FP = 10 | TN = 45 |

Recall = 40/(40+5) = 40/45 ≈ 88.9%.

Final answer: ≈88.9%.

</details>

**16.** Using precision=80% and recall≈88.9% (MCQs 14–15), what is the F1 score?

A. ≈84.2%
B. 84.5%
C. 80%
D. 88.9%

<details><summary>Answer</summary>

**A — ≈84.2%.** F1 is the harmonic mean of precision and recall, giving a single balanced score that penalizes extreme imbalance between the two more than a simple average would.

Formula: `F1 = 2×(P×R)/(P+R)`

| Metric | Value |
|---|---|
| Precision | 0.8 |
| Recall | 0.889 |
| P×R | 0.711 |
| P+R | 1.689 |

F1 = 2×0.711/1.689 ≈ 0.842.

Final answer: ≈84.2%.

</details>

**17.** A 10,000-sample dataset uses 5-fold cross-validation. How many samples are in each fold's validation set, and how many are used for training per iteration?

A. 2,000 validation; 8,000 training
B. 5,000; 5,000
C. 1,000; 9,000
D. 2,000; 10,000

<details><summary>Answer</summary>

**A.** K-fold cross-validation repeatedly holds out a different 1/K slice of the data for validation while training on the rest, giving a more robust performance estimate than a single train/test split.

Formula: `validation size = N/K`, `training size = N − N/K`

Step 1 → N/K = 10,000/5 = 2,000 (validation)
Step 2 → 10,000 − 2,000 = 8,000 (training)

Final answer: 2,000 validation; 8,000 training per fold.

</details>

**18.** Predictions=[10,20,30], actual=[12,18,33]. What are the MSE and RMSE?

A. MSE≈5.67; RMSE≈2.38
B. MSE=17; RMSE=4.12
C. MSE=5; RMSE=2.24
D. MSE=9; RMSE=3

<details><summary>Answer</summary>

**A.** MSE/RMSE quantify regression error magnitude; RMSE returns the error to the original units (via the square root), making it more directly interpretable than MSE.

Formula: `MSE = (1/n)Σ(actual-predicted)²`, `RMSE = √MSE`

| Sample | Actual | Predicted | Error | Error² |
|---|---|---|---|---|
| 1 | 12 | 10 | -2 | 4 |
| 2 | 18 | 20 | 2 | 4 |
| 3 | 33 | 30 | -3 | 9 |
| Sum | | | | 17 |

MSE = 17/3 ≈ 5.67. RMSE = √5.67 ≈ 2.38.

Final answer: MSE≈5.67; RMSE≈2.38.

</details>

**19.** Using the same errors `[-2,2,-3]`, what is the Mean Absolute Error (MAE)?

A. ≈2.33
B. 5.67
C. 7
D. 2.38

<details><summary>Answer</summary>

**A — ≈2.33.** MAE averages the absolute (unsquared) errors, so unlike MSE/RMSE it weights all error sizes linearly rather than penalizing large errors disproportionately.

Formula: `MAE = (1/n)Σ|actual-predicted|`

| Sample | Error | &#124;Error&#124; |
|---|---|---|
| 1 | -2 | 2 |
| 2 | 2 | 2 |
| 3 | -3 | 3 |
| Sum | | 7 |

MAE = 7/3 ≈ 2.33.

Final answer: ≈2.33.

</details>

**20.** Actual=[2,4,6], predicted=[3,4,5], mean(actual)=4. What is R² (`1 − SS_res/SS_tot`)?

A. 0.75
B. 0.25
C. 0.5
D. 1.0

<details><summary>Answer</summary>

**A — 0.75.** R² (coefficient of determination) measures the proportion of variance in the target explained by the model, comparing residual error against the variance of simply predicting the mean every time.

Formula: `R² = 1 − SS_res/SS_tot`

| Sample | Actual | Predicted | (Actual-Pred)² | (Actual-Mean)² |
|---|---|---|---|---|
| 1 | 2 | 3 | 1 | 4 |
| 2 | 4 | 4 | 0 | 0 |
| 3 | 6 | 5 | 1 | 4 |
| Sum | | | 2 (SS_res) | 8 (SS_tot) |

R² = 1 − 2/8 = 0.75.

Final answer: 0.75.

</details>

**21.** A classifier has ROC-AUC = 0.5. What does this indicate about its predictive power?

A. Equivalent to random guessing (no skill)
B. A perfect classifier
C. The worst possible classifier
D. 70% accurate

<details><summary>Answer</summary>

**A.** ROC-AUC measures a classifier's ability to rank a random positive example above a random negative one across all thresholds; it summarizes discrimination power independent of any single operating threshold.

Formula: `AUC ∈ [0,1]`, with AUC=0.5 meaning no discrimination

Step 1 → AUC = 0.5 → the classifier ranks positives above negatives no more often than chance (AUC=1.0 would be perfect).

Final answer: Equivalent to random guessing (no skill).

</details>

---

## Module 4: Tree-Based Methods

**22.** A node has 10 samples: 6 class A, 4 class B. What is the Gini impurity (`1 − Σp²`)?

A. 0.48
B. 0.52
C. 0.24
D. 0.6

<details><summary>Answer</summary>

**A — 0.48.** Gini impurity measures how "mixed" the classes are at a node — it is 0 for a pure node (all one class) and peaks when classes are evenly split; decision trees choose splits that minimize the weighted Gini of child nodes.

Formula: `Gini = 1 − Σp_i²`

| Class | Count | p | p² |
|---|---|---|---|
| A | 6 | 0.6 | 0.36 |
| B | 4 | 0.4 | 0.16 |
| Total | 10 | 1.0 | Σp² = 0.52 |

Gini = 1 − 0.52 = 0.48.

Final answer: 0.48.

</details>

**23.** Using the same node (6A/4B), what is the entropy (`−Σp log₂p`)?

A. ≈0.971
B. 0.48
C. 0.52
D. 1.0

<details><summary>Answer</summary>

**A — ≈0.971.** Entropy measures the amount of "disorder" or uncertainty in a node's class distribution using information theory; like Gini it is 0 for a pure node and maximal at an even split (entropy=1 for 2 classes at 50/50).

Formula: `Entropy = −Σ p_i log₂(p_i)`

| Class | Count | p | log₂(p) | -p×log₂(p) |
|---|---|---|---|---|
| A | 6 | 0.6 | -0.737 | 0.442 |
| B | 4 | 0.4 | -1.322 | 0.529 |
| Total | 10 | 1.0 | | 0.971 |

Final answer: Entropy ≈ 0.971.

</details>

**24.** Splitting the node (parent entropy≈0.971) into a left child (5 samples, 5A/0B, entropy=0) and right child (5 samples, 1A/4B, entropy≈0.722). What is the Information Gain?

A. ≈0.61
B. ≈0.971
C. ≈0.361
D. 0.5

<details><summary>Answer</summary>

**A — ≈0.61.** Information Gain measures how much a split reduces entropy (uncertainty): the parent node's entropy minus the weighted average entropy of its children. A tree picks the split that maximizes this gain.

Formula: `IG = Entropy(parent) − Σ (n_child/n_parent) × Entropy(child)`

```
Parent (10 samples, entropy ≈ 0.971)
├── Left child  (5 samples, 5A/0B, entropy = 0)
└── Right child (5 samples, 1A/4B, entropy ≈ 0.722)
```

| Node | Samples | Weight | Entropy | Weighted entropy |
|---|---|---|---|---|
| Left | 5 | 0.5 | 0 | 0 |
| Right | 5 | 0.5 | 0.722 | 0.361 |
| Weighted sum | | | | 0.361 |

IG = 0.971 − 0.361 ≈ 0.61.

Final answer: ≈0.61.

</details>

**25.** A random forest draws `√p` features per split from a dataset with 100 features. How many features are considered at each split?

A. 10
B. 100
C. 50
D. 33

<details><summary>Answer</summary>

**A — 10.** Random forests inject diversity among trees by considering only a random subset of features (commonly `√p`) at each split, decorrelating the trees and reducing ensemble variance.

Formula: `features per split = √p`

Step 1 → √100 = 10.

Final answer: 10 features.

</details>

**26.** Bootstrap sampling (with replacement) from N samples, as N grows large, leaves what fraction of samples "out-of-bag" (never selected) for a given tree, using the limit `(1-1/N)^N ≈ 1/e`?

A. ≈36.8%
B. 50%
C. 63.2%
D. 10%

<details><summary>Answer</summary>

**A — ≈36.8%.** Bootstrap sampling draws N samples with replacement from N original samples; as N grows large, a fixed fraction of samples are never drawn for a given tree ("out-of-bag"), which can be used as a free validation set.

Formula: `P(not selected) = (1-1/N)^N → 1/e as N→∞`

Step 1 → 1/e ≈ 0.368.

Final answer: ≈36.8% out-of-bag.

</details>

**27.** AdaBoost: for a weak learner with error rate=0.2, the boosting weight `α = 0.5×ln((1-error)/error) = 0.5×ln(4) ≈ 0.693`. What factor does a misclassified sample's weight get multiplied by (`e^α`)?

A. ≈2.0× (weight roughly doubles)
B. ≈1.0× (no change)
C. ≈4.0×
D. ≈0.5×

<details><summary>Answer</summary>

**A — ≈2.0×.** AdaBoost assigns each weak learner a confidence weight `α` based on its error rate, then re-weights training samples so misclassified ones get more attention in the next round — boosting focuses successive learners on hard examples.

Formula: `α = 0.5×ln((1-error)/error)`, misclassified-sample weight multiplier `= e^α`

Step 1 → α = 0.5×ln(0.8/0.2) = 0.5×ln(4) ≈ 0.693
Step 2 → e^0.693 = 4^0.5 = 2.0

Final answer: ≈2.0× (misclassified sample's weight roughly doubles).

</details>

**28.** A boosting ensemble reduces error from 40% (learner 1) to 15% (learner 3, after reweighting). What is the absolute percentage-point drop, and the relative reduction?

A. 25 pp absolute drop; 62.5% relative reduction
B. 15 pp drop; 37.5% relative
C. 25 pp drop; 25% relative
D. 40 pp drop; 100% relative

<details><summary>Answer</summary>

**A.** Tracking a boosting ensemble's error across rounds shows whether reweighting is helping; absolute drop measures raw percentage points, while relative drop expresses the improvement as a fraction of the starting error.

Formula: `absolute drop = error_1 − error_3`, `relative reduction = absolute drop / error_1`

Step 1 → absolute = 40% − 15% = 25 pp
Step 2 → relative = 25/40 = 62.5%

Final answer: 25 pp absolute drop; 62.5% relative reduction.

</details>

**29.** A tree model assigns raw feature-importance scores `[3, 5, 2]` (sum=10). What are the normalized importance percentages?

A. [30%, 50%, 20%]
B. [3%, 5%, 2%]
C. [33%, 33%, 33%]
D. [60%, 100%, 40%]

<details><summary>Answer</summary>

**A.** Raw feature-importance scores from a tree model (e.g., total impurity decrease attributable to each feature) are normalized by their sum so they can be read as percentages that add to 100%.

Formula: `normalized_i = score_i / Σscore`

| Feature | Raw score | Normalized |
|---|---|---|
| 1 | 3 | 3/10 = 30% |
| 2 | 5 | 5/10 = 50% |
| 3 | 2 | 2/10 = 20% |
| Sum | 10 | 100% |

Final answer: [30%, 50%, 20%].

</details>

---

## Module 5: SVM and Instance-Based Methods

**30.** A linear SVM has weight vector `w=(3,4)`. The margin width is `2/||w||`. What is the margin?

A. 0.4
B. 2.5
C. 5
D. 0.8

<details><summary>Answer</summary>

**A — 0.4.** The margin is the distance between the separating hyperplane and the nearest points of either class; a linear SVM maximizes this margin, and it shrinks as the weight vector's magnitude grows.

Formula: `margin = 2/||w||`, `||w|| = √(w1²+w2²)`

Step 1 → ||w|| = √(9+16) = √25 = 5
Step 2 → margin = 2/5 = 0.4

Final answer: 0.4.

</details>

**31.** kNN: query point=(2,3), training point=(5,7). What is the Euclidean distance between them?

A. 5
B. 7
C. 25
D. 4

<details><summary>Answer</summary>

**A — 5.** Euclidean distance is the straight-line distance between two points in feature space; kNN and other distance-based methods use it to decide which training points are "nearest" to a query.

Formula: `d = √((x2-x1)²+(y2-y1)²)`

| Point | x | y |
|---|---|---|
| Query | 2 | 3 |
| Training | 5 | 7 |
| Δ | 3 | 4 |

d = √(3²+4²) = √25 = 5.

Final answer: 5.

</details>

**32.** With k=3, the 3 nearest neighbors have classes `[A, A, B]`. What is the kNN majority-vote classification?

A. A (2 of 3 votes)
B. B
C. Tie
D. Cannot be determined

<details><summary>Answer</summary>

**A.** kNN classifies a query point by majority vote among its k nearest neighbors' labels — ties are possible only when the vote can split evenly among classes.

Formula: `predicted class = mode(labels of k nearest neighbors)`

| Neighbor | Class |
|---|---|
| 1 | A |
| 2 | A |
| 3 | B |
| Votes | A=2, B=1 |

Final answer: A (2 of 3 votes).

</details>

**33.** With k=5, the 5 nearest neighbors have classes `[A, A, B, B, C]`. What is the majority-vote result?

A. Tie between A and B (2 each)
B. Clear majority for A
C. Clear majority for B
D. C wins with 1 vote

<details><summary>Answer</summary>

**A.** With more than 2 classes, a kNN vote can produce a tie even with an odd k, because the "odd k avoids ties" rule only holds for binary classification.

Formula: `predicted class = mode(labels of k nearest neighbors)`

| Neighbor | Class |
|---|---|
| 1 | A |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | C |
| Votes | A=2, B=2, C=1 |

Final answer: Tie between A and B (2 votes each); no outright majority (C has only 1 vote).

</details>

**34.** For binary classification, why is k usually chosen as an odd number? With k=4 and votes `[A,A,B,B]`, what happens? With k=5 (odd), can a 2-way tie ever occur?

A. k=4 can tie 2-2; k=5 (odd) can never tie in a binary vote
B. k=4 always works fine
C. Odd k is arbitrary, with no mathematical reason
D. Even k is always better

<details><summary>Answer</summary>

**A.** Choosing an odd k for binary kNN classification is a practical rule to guarantee a vote never ties, since an odd number of votes cannot be split evenly between exactly two classes.

Formula: `tie possible if k is even and votes split k/2 : k/2`

| k | Votes | Outcome |
|---|---|---|
| 4 (even) | A=2, B=2 | Tie |
| 5 (odd) | any split of 5 between 2 classes | always 3-2 or more lopsided — no tie |

Final answer: k=4 can tie 2-2; an odd k=5 can never tie in binary classification.

</details>

**35.** A polynomial kernel `K(x,y)=(x·y+1)²` for `x=(1,2)`, `y=(3,1)`. What is `K(x,y)`?

A. 36
B. 25
C. 6
D. 49

<details><summary>Answer</summary>

**A — 36.** The polynomial kernel implicitly computes similarity as if the data were mapped into a higher-dimensional feature space of polynomial combinations, without explicitly computing that mapping (the "kernel trick").

Formula: `K(x,y) = (x·y + c)^d`

Step 1 → x·y = 1×3 + 2×1 = 5
Step 2 → K = (5+1)² = 36

Final answer: 36.

</details>

**36.** An RBF kernel `K(x,y)=e^(-γ||x-y||²)`, `γ=0.5`, `x=(0,0)`, `y=(1,1)`. What is `K(x,y)`?

A. ≈0.368
B. 0.5
C. 1.0
D. ≈0.135

<details><summary>Answer</summary>

**A — ≈0.368.** The RBF (Gaussian) kernel measures similarity that decays exponentially with squared distance, so nearby points have similarity near 1 and far points approach 0 — `γ` controls how quickly this decay happens.

Formula: `K(x,y) = e^(-γ||x-y||²)`

Step 1 → ||x-y||² = (1-0)²+(1-0)² = 2
Step 2 → K = e^(-0.5×2) = e^-1 ≈ 0.368

Final answer: ≈0.368.

</details>

**37.** A trained linear SVM on 100 training points has only 12 points lying on or inside the margin (the support vectors). What fraction of the training data actually influences the decision boundary?

A. 12%
B. 100%
C. 50%
D. 88%

<details><summary>Answer</summary>

**A — 12%.** In a trained SVM, only the support vectors (points on or inside the margin) determine the decision boundary; all other points have zero weight in the dual solution and could be removed without changing the boundary.

Formula: `fraction influencing boundary = support vectors / total training points`

Step 1 → 12/100 = 12%.

Final answer: 12%.

</details>

---

## Module 6: Unsupervised Learning

**38.** A k-means cluster has 3 points: (1,2), (3,4), (5,6). What is the updated centroid (mean of each coordinate)?

A. (3, 4)
B. (5, 6)
C. (1, 2)
D. (3, 3)

<details><summary>Answer</summary>

**A — (3,4).** A k-means centroid update recomputes each cluster's center as the coordinate-wise mean of the points currently assigned to it — the "update" half of the iterative assign/update loop.

Formula: `centroid = (mean of x, mean of y)`

| Point | x | y |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 3 | 4 |
| 3 | 5 | 6 |
| Mean | 3 | 4 |

Final answer: (3,4).

</details>

**39.** A k-means run converges after 7 iterations; each iteration takes 50 ms. What is the total clustering time?

A. 350 ms
B. 50 ms
C. 700 ms
D. 7,000 ms

<details><summary>Answer</summary>

**A — 350 ms.** Total clustering time scales linearly with the number of iterations needed for centroids to stop moving (convergence).

Formula: `total time = iterations × time_per_iteration`

Step 1 → 7 × 50 ms = 350 ms.

Final answer: 350 ms.

</details>

**40.** WCSS values for k=2,3,4,5 are 500, 300, 280, 270. Using the "elbow method," which k would typically be chosen?

A. k=3 (biggest marginal drop — the elbow)
B. k=2 (fewest clusters)
C. k=5 (lowest WCSS)
D. k=4

<details><summary>Answer</summary>

**A.** The elbow method picks k where increasing cluster count stops yielding large reductions in within-cluster sum of squares (WCSS) — the point of diminishing returns, visually resembling an elbow in the WCSS-vs-k plot.

Formula: `marginal drop = WCSS(k) − WCSS(k+1)`

| k | WCSS | Drop from previous k |
|---|---|---|
| 2 | 500 | — |
| 3 | 300 | 200 |
| 4 | 280 | 20 |
| 5 | 270 | 10 |

Final answer: k=3 (biggest marginal drop — the elbow).

</details>

**41.** As a dendrogram's cut height decreases (a stricter similarity requirement for merging), what happens to the number of resulting clusters?

A. It increases (lower cut height → more, smaller clusters)
B. It decreases
C. It stays the same
D. It depends only on dataset size

<details><summary>Answer</summary>

**A.** In hierarchical clustering, the dendrogram's cut height sets how similar two clusters must be to merge; cutting lower (stricter) stops merges earlier, leaving more, smaller clusters.

Formula: `clusters = number of branches crossed at the chosen cut height`

Step 1 → lower cut height → fewer merges allowed → more distinct clusters remain.

Final answer: It increases — a lower cut height yields more, smaller clusters.

</details>

**42.** DBSCAN uses `minPts=5`. A point has 7 other points within its `eps` radius (8 including itself). Using the convention that the point itself counts toward `minPts`, is it a core point?

A. Yes — it has enough neighbors within eps (8 ≥ 5)
B. No — insufficient neighbors
C. Cannot be determined
D. It is only a border point

<details><summary>Answer</summary>

**A.** DBSCAN labels a point a "core point" if enough other points (≥ minPts) lie within its `eps` neighborhood; core points seed clusters, while points with too few neighbors become border or noise points.

Formula: `core point if |neighbors within eps| (incl. itself) ≥ minPts`

Step 1 → 8 (itself + 7 neighbors) ≥ minPts=5 → condition satisfied.

Final answer: Yes — it is a core point.

</details>

**43.** PCA eigenvalues of the covariance matrix are `[8, 5, 2, 1]` (sum=16) for 4 original features. What percentage of total variance is explained by the first 2 principal components?

A. 81.25%
B. 50%
C. 62.5%
D. 93.75%

<details><summary>Answer</summary>

**A — 81.25%.** PCA re-expresses the data along orthogonal directions (principal components) ordered by how much variance they capture; the eigenvalues of the covariance matrix give each component's share of total variance.

Formula: `% variance (top k) = Σ(top k eigenvalues) / Σ(all eigenvalues)`

| Component | Eigenvalue | Share |
|---|---|---|
| PC1 | 8 | 8/16 = 50% |
| PC2 | 5 | 5/16 = 31.25% |
| PC3 | 2 | 2/16 = 12.5% |
| PC4 | 1 | 1/16 = 6.25% |
| PC1+PC2 | 13 | 13/16 = 81.25% |

Final answer: 81.25%.

</details>

**44.** Using the same eigenvalues, to retain at least 90% of variance, how many principal components must be kept?

A. 3 components (93.75% cumulative, first to exceed 90%)
B. 2 components (81.25%, insufficient)
C. 1 component
D. 4 components (all, 100%)

<details><summary>Answer</summary>

**A.** Choosing how many components to retain trades off dimensionality reduction against information loss; a common rule is to keep the smallest number of components whose cumulative variance exceeds a target threshold (here, 90%).

Formula: `cumulative % = running sum of eigenvalues / total`

| Components kept | Cumulative eigenvalue | Cumulative % |
|---|---|---|
| 1 (PC1) | 8 | 50% |
| 2 (PC1+PC2) | 13 | 81.25% |
| 3 (PC1+PC2+PC3) | 15 | 93.75% |

Final answer: 3 components (93.75% cumulative, the first to exceed 90%).

</details>

---

## Module 7: Probabilistic and Generative Models

**45.** A spam dataset has 1,000 emails: 300 spam, 700 not spam. What is the prior probability `P(spam)`?

A. 30%
B. 70%
C. 50%
D. 3%

<details><summary>Answer</summary>

**A — 30%.** A prior probability reflects the base rate of a class before observing any evidence (e.g., the word content of an email); Bayesian classifiers like Naive Bayes start from this prior and update it with observed features.

Formula: `P(spam) = count(spam) / total`

Step 1 → 300/1,000 = 30%.

Final answer: 30%.

</details>

**46.** Among the 300 spam emails, 180 contain the word "free." What is `P(free | spam)`?

A. 60%
B. 18%
C. 30%
D. 40%

<details><summary>Answer</summary>

**A — 60%.** A likelihood such as `P(feature|class)` measures how common a feature is within a given class — here, how often spam emails contain the word "free."

Formula: `P(free|spam) = count(free AND spam) / count(spam)`

Step 1 → 180/300 = 60%.

Final answer: 60%.

</details>

**47.** Using `P(spam)=0.3`, `P(free|spam)=0.6`, `P(free)=0.25` (overall), what is `P(spam|free)` via Bayes' theorem?

A. 72%
B. 60%
C. 30%
D. 18%

<details><summary>Answer</summary>

**A — 72%.** Bayes' theorem inverts a likelihood into a posterior: it combines the prior probability of a class with how likely the observed evidence is under that class, normalized by how likely the evidence is overall.

Formula: `P(spam|free) = P(free|spam)×P(spam) / P(free)`

| Term | Value |
|---|---|
| P(free&#124;spam) | 0.6 |
| P(spam) | 0.3 |
| Numerator | 0.6×0.3 = 0.18 |
| P(free) | 0.25 |

P(spam|free) = 0.18/0.25 = 0.72.

Final answer: 72%.

</details>

**48.** Naive Bayes assumes conditional independence given the class. With `P(free|spam)=0.6` and `P(money|spam)=0.5`, what is the joint likelihood `P(free, money | spam)` under this "naive" assumption?

A. 30% (0.6 × 0.5)
B. 110% (sum, incorrect)
C. 0.6 (max, incorrect)
D. 0.05

<details><summary>Answer</summary>

**A — 30%.** Naive Bayes assumes features are conditionally independent given the class, so a joint likelihood can be computed by simply multiplying individual feature likelihoods — a simplification that rarely holds exactly but works well in practice.

Formula: `P(f1,f2|class) = P(f1|class) × P(f2|class)` (independence assumption)

Step 1 → P(free|spam) × P(money|spam) = 0.6 × 0.5 = 0.3

Final answer: 30% — the independence assumption that gives Naive Bayes its name (and that may not actually hold).

</details>

**49.** A Gaussian Mixture Model (GMM) has 3 components. How many mean vectors and covariance matrices does the model learn in total (one of each per component)?

A. 3 means and 3 covariance matrices
B. 1 mean and 1 covariance matrix
C. 3 means only (no covariance, like k-means)
D. 9 means

<details><summary>Answer</summary>

**A.** A Gaussian Mixture Model represents the data as a weighted sum of several Gaussian components, each with its own mean vector and covariance matrix describing that component's location and shape.

Formula: `parameters per component = 1 mean vector + 1 covariance matrix`

Step 1 → 3 components × (1 mean + 1 covariance each) = 3 means, 3 covariance matrices.

Final answer: 3 means and 3 covariance matrices.

</details>

**50.** A Hidden Markov Model has 4 hidden states. How many entries does its state-transition matrix contain (from each state to every other, including self-transitions)?

A. 16
B. 4
C. 8
D. 12

<details><summary>Answer</summary>

**A — 16.** A Hidden Markov Model's transition matrix stores the probability of moving from every state to every other state (including staying in the same state), so its size scales with the square of the number of states.

Formula: `entries = states × states`

Step 1 → 4 × 4 = 16.

Final answer: 16.

</details>

---

## Module 8: Feature Engineering and Data Preparation

**51.** A feature has mean=50, std=10. What is the z-score for a value of 65?

A. 1.5
B. 0.15
C. 15
D. 1.0

<details><summary>Answer</summary>

**A — 1.5.** A z-score standardizes a value by expressing how many standard deviations it lies from the mean, putting features on a common scale for algorithms sensitive to feature magnitude.

Formula: `z = (x − mean) / std`

Step 1 → (65−50)/10 = 1.5.

Final answer: 1.5.

</details>

**52.** A feature ranges from min=20 to max=80. What is the min-max normalized value for 50?

A. 0.5
B. 0.3
C. 0.625
D. 0.375

<details><summary>Answer</summary>

**A — 0.5.** Min-max normalization rescales a feature into a fixed range (typically [0,1]) based on its observed minimum and maximum — useful when the absolute scale, not distribution shape, matters.

Formula: `x_norm = (x − min) / (max − min)`

Step 1 → (50−20)/(80−20) = 30/60 = 0.5.

Final answer: 0.5.

</details>

**53.** A dataset has 10,000 rows; one feature has 1,500 missing values. What percentage of that feature's values are missing?

A. 15%
B. 5%
C. 1.5%
D. 30%

<details><summary>Answer</summary>

**A — 15%.** Quantifying the missing-value rate per feature is a first diagnostic step in data cleaning, guiding whether to impute, drop the feature, or drop the affected rows.

Formula: `% missing = missing_count / total_rows`

Step 1 → 1,500/10,000 = 15%.

Final answer: 15%.

</details>

**54.** SMOTE balances a dataset of 900 majority-class and 100 minority-class samples to a 1:1 ratio. How many synthetic minority samples must be created?

A. 800 (minority becomes 900)
B. 100
C. 900
D. 9

<details><summary>Answer</summary>

**A — 800.** SMOTE (Synthetic Minority Oversampling Technique) addresses class imbalance by generating synthetic minority-class samples (interpolated between real minority points) until the classes reach the target ratio.

Formula: `synthetic needed = majority_count − minority_count` (for a 1:1 ratio)

Step 1 → 900 − 100 = 800.

Final answer: 800 synthetic samples (minority class becomes 900, matching the majority).

</details>

**55.** Using inverse-frequency class weighting (`weight = total/(classes × class_count)`) on the same 900:100 dataset, what weight is assigned to the minority class?

A. 5 (versus ≈0.556 for the majority)
B. 0.556
C. 1 (equal weighting)
D. 9 (simple ratio, incorrect)

<details><summary>Answer</summary>

**A — 5.** Inverse-frequency class weighting counteracts imbalance during training by giving rarer classes proportionally larger loss weight, so the model doesn't simply learn to always predict the majority class.

Formula: `weight_class = total / (num_classes × class_count)`

| Class | Count | Weight |
|---|---|---|
| Majority | 900 | 1,000/(2×900) ≈ 0.556 |
| Minority | 100 | 1,000/(2×100) = 5 |

Final answer: Minority weight = 5 (versus ≈0.556 for the majority).

</details>

**56.** A dataset starts with 200 features; a selection method retains 35 as most predictive. What percentage of original features are dropped?

A. 82.5%
B. 17.5%
C. 35%
D. 65%

<details><summary>Answer</summary>

**A — 82.5%.** Feature selection retains only the most predictive features, discarding the rest to reduce dimensionality, overfitting risk, and training cost.

Formula: `% dropped = (original − retained) / original`

Step 1 → dropped = 200−35 = 165
Step 2 → 165/200 = 82.5%

Final answer: 82.5%.

</details>

**57.** A categorical feature has 12 distinct categories. Using full one-hot encoding, how many new binary columns are created? Using drop-first encoding instead, how many?

A. 12 (full) or 11 (drop-first)
B. 1 column
C. 144 columns
D. 24 columns

<details><summary>Answer</summary>

**A.** One-hot encoding represents a categorical feature as a set of binary indicator columns; "drop-first" removes one redundant column since the dropped category can be inferred when all others are 0 (avoiding the dummy-variable trap / multicollinearity).

Formula: `full one-hot columns = categories`; `drop-first columns = categories − 1`

| Encoding | Columns |
|---|---|
| Full one-hot | 12 |
| Drop-first | 12 − 1 = 11 |

Final answer: 12 (full) or 11 (drop-first).

</details>

**58.** 1 million rows of 5-category data are sampled at 0.05% for quick exploration. How many rows does the sample contain?

A. 500
B. 5,000
C. 50,000
D. 50

<details><summary>Answer</summary>

**A — 500.** Random sampling at a small rate is often used to quickly explore or prototype on a large dataset before running expensive operations on the full data.

Formula: `sample size = N × sampling_rate`

Step 1 → 1,000,000 × 0.0005 = 500.

Final answer: 500 rows.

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

**A — 24.** Exhaustive grid search evaluates every combination of specified hyperparameter values, so the total number of fits grows multiplicatively with the number of values per hyperparameter.

Formula: `total combinations = Π(values per hyperparameter)`

| Hyperparameter | Values | Count |
|---|---|---|
| learning_rate | {0.01,0.1,1} | 3 |
| max_depth | {3,5,7,9} | 4 |
| n_estimators | {50,100} | 2 |

Total = 3×4×2 = 24.

Final answer: 24.

</details>

**60.** Using the 24-combination grid from MCQ 59 with 5-fold cross-validation per combination, how many total model-fitting operations occur?

A. 120
B. 24
C. 5
D. 29

<details><summary>Answer</summary>

**A — 120.** Cross-validation multiplies the number of grid-search fits further, since each hyperparameter combination is retrained once per fold.

Formula: `total fits = combinations × folds`

Step 1 → 24 × 5 = 120.

Final answer: 120.

</details>

**61.** Grid search (24 combos × 2 min/fit, ignoring CV folds for simplicity) takes 48 minutes total. Random search samples only 10 random combinations. How long does random search take, and what time is saved?

A. 20 min; 28 min saved
B. 24 min; 24 min saved
C. 10 min; 38 min saved
D. Equal time

<details><summary>Answer</summary>

**A.** Random search samples a fixed, smaller number of hyperparameter combinations instead of exhausting the full grid, trading a small chance of missing the best combination for large time savings.

Formula: `time = combinations × time_per_fit`

| Method | Combinations | Time |
|---|---|---|
| Grid search | 24 | 48 min |
| Random search | 10 | 10×2 = 20 min |

Saved = 48 − 20 = 28 min.

Final answer: 20 min; 28 min saved.

</details>

**62.** A stacking ensemble's 3 base learners predict probabilities `[0.6, 0.8, 0.7]` for a sample; the meta-learner simply averages them. What is the combined prediction?

A. 0.7
B. 0.8
C. 2.1
D. 0.233

<details><summary>Answer</summary>

**A — 0.7.** A simple averaging meta-learner in a stacking ensemble combines base learners' predictions equally, smoothing out individual model errors without learning how to weight them.

Formula: `combined = mean(base predictions)`

Step 1 → (0.6+0.8+0.7)/3 = 2.1/3 = 0.7.

Final answer: 0.7.

</details>

**63.** A single model has prediction variance=4. Bagging with 10 independent models (averaged) reduces variance by a factor of N under the idealized independence assumption. What is the new variance?

A. 0.4
B. 4
C. 40
D. 0.04

<details><summary>Answer</summary>

**A — 0.4.** Bagging reduces prediction variance by averaging multiple independently trained models; under the idealized assumption of fully independent errors, variance shrinks in proportion to the number of models averaged.

Formula: `variance_bagged = variance_single / N`

Step 1 → 4/10 = 0.4.

Final answer: 0.4.

</details>

**64.** Fitting a feature scaler on all 10,000 samples (including the test set) *before* the train/test split causes data leakage. The correct approach fits the scaler only on the 80% training split. How many samples correctly determine the scaling parameters, versus the leaky approach?

A. Correct=8,000 (training only); leaky=10,000 (all)
B. Correct=10,000; leaky=8,000
C. Both use the same 8,000
D. Both use the same 10,000

<details><summary>Answer</summary>

**A.** Data leakage occurs when information from outside the training set (e.g., test-set statistics) influences model training; fitting a scaler before the split leaks test-set mean/std into the training pipeline, inflating apparent performance.

Formula: `scaler should be fit only on the training split`

| Approach | Samples used to fit scaler |
|---|---|
| Correct | 8,000 (training split only) |
| Leaky | 10,000 (all, including test) |

Final answer: Correct=8,000 (training only); leaky=10,000 (all).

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

**A — 16.12.** The discounted return sums future rewards while discounting rewards further in the future by `γ` per step, reflecting that immediate rewards are generally valued more than distant ones.

Formula: `G = r1 + γr2 + γ²r3`

| Step | Reward | Discount | Contribution |
|---|---|---|---|
| 1 | 10 | γ⁰=1 | 10 |
| 2 | 5 | γ¹=0.9 | 4.5 |
| 3 | 2 | γ²=0.81 | 1.62 |
| Sum | | | 16.12 |

Final answer: 16.12.

</details>

**66.** Q-learning update: `Q(s,a)=2`, `α=0.5`, reward=3, `γ=0.9`, `max Q(s',a')=4`. What is the updated `Q(s,a)`?

A. 4.3
B. 2
C. 4.6
D. 6.6

<details><summary>Answer</summary>

**A — 4.3.** The Q-learning update rule moves the current Q-value estimate toward the observed "TD target" (immediate reward plus discounted best future value), scaled by learning rate `α`.

Formula: `Q_new = Q + α×(reward + γ×maxQ' − Q)`

| Term | Value |
|---|---|
| reward | 3 |
| γ×maxQ' | 0.9×4 = 3.6 |
| TD target | 3+3.6 = 6.6 |
| TD error (target − Q) | 6.6−2 = 4.6 |
| α×TD error | 0.5×4.6 = 2.3 |

Q_new = 2 + 2.3 = 4.3.

Final answer: 4.3.

</details>

**67.** An agent uses ε-greedy exploration with `ε=0.1`. Over 1,000 action selections, how many are expected to be random (exploratory) versus greedy?

A. 100 random; 900 greedy
B. 500; 500
C. 10; 990
D. 900; 100

<details><summary>Answer</summary>

**A.** ε-greedy balances exploration and exploitation: with probability ε the agent picks a random action (explore), and otherwise picks the currently best-known action (exploit).

Formula: `expected random = N×ε`, `expected greedy = N×(1-ε)`

Step 1 → 1,000×0.1 = 100 random
Step 2 → 1,000−100 = 900 greedy

Final answer: 100 random; 900 greedy.

</details>

**68.** An MDP has 5 states and 3 possible actions per state. How many total state-action pairs exist (e.g., the size of a Q-table)?

A. 15
B. 8
C. 5
D. 3

<details><summary>Answer</summary>

**A — 15.** The size of a Q-table (one entry per state-action pair) scales as the product of the number of states and the number of actions, since a separate value must be learned for each combination.

Formula: `pairs = states × actions`

Step 1 → 5×3 = 15.

Final answer: 15.

</details>

**69.** Value iteration's max state-value change ("delta") halves each iteration: `10→5→2.5→1.25`. Convergence is declared once delta<0.1. How many *more* iterations are needed after reaching 1.25?

A. 4 more iterations
B. 1
C. 2
D. 7

<details><summary>Answer</summary>

**A — 4.** Value iteration converges when the largest change in any state's value estimate ("delta") between iterations drops below a threshold; here delta halves each iteration, a geometric decay.

Formula: `delta_{t+1} = delta_t / 2`; converge once delta < 0.1

| Iteration after 1.25 | Delta |
|---|---|
| +1 | 0.625 |
| +2 | 0.3125 |
| +3 | 0.15625 |
| +4 | 0.078125 (< 0.1 ✓) |

Final answer: 4 more iterations.

</details>

---

## Module 11: ML Systems and Deployment

**70.** A neural network has 10 million parameters, each stored as a 32-bit float (4 bytes). What is the serialized model file size?

A. 40 MB
B. 10 MB
C. 80 MB
D. 4 MB

<details><summary>Answer</summary>

**A — 40 MB.** Serialized model size scales directly with parameter count and the number of bytes used per parameter (precision).

Formula: `size = params × bytes_per_param`

Step 1 → 10,000,000 × 4 bytes = 40,000,000 bytes = 40 MB.

Final answer: 40 MB.

</details>

**71.** The same model is quantized from 32-bit floats to 8-bit integers (4× smaller per parameter). What is the new file size?

A. 10 MB
B. 20 MB
C. 5 MB
D. 40 MB

<details><summary>Answer</summary>

**A — 10 MB.** Quantization reduces numeric precision per parameter (e.g., 32-bit float → 8-bit integer), shrinking model size roughly in proportion to the reduction in bits per value, often with minimal accuracy loss.

Formula: `new size = old size / compression factor`

Step 1 → 40 MB / 4 = 10 MB.

Final answer: 10 MB.

</details>

**72.** Batch inference processes 10,000 samples in 5 seconds total. Real-time inference costs 20 ms overhead + 0.5 ms compute per individual request. For the same 10,000 samples, how much longer does real-time inference take in total?

A. 200 sec longer
B. 195 sec longer
C. 20 sec longer
D. 0 (same)

<details><summary>Answer</summary>

**A.** Batch inference amortizes fixed overhead across many samples processed together, while real-time (per-request) inference pays a fixed overhead cost on every single request — the gap becomes large at scale.

Formula: `real-time total = N × (overhead + compute)`; batch total given directly

| Mode | Calculation | Total |
|---|---|---|
| Batch | given | 5 sec |
| Real-time | 10,000 × (20+0.5) ms | 205,000 ms = 205 sec |

Difference = 205 − 5 = 200 sec.

Final answer: 200 sec longer.

</details>

**73.** A monitoring system flags drift if a feature's mean shifts by more than 2 standard deviations from baseline (mean=50, std=5). Production data currently shows a mean of 63. Is this flagged as drift, and by how many standard deviations does it exceed the bound?

A. Yes — flagged; 2.6 standard deviations from baseline
B. No — within bounds
C. Yes — exactly at 2.0 std
D. Cannot be determined

<details><summary>Answer</summary>

**A.** Drift monitoring flags when a production feature's statistics (e.g., mean) deviate too far from the training-time baseline, since large shifts suggest the model may no longer be valid on current data.

Formula: `deviation (in std) = (current_mean − baseline_mean) / baseline_std`

Step 1 → (63−50)/5 = 2.6.

Final answer: Yes — flagged; 2.6 standard deviations from baseline (exceeds the 2-std threshold).

</details>

**74.** A model-serving API handles 500 predictions/sec at 20 ms average latency, with 20 concurrent worker threads. Theoretical max throughput `= workers/latency = 20/0.02 = 1,000` predictions/sec. Does the system have headroom?

A. Yes — 500 < the 1,000 theoretical max; the system has headroom
B. No — 500 exceeds capacity
C. Exactly at capacity
D. Cannot be determined

<details><summary>Answer</summary>

**A.** Theoretical max throughput of a worker-pool serving system is bounded by the number of concurrent workers divided by the average latency per request; comparing actual load against this bound reveals available headroom.

Formula: `max throughput = workers / latency`

Step 1 → 20 / 0.02 sec = 1,000 predictions/sec
Step 2 → compare: 500 (actual) < 1,000 (max)

Final answer: Yes — 500 < 1,000 theoretical max; the system has headroom.

</details>

**75.** Model A converts 5% of users; Model B converts 5.5%. What is the absolute lift versus the relative lift, and which framing makes the result sound larger?

A. Relative lift (10%) sounds larger; absolute lift (0.5 pp) is the same underlying change
B. Absolute lift (0.5) is larger
C. Both are identical framings
D. Relative lift is 0.5%

<details><summary>Answer</summary>

**A.** Absolute lift reports the raw percentage-point change in a metric, while relative lift reports that same change as a fraction of the baseline — relative framing usually looks more dramatic for small baseline rates.

Formula: `absolute lift = B − A`; `relative lift = absolute lift / A`

| Metric | Value |
|---|---|
| Model A conversion | 5% |
| Model B conversion | 5.5% |
| Absolute lift | 0.5 pp |
| Relative lift | 0.5/5 = 10% |

Final answer: Relative lift (10%) sounds larger; absolute lift (0.5 pp) is the same underlying change, described two ways.

</details>

---

## Module 12: Applied Problems and Case Studies

**76.** A dataset is 95% ham, 5% spam. A "dumb" classifier that always predicts "ham" achieves what accuracy, despite catching zero spam?

A. 95% — misleadingly high despite 0% spam recall
B. 50%
C. 5%
D. 0%

<details><summary>Answer</summary>

**A.** On imbalanced datasets, accuracy can be misleadingly high because a trivial classifier that always predicts the majority class scores well simply by matching the dominant label, without any real predictive skill.

Formula: `accuracy = correct predictions / total`, where a majority-only classifier is correct whenever the true label is the majority class

Step 1 → 95% of data is "ham" → predicting "ham" always is correct 95% of the time.

Final answer: 95% — misleadingly high despite 0% spam recall, the classic argument against trusting accuracy alone on imbalanced data.

</details>

**77.** A churn campaign correctly flags 1,400 true churners plus 500 false positives (1,900 contacted total) at $10/contact. It successfully retains 50% of the flagged true churners (700 retained), saving $200/customer retained. What is the net benefit?

A. $121,000 net benefit
B. $140,000
C. $19,000
D. $102,000

<details><summary>Answer</summary>

**A — $121,000.** Cost-benefit analysis of a targeted campaign weighs the total cost of contacting flagged customers (including false positives) against the revenue saved by retaining true churners who respond.

Formula: `net benefit = (retained × savings_per_retention) − (contacted × cost_per_contact)`

| Item | Calculation | Value |
|---|---|---|
| Total contacted | 1,400+500 | 1,900 |
| Campaign cost | 1,900×$10 | $19,000 |
| Retained | 50%×1,400 | 700 |
| Revenue saved | 700×$200 | $140,000 |
| Net benefit | $140,000−$19,000 | $121,000 |

Final answer: $121,000.

</details>

**78.** A credit model approves a loan if predicted default probability < 10%. Of 1,000 applicants, 850 fall below this threshold. What is the approval rate?

A. 85%
B. 15%
C. 10%
D. 90%

<details><summary>Answer</summary>

**A — 85%.** Approval rate is the fraction of applicants whose predicted risk falls below the model's decision threshold, directly determined by where that threshold is set.

Formula: `approval rate = approved / total applicants`

Step 1 → 850/1,000 = 85%.

Final answer: 85%.

</details>

**79.** A recommender system's top-10 list for a user results in 4 actual interactions (clicks/likes). What is precision@10?

A. 40%
B. 4%
C. 60%
D. 10%

<details><summary>Answer</summary>

**A — 40%.** Precision@k measures what fraction of the top-k recommended items a user actually engaged with — a standard way to evaluate ranked recommendation lists.

Formula: `precision@k = relevant items in top-k / k`

Step 1 → 4/10 = 40%.

Final answer: 40%.

*Coverage note: designing a full end-to-end pipeline for a given business problem is an open-ended design exercise — this module's calculable content is the metric/cost-benefit arithmetic above.*

</details>
