# SUBJECT 11: MACHINE LEARNING

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

### Q66. Define machine learning using Tom Mitchell's definition (task T, performance measure P, experience E). Identify T, P, and E for a spam filter and for a checkers-playing program.

#### Machine Learning

**Definition:** Teaching computers to learn patterns from data and improve with experience, instead of being explicitly programmed with rules.
**Example:** Gmail learns to detect spam from millions of emails that users marked as spam.

#### Tom Mitchell's definition (1997)

**Definition:** "A computer program is said to learn from experience E with respect to some task T and performance measure P, if its performance at T, as measured by P, improves with experience E."
**Simple way:** T = what to do, P = how we measure it, E = what it learns from.

```text
   Problem          | Task (T)               | Performance (P)    | Experience (E)
   -----------------+------------------------+--------------------+-------------------------
   Spam filter      | Classify emails as     | % of emails        | Emails already labelled
                    | spam / not spam        | correctly          | spam / not spam by users
                    |                        | classified         |
   Checkers program | Playing checkers       | % of games won     | Playing practice games
                    |                        | against opponents  | against itself
```

Extra example (handwriting recognition): T = recognise handwritten words, P = % words correctly recognised, E = a database of handwritten words with correct labels.

### Q67. Explain the Find-S and Candidate-Elimination algorithms using the EnjoySport dataset. What are the version space, the general boundary, and the specific boundary?

#### Concept learning

**Definition:** Learning a general rule (hypothesis) that says which examples belong to a category, from positive and negative examples.
**Example:** Learning "on which days does Aldo enjoy sport?" from past days.

#### Hypothesis notation

?  = any value is acceptable
0  = no value is acceptable (most specific, written as phi)
<Sunny, ?, ?, ?, ?, ?> means "enjoy sport whenever the sky is sunny".

```text
EnjoySport dataset:
   No | Sky   | AirTemp | Humidity | Wind   | Water | Forecast | EnjoySport
   ---+-------+---------+----------+--------+-------+----------+-----------
   1  | Sunny | Warm    | Normal   | Strong | Warm  | Same     | Yes
   2  | Sunny | Warm    | High     | Strong | Warm  | Same     | Yes
   3  | Rainy | Cold    | High     | Strong | Warm  | Change   | No
   4  | Sunny | Warm    | High     | Strong | Cool  | Change   | Yes
```

#### Find-S algorithm

**Definition:** Finds the MOST SPECIFIC hypothesis that fits all positive examples. Start from the most specific hypothesis and generalise only when a positive example does not fit; negative examples are ignored.
**Example:** Like a shopkeeper noting a regular customer's habits - a detail is dropped ("any") only when the customer breaks it.

Steps: h0 = <0, 0, 0, 0, 0, 0> Ex1 (+): h1 = <Sunny, Warm, Normal, Strong, Warm, Same> Ex2 (+): h2 = <Sunny, Warm, ?,      Strong, Warm, Same>   (Humidity differs) Ex3 (-): ignored -> h3 = h2 Ex4 (+): h4 = <Sunny, Warm, ?,      Strong, ?,    ?   >   (Water, Forecast differ)

Final: <Sunny, Warm, ?, Strong, ?, ?>
Limitations: ignores negative examples, cannot tell if it found the only
correct hypothesis, and fails with noisy data.

#### Candidate-Elimination algorithm

**Definition:** Finds ALL hypotheses consistent with the training data by keeping two boundaries: S (most specific) and G (most general). Positive examples generalise S; negative examples specialise G.
**Example:** Like a detective - every clue either widens or narrows the list of possible suspects.

Steps: S0 = {<0, 0, 0, 0, 0, 0>}            G0 = {<?, ?, ?, ?, ?, ?>}

Ex1 (+): S1 = {<Sunny, Warm, Normal, Strong, Warm, Same>} G1 = {<?, ?, ?, ?, ?, ?>}
Ex2 (+): S2 = {<Sunny, Warm, ?, Strong, Warm, Same>} G2 = {<?, ?, ?, ?, ?, ?>}
Ex3 (-): S3 = S2  (S already rejects this negative) G3 = {<Sunny, ?, ?, ?, ?, ?>, <?, Warm, ?, ?, ?, ?>, <?, ?, ?, ?, ?, Same>} (minimal specialisations of G that reject Ex3 and are still more general than S)
Ex4 (+): S4 = {<Sunny, Warm, ?, Strong, ?, ?>} G4 = {<Sunny, ?, ?, ?, ?, ?>, <?, Warm, ?, ?, ?, ?>} (<?, ?, ?, ?, ?, Same> removed - it rejects positive Ex4)

#### Specific boundary (S)

**Definition:** The set of the most specific hypotheses consistent with the data.  Here: <Sunny, Warm, ?, Strong, ?, ?>

#### General boundary (G)

**Definition:** The set of the most general hypotheses consistent with the data.  Here: <Sunny, ?, ?, ?, ?, ?>, <?, Warm, ?, ?, ?, ?>

#### Version space

**Definition:** The set of ALL hypotheses that are consistent with the training examples - everything between S and G.
Final version space (6 hypotheses): S:      <Sunny, Warm, ?, Strong, ?, ?> middle: <Sunny, ?, ?, Strong, ?, ?> <Sunny, Warm, ?, ?, ?, ?> <?, Warm, ?, Strong, ?, ?> G:      <Sunny, ?, ?, ?, ?, ?> <?, Warm, ?, ?, ?, ?>

### Q68. Explain the bias-variance trade-off with a diagram of error versus model complexity. Give an example of a high-bias model and a high-variance model.

#### Bias

**Definition:** Error from wrong, over-simple assumptions - the model misses the real pattern (underfitting).
**Example:** A student who learned only one formula and uses it for every problem - consistently wrong.

#### Variance

**Definition:** Error from being too sensitive to the training data - the model learns noise and changes a lot with new data (overfitting).
**Example:** A student who memorised last year's answer key - perfect on those questions, fails on new ones.

#### Bias-variance trade-off

**Definition:** Making a model more complex reduces bias but increases variance. The goal is the middle point with the lowest total error. Total error = Bias^2 + Variance + Irreducible noise

```text
   Diagram:
     Error
       |\                                   /
       | \  Bias^2 (falls)    Variance    /
       |  \                   (rises) -> /
       |   \__   Total error           _/
       |      \__  (U-shape)        __/
       |         \___    *     ___/
       |             \_______/
       +-----------------------------------------> Model complexity
         Underfitting      * Sweet spot     Overfitting
         (high bias)       (lowest total)   (high variance)
```

As complexity grows: Bias^2 keeps falling, Variance keeps rising, and
Total error first falls and then rises. Pick the bottom of the U (*).

#### High-bias model example

Linear regression fitted to curved (non-linear) data, e.g. predicting
house prices that rise sharply near a metro station with a straight line.
Training and test error are BOTH high.

#### High-variance model example

A fully grown (unpruned) decision tree or KNN with K = 1. Training error is
almost 0, but test error is high.

Fixes: high bias -> more features, more complex model. high variance -> more data, regularization, pruning, bagging.

##### Q68 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 68.1** -- When do we need to think about bias and variance? Connect with real-life examples.

#### Why we need this concept at all

**Definition:** Every ML model will be WRONG in one of two different ways - either it is too simple and misses the pattern (bias), or it is too sensitive and chases noise (variance). We need this idea whenever we build a model, because it tells us WHICH mistake we are making and WHAT to fix.
**Simple:** When your model's accuracy disappoints you, bias-variance tells you whether the fix is "make it smarter" (reduce bias) or "make it calmer" (reduce variance) - these need OPPOSITE actions, so you must diagnose first.
**Example:** A doctor must first diagnose WHICH disease before giving medicine - the medicine for a high-bias problem can make a high-variance problem worse, and vice versa.

#### When you need to think about BIAS (real-life scenarios)

```text
   Situation                                    | Real-life example
   ---------------------------------------------+------------------------------------
   Training accuracy itself is low              | A students' mock-test score
   (model fails even on data it has seen)       | predictor that always predicts
                                                 | "around 70%" for every student,
                                                 | ignoring their actual study hours
   Model is clearly too simple for the problem   | Using a straight-line rule
                                                 | ("price = fixed rate x area") for
                                                 | Hyderabad house prices, when
                                                 | prices actually jump near metro
                                                 | stations - a straight line can
                                                 | never capture that jump
   You deliberately kept the model simple        | A quick spam filter using only
   for speed / interpretability                  | "contains word FREE?" - fast and
                                                 | explainable, but misses many
                                                 | spam patterns (high bias by design)
   A rule-based system ("one size fits all")     | A loan approval rule: "reject
                                                 | everyone below 650 credit score"
                                                 | - ignores income, job stability,
                                                 | etc., so many good applicants are
                                                 | wrongly rejected every time
```

#### When you need to think about VARIANCE (real-life scenarios)

```text
   Situation                                    | Real-life example
   ---------------------------------------------+------------------------------------
   Training accuracy is excellent but real-world| An exam-prediction model trained
   / test accuracy is poor                      | on last year's 50 students scores
                                                 | 99% on THOSE 50 students but fails
                                                 | badly on this year's new batch
   Small change in training data changes        | A fraud-detection model retrained
   predictions a lot                            | every week gives wildly different
                                                 | "risky customer" lists each time,
                                                 | even though real fraud patterns
                                                 | barely changed
   Very few training examples, many features     | Predicting a rare disease from
   (model can "memorise" rather than "learn")    | 30 patient records and 200 genetic
                                                 | markers - the model can fit any
                                                 | pattern in 30 points perfectly,
                                                 | including pure coincidence
   Model keeps chasing every new data point      | A stock-price model retrained
                                                 | daily that completely changes its
                                                 | strategy after every single day's
                                                 | wiggle, instead of the real trend
```

#### Need to balance BOTH together (the real decision moment)

```text
   Situation                                    | Real-life example
   ---------------------------------------------+------------------------------------
   Choosing model complexity before training     | Choosing between a simple rule,
                                                 | a decision tree (medium), or a
                                                 | deep neural net (complex) for a
                                                 | college-admission predictor -
                                                 | too simple misses real factors,
                                                 | too complex memorises last year's
                                                 | specific 500 students
   Tuning a hyperparameter                       | Choosing K in KNN for recommending
                                                 | products: K=1 copies one random
                                                 | similar customer (noisy, high
                                                 | variance); K=500 just recommends
                                                 | the most popular item to everyone
                                                 | (ignores the person, high bias)
   Deciding tree depth / regularization strength | A bank's credit-scoring model:
                                                 | too shallow a tree rejects based
                                                 | on crude rules (high bias, unfair
                                                 | to good customers); too deep a
                                                 | tree memorises quirks of past
                                                 | applicants (high variance, won't
                                                 | generalise to new applicants)
   Before deploying to production                | Any model going live must be
                                                 | checked on BOTH training and a
                                                 | held-out test set - if only
                                                 | training accuracy is checked, a
                                                 | high-variance model looks great
                                                 | on paper and then fails for real
                                                 | customers
```

#### Python - seeing bias and variance directly (K in KNN, small noisy data)

import random
random.seed(42)

def true_fn(x):                      # the real pattern we want to learn return x ** 2

def make_dataset(n, noise=15.0): xs = [random.uniform(0, 10) for _ in range(n)] ys = [true_fn(x) + random.gauss(0, noise) for x in xs] return xs, ys

def knn_predict(xs, ys, k, x_query): order = sorted(range(len(xs)), key=lambda i: abs(xs[i] - x_query)) nearest = order[:k] return sum(ys[i] for i in nearest) / k

TEST_POINTS, N_TRAIN, N_RESAMPLES = [2, 5, 8], 12, 300

def run(k): preds = {x: [] for x in TEST_POINTS} for _ in range(N_RESAMPLES):              # simulate many training sets xs, ys = make_dataset(N_TRAIN) for xq in TEST_POINTS: preds[xq].append(knn_predict(xs, ys, k, xq)) bias_sq = sum((sum(preds[x]) / len(preds[x]) - true_fn(x)) ** 2 for x in TEST_POINTS) var = sum(sum((p - sum(preds[x]) / len(preds[x])) ** 2 for p in preds[x]) / len(preds[x]) for x in TEST_POINTS) return bias_sq, var

for k in (1, 12, 3): b, v = run(k) print(f"k={k:<2} bias^2={b:7.1f}  variance={v:7.1f}  total={b+v:7.1f}")

Measured output (true pattern: price = x^2; k out of 12 training points): k=1   (memorises nearest point)   bias^2=   8.2  variance= 738.6  total= 746.8 k=12  (always predicts average)   bias^2=1865.1  variance= 260.7  total=2125.8 k=3   (balanced)                  bias^2=   3.1  variance= 351.2  total= 354.4

k=1 chases every noisy neighbour -> huge variance (its prediction swings
wildly across different random training sets). k=12 ignores location
completely and just predicts one fixed average -> huge bias (consistently
wrong, but at least consistent). k=3 is the "sweet spot" - LOWEST total
error, because it is close to the true pattern (low bias) and stable
enough across resamples (moderate variance).

Interview one-liner: "We need bias and variance whenever a model's real-
world performance disappoints us, because the two problems need opposite
fixes - more complexity for high bias, more data/regularization for high
variance. Diagnosing which one we have, using train vs test accuracy, is
what tells us which knob to turn - like a doctor diagnosing before
prescribing medicine."

### Q69. Explain gradient descent. Derive the update rule for linear regression with the MSE cost function, and compare batch, stochastic, and mini-batch gradient descent.

#### Gradient descent

**Definition:** An optimisation method that finds the minimum of a cost function by repeatedly moving the parameters a small step in the direction opposite to the gradient (slope).
**Example:** Walking down a hill in fog - you feel the slope under your feet and step downhill until you reach the lowest point.

#### Learning rate (alpha)

**Definition:** The size of each step. Too large -> overshoots and diverges; too small -> very slow.

Derivation (linear regression):
**Hypothesis:** h(x) = theta0 + theta1 * x
Cost (MSE) : J(theta) = (1 / 2m) * sum_{i=1..m} (h(x_i) - y_i)^2 (the 1/2 is added only to cancel the 2 from differentiation)

Partial derivatives: dJ/dtheta0 = (1/m) * sum (h(x_i) - y_i) dJ/dtheta1 = (1/m) * sum (h(x_i) - y_i) * x_i

Update rule (repeat until convergence, update both together): theta0 := theta0 - alpha * (1/m) * sum (h(x_i) - y_i) theta1 := theta1 - alpha * (1/m) * sum (h(x_i) - y_i) * x_i

One numeric step: data (1, 2), (2, 4); theta0 = theta1 = 0; alpha = 0.1 predictions = 0, 0  -> errors (h - y) = -2, -4 dJ/dtheta0 = (-2 - 4) / 2         = -3 dJ/dtheta1 = (-2*1 + -4*2) / 2    = -5 theta0 = 0 - 0.1*(-3) = 0.3 theta1 = 0 - 0.1*(-5) = 0.5     (moving towards the true line y = 2x)

Types:
#### Batch gradient descent

**Definition:** Uses ALL training examples to compute each update.
**Example:** Reading every customer review before changing the product.
+ stable, smooth convergence   - slow and memory-heavy for big data

#### Stochastic gradient descent (SGD)

**Definition:** Updates parameters after EACH single example.
**Example:** Changing the product after every single review.
+ fast, can escape shallow local minima   - noisy, zig-zag path

#### Mini-batch gradient descent

**Definition:** Updates using a small batch of examples (e.g. 32 or 64).
**Example:** Changing the product after every 50 reviews.
+ balance of speed and stability, uses GPU well - the default in deep learning.

### Q70. State the assumptions of linear regression. Explain R-squared and adjusted R-squared, and explain why adjusted R-squared is preferred when you add more features.

#### Linear regression

**Definition:** A supervised algorithm that predicts a continuous value by fitting a straight line (y = b0 + b1*x1 + ... + bn*xn) that minimises the squared errors.
**Example:** Predicting house price from area, number of rooms, and location.

Assumptions (remember "LINE" + no multicollinearity):
1. Linearity        - relationship between X and y is linear. Ex: price rises steadily with area.
2. Independence     - errors are independent of each other. Ex: today's sales error should not depend on yesterday's (often broken in time series).
3. Normality        - residuals are normally distributed.
4. Equal variance   - residual spread is constant (homoscedasticity). Broken ex: errors grow for expensive houses.
5. No multicollinearity - features are not strongly correlated. Broken ex: area in sq.ft and area in sq.m together.

#### R-squared (coefficient of determination)

**Definition:** The fraction of the variation in y that the model explains. R^2 = 1 - SS_res / SS_tot, ranges 0 to 1.
**Example:** R^2 = 0.80 for house price means the features explain 80% of the variation in prices.

#### Adjusted R-squared

**Definition:** R-squared corrected for the number of features; it rises only if a new feature improves the model more than chance would. Adj R^2 = 1 - (1 - R^2) * (n - 1) / (n - p - 1) (n = number of rows, p = number of features)

Why adjusted R-squared is preferred: Plain R^2 NEVER decreases when you add a feature - even a useless one like "house owner's shoe size". Adjusted R^2 penalises extra features, so it goes DOWN if the feature adds nothing. Example: n = 50, R^2 = 0.80 with p = 5 -> Adj = 1 - 0.2*49/44 = 0.777 add 5 useless features, R^2 = 0.81, p = 10 -> Adj = 1 - 0.19*49/39 = 0.761 (drops)

### Q71. Explain logistic regression: the sigmoid function, the decision boundary, and log loss. Why is MSE not used as the cost function for logistic regression?

#### Logistic regression

**Definition:** A classification algorithm that predicts the PROBABILITY that an example belongs to a class (0 or 1), by passing a linear equation through the sigmoid function.
**Example:** Will this customer default on a loan? Is this email spam?

#### Sigmoid function

**Definition:** sigma(z) = 1 / (1 + e^(-z)). It squeezes any number into the range 0 to 1, so the output can be read as a probability. z = 0 -> 0.5,  large positive z -> near 1,  large negative -> near 0.
**Example:** z = 2 -> 0.88 -> "88% chance of default".

#### Decision boundary

**Definition:** The line (or surface) where the predicted probability = 0.5, i.e. z = w.x + b = 0. One side is class 1, the other class 0.
**Example:** Admission: predict "admit" if 0.6*exam + 0.4*interview - 50 > 0. The threshold can be moved (e.g. 0.3 for medical screening).

#### Log loss (binary cross-entropy)

**Definition:** The cost function that heavily punishes confident wrong predictions. J = -(1/m) * sum [ y*log(p) + (1 - y)*log(1 - p) ]
**Example:** Actual = 1, predicted p = 0.9 -> loss = -log(0.9) = 0.105 Actual = 1, predicted p = 0.1 -> loss = -log(0.1) = 2.303

Why not MSE:
1. With the sigmoid inside, MSE becomes a NON-CONVEX function with many local minima, so gradient descent may get stuck. Log loss is convex -> one global minimum.
2. MSE gives very small gradients when the model is confidently wrong (sigmoid is flat at the ends), so learning is slow. Log loss gives a large penalty and a strong gradient in that case.
3. Log loss comes from maximum likelihood, which fits probabilities correctly.

### Q72. Explain how a decision tree is built using entropy, information gain, and the Gini index. Compute the root node for the PlayTennis dataset. How do pre-pruning and post-pruning prevent overfitting? Compare ID3, C4.5, and CART.

#### Decision tree

**Definition:** A flowchart-like model that splits data with if-else questions on features until each leaf gives a decision.
**Example:** A bank's loan check - "Income > 5 lakh?" -> "Existing loan?" -> Approve / Reject.

#### Entropy

**Definition:** A measure of impurity (mixed-up-ness) of a set. 0 = all one class, 1 = 50/50 mix (for two classes). Entropy(S) = - sum p_i * log2(p_i)
**Example:** A box with only red balls has entropy 0; half red, half blue has entropy 1.

#### Information gain

**Definition:** How much entropy decreases after splitting on a feature. The feature with the HIGHEST gain is chosen for the split. Gain(S, A) = Entropy(S) - sum (|Sv| / |S|) * Entropy(Sv)

#### Gini index

**Definition:** Another impurity measure: Gini = 1 - sum p_i^2. 0 = pure. Used by CART; faster because it has no logarithm.

PlayTennis root node (14 days: 9 Yes, 5 No): Entropy(S) = -(9/14)log2(9/14) - (5/14)log2(5/14) = 0.940 Gini(S)    = 1 - (9/14)^2 - (5/14)^2              = 0.459

Outlook: Sunny    (2+, 3-) -> 0.971 Overcast (4+, 0-) -> 0.000 Rain     (3+, 2-) -> 0.971 Weighted = (5/14)*0.971 + (4/14)*0 + (5/14)*0.971 = 0.694 Gain(Outlook)     = 0.940 - 0.694 = 0.246

Humidity: High   (3+, 4-) -> 0.985 Normal (6+, 1-) -> 0.592 Weighted = (7/14)*0.985 + (7/14)*0.592 = 0.789 Gain(Humidity)    = 0.151

Wind: Weak   (6+, 2-) -> 0.811 Strong (3+, 3-) -> 1.000 Weighted = (8/14)*0.811 + (6/14)*1.000 = 0.892 Gain(Wind)        = 0.048

Temperature: Hot  (2+, 2-) -> 1.000 Mild (4+, 2-) -> 0.918 Cool (3+, 1-) -> 0.811 Weighted = (4/14)*1 + (6/14)*0.918 + (4/14)*0.811 = 0.911 Gain(Temperature) = 0.029

Highest gain = Outlook (0.246) -> ROOT NODE = Outlook.
Overcast branch is pure (always Yes) -> leaf. Sunny then splits on
Humidity, Rain splits on Wind.

Outlook
/     |      \
Sunny  Overcast   Rain |       |         |
Humidity   Yes       Wind /    \              /   \
High  Normal       Strong  Weak No    Yes           No     Yes

#### Pre-pruning (early stopping)

**Definition:** Stop growing the tree early using limits such as max_depth, min_samples_split, or minimum gain.
**Example:** "Don't ask more than 5 questions."

#### Post-pruning

**Definition:** Grow the full tree, then cut back branches that do not improve accuracy on validation data (e.g. reduced-error pruning, cost-complexity pruning in CART).
**Example:** Writing a long essay, then deleting paragraphs that add nothing.

Both prevent overfitting: a full tree memorises noise (one leaf per
training row); a pruned tree keeps only general rules.

```text
   Algorithm | Split criterion   | Feature types           | Tree   | Extras
   ----------+-------------------+-------------------------+--------+------------------
   ID3       | Information gain  | Categorical only        | Multi- | No pruning, no
             |                   |                         | way    | missing values
   C4.5      | Gain ratio        | Categorical + numeric   | Multi- | Handles missing
             | (fixes bias to    | (thresholds)            | way    | values, post-pruning
             | many-valued attrs)|                         |        |
   CART      | Gini (classif.),  | Categorical + numeric   | Binary | Classification AND
             | MSE (regression)  |                         | only   | regression, cost-
             |                   |                         |        | complexity pruning
   (scikit-learn's DecisionTreeClassifier is CART-based.)
```

### Q73. Explain the Naive Bayes classifier and its independence assumption. Classify a new sample from a small weather dataset and explain why Laplace smoothing is needed.

#### Naive Bayes classifier

**Definition:** A probabilistic classifier based on Bayes' theorem that picks the class with the highest posterior probability. P(class | features) is proportional to P(class) * P(f1 | class) * P(f2 | class) * ...
**Example:** Spam filter - words like "free", "lottery", "winner" raise the probability of spam.

#### Independence ("naive") assumption

**Definition:** It assumes all features are independent of each other given the class - rarely true, but it still works well in practice.
**Example:** It treats "free" and "offer" in an email as unrelated, even though they often appear together.

Classify X = <Outlook = Sunny, Temp = Cool, Humidity = High, Wind = Strong>
using the 14-day PlayTennis data (9 Yes, 5 No):

P(Yes) = 9/14                 P(No) = 5/14
| P(Sunny | Yes)  = 2/9         P(Sunny | No)  = 3/5 |
|---|---|---|
| P(Cool | Yes)   = 3/9         P(Cool | No)   = 1/5 |
| P(High | Yes)   = 3/9         P(High | No)   = 4/5 |
| P(Strong | Yes) = 3/9         P(Strong | No) = 3/5 |

Yes: 9/14 * 2/9 * 3/9 * 3/9 * 3/9 = 0.0053
**No:** 5/14 * 3/5 * 1/5 * 4/5 * 3/5 = 0.0206

0.0206 > 0.0053 -> Prediction = NO (don't play tennis)
Normalised: P(No | X) = 0.0206 / (0.0206 + 0.0053) = 0.795 (about 80%)

#### Laplace smoothing

**Definition:** Adding 1 to every count so that no probability becomes zero. P(value | class) = (count + 1) / (class count + k) (k = number of possible values of that feature)
**Why needed:** P(Overcast | No) = 0/5 = 0. Any new day with Overcast gets P(No) = 0 because the whole product becomes zero, no matter how strongly other features point to No.
With smoothing: P(Overcast | No) = (0 + 1) / (5 + 3) = 1/8 = 0.125
**Example:** A spam filter seeing a brand-new word must not decide the whole email from that single unseen word.

### Q74. Explain the Support Vector Machine: hyperplane, margin, and support vectors. What are the kernel trick and the soft-margin parameter C? Name common kernels and say when you would use each.

#### Support Vector Machine (SVM)

**Definition:** A classifier that finds the boundary which separates the classes with the WIDEST possible gap.
**Example:** Drawing the widest possible road between two villages so no house is too close to the road.

#### Hyperplane

**Definition:** The decision boundary: w.x + b = 0. It is a line in 2D, a plane in 3D, and a hyperplane in higher dimensions.

#### Margin

**Definition:** The distance between the hyperplane and the nearest points of each class. Margin width = 2 / ||w||. SVM maximises it, which helps generalisation.

#### Support vectors

**Definition:** The training points closest to the hyperplane. Only they decide where the boundary goes; other points can be removed without changing it.
**Example:** The houses right at the edge of the road decide where the road goes.

#### Kernel trick

**Definition:** Computing similarity as if data were mapped to a higher dimension, without actually computing the mapping, so a non-linear boundary becomes linear there.
**Example:** Red points in the centre and blue in a ring around them cannot be split by a line in 2D; add z = x^2 + y^2 and a flat plane separates them in 3D.

#### Soft margin and C

**Definition:** Soft margin allows some points to be inside the margin or misclassified. C controls the penalty for these errors. Large C -> few errors allowed, narrow margin, risk of overfitting. Small C -> more errors allowed, wide margin, smoother model.
**Example:** Large C = strict teacher (no mistakes accepted), small C = lenient teacher who looks at the overall picture.

```text
Common kernels:
   Kernel     | Formula idea               | Use when
   -----------+----------------------------+----------------------------------
   Linear     | x . y                      | Data is linearly separable or has
              |                            | many features (text classification)
   Polynomial | (x . y + c)^d              | Feature interactions matter
              |                            | (some image tasks)
   RBF /      | exp(-gamma*||x - y||^2)    | Default for non-linear data with
   Gaussian   |                            | no prior knowledge
   Sigmoid    | tanh(a x . y + c)          | Behaves like a neural network;
              |                            | rarely used
```

### Q75. Explain the K-Nearest Neighbours algorithm. How do you choose K? Compare Euclidean, Manhattan, and Minkowski distance. Why is KNN called a lazy learner, and what is its prediction cost?

#### K-Nearest Neighbours (KNN)

**Definition:** To classify a new point, find the K closest training points and take a majority vote (or the average, for regression).
**Example:** To guess a new student's hostel-food preference, ask the 5 students most similar to them.

Steps: 1. Choose K.  2. Compute distance to every training point.
3. Pick the K nearest.  4. Majority vote / average.

#### Choosing K

- Small K (K = 1): very sensitive to noise -> overfitting (high variance).
- Large K: too smooth, ignores local patterns -> underfitting (high bias).
- Choose K by cross-validation (try K = 1, 3, 5, ... and plot the error).
- Use an ODD K for two classes to avoid ties. A common start: K ~ sqrt(n).

Distances between A(1, 2) and B(4, 6):
#### Euclidean distance

**Definition:** Straight-line ("as the crow flies") distance. sqrt((4-1)^2 + (6-2)^2) = sqrt(9 + 16) = 5
**Example:** Drone flying directly between two points.

#### Manhattan distance

**Definition:** Sum of absolute differences - distance along a grid. |4-1| + |6-2| = 3 + 4 = 7
**Example:** Taxi driving through city blocks; works better in high dimensions.

#### Minkowski distance

**Definition:** The general formula (sum |xi - yi|^p)^(1/p). p = 1 gives Manhattan, p = 2 gives Euclidean.

#### Lazy learner

**Definition:** KNN does no training - it simply stores the data and does all the work at prediction time.
**Example:** A student who doesn't study beforehand but searches the textbook during an open-book exam.

#### Prediction cost

**Training:** O(1) (just store the data)
**Predict:** O(n * d) per query - distance to all n points with d features.
So KNN is slow for large datasets; KD-trees, ball trees, or approximate
nearest-neighbour search speed it up. Features must be scaled first.

### Q76. Compare bagging, boosting, and stacking. Explain how Random Forest, AdaBoost, and Gradient Boosting (XGBoost) work, and say which one reduces variance and which one reduces bias.

#### Ensemble learning

**Definition:** Combining many models to get a better prediction than any single model.
**Example:** Asking a panel of doctors instead of one doctor.

#### Bagging (Bootstrap Aggregating)

**Definition:** Train many models in PARALLEL on random samples (with replacement) of the data, then vote/average. Mainly REDUCES VARIANCE.
**Example:** 100 people each guess a jar's sweet count; the average is close to the truth.

#### Boosting

**Definition:** Train models one after another (SEQUENTIALLY); each new model focuses on the mistakes of the previous ones. Mainly REDUCES BIAS (and some variance).
**Example:** A student revising only the questions they got wrong in the last mock test.

#### Stacking

**Definition:** Train different types of models (e.g. SVM, tree, KNN), then a final "meta-model" learns how best to combine their predictions.
**Example:** A head chef tasting dishes from specialist cooks and deciding the final menu.

#### Random Forest (bagging)

**Definition:** Many decision trees, each trained on a bootstrap sample and considering only a random subset of features at each split; final answer by majority vote.
**Example:** Loan approval - 500 trees vote; feature randomness keeps the trees different from each other.

#### AdaBoost (boosting)

**Definition:** Trains weak learners (usually depth-1 "stumps") one by one, increasing the WEIGHT of misclassified examples each round. Final model = weighted vote, with better learners getting more say.
**Example:** Face detection (Viola-Jones) used AdaBoost.

#### Gradient Boosting / XGBoost (boosting)

**Definition:** Each new tree is trained to predict the RESIDUAL errors (negative gradient of the loss) of the current model; its predictions are added with a small learning rate. XGBoost adds regularization, parallel processing, and missing-value handling.
**Example:** House price model predicts 50 L, actual 60 L; next tree learns the remaining +10 L.

```text
   Method   | Training   | Reduces    | Overfitting risk  | Example
   ---------+------------+------------+-------------------+---------------
   Bagging  | Parallel   | Variance   | Low               | Random Forest
   Boosting | Sequential | Bias       | Higher (needs     | AdaBoost, XGBoost
            |            |            | tuning)           |
   Stacking | Two levels | Both       | Medium            | Kaggle solutions
```

### Q77. Explain the ROC curve and AUC. How do you choose a classification threshold, and when would you prefer a precision-recall curve instead?

#### ROC curve (Receiver Operating Characteristic)

**Definition:** A graph of True Positive Rate (recall) against False Positive Rate at every possible threshold. TPR = TP / (TP + FN)        FPR = FP / (FP + TN)
**Example:** For a COVID test, it shows how many sick people are caught versus how many healthy people get false alarms as the cut-off changes.

#### AUC (Area Under the ROC Curve)

**Definition:** A single number from 0 to 1 summarising the ROC curve. It is the probability that the model ranks a random positive higher than a random negative. 1.0 = perfect, 0.5 = random guessing, below 0.5 = worse than random.
**Example:** AUC = 0.92 -> in 92% of fraud/genuine pairs, the fraud gets the higher risk score.

```text
   TPR
   1.0 |      .------------   <- good model (AUC ~ 0.9)
       |    .'          .'
       |   /          .'
       |  /         .'   <- random (AUC = 0.5)
       | /        .'
       |/       .'
   0.0 +-------------------- FPR
       0                  1.0
```

#### Choosing a threshold

**Definition:** The probability cut-off above which we predict "positive" (default 0.5). Choose it based on the business cost of each error type.
- Missing a positive is costly (cancer, fraud) -> LOWER the threshold to raise recall.
- False alarms are costly (spam blocking important mail) -> RAISE the threshold to raise precision.
- No clear costs -> the point closest to the top-left corner, or the threshold that maximises Youden's J = TPR - FPR, or the best F1.

#### Precision-Recall curve

**Definition:** A graph of precision against recall at every threshold.
Prefer it when: the data is highly IMBALANCED and the positive class
matters most.
**Example:** Fraud = 0.1% of transactions. FPR stays tiny even with thousands of false alarms (because TN is huge), so ROC looks great; the PR curve reveals the low precision.

### Q78. Explain k-fold and stratified k-fold cross-validation. Compare grid search and random search for hyperparameter tuning.

#### Cross-validation

**Definition:** Testing a model on several different train/test splits of the same data to get a reliable estimate of its performance.
**Example:** Judging a student with 5 different mock tests instead of one.

#### k-fold cross-validation

**Definition:** Split the data into k equal parts (folds). Train on k-1 folds, test on the remaining one; repeat k times so every fold is the test set once. Report the average score.
Example (k = 5): Round 1: [Test][Train][Train][Train][Train] Round 2: [Train][Test][Train][Train][Train] ... Round 5: [Train][Train][Train][Train][Test] Final score = mean (and SD) of the 5 scores.

#### Stratified k-fold

**Definition:** k-fold where every fold keeps the same class ratio as the full dataset.
**Example:** If 10% of patients have the disease, every fold also has 10%
- essential for imbalanced data (otherwise a fold may have no
positives at all).

#### Hyperparameter

**Definition:** A setting chosen BEFORE training (not learned from the data).
**Example:** K in KNN, max_depth of a tree, C in SVM, learning rate.

#### Grid search

**Definition:** Try EVERY combination from a fixed list of values.
**Example:** C in {0.1, 1, 10} x gamma in {0.01, 0.1, 1} = 9 models, each cross-validated.
+ thorough, guaranteed to try every combination
- cost explodes as parameters grow

#### Random search

**Definition:** Try a fixed number of RANDOM combinations from ranges or distributions.
**Example:** 20 random (C, gamma) pairs from wide ranges.
+ much faster, often finds equally good results, because only a few hyperparameters really matter
- may miss the exact best point

Code: from sklearn.model_selection import GridSearchCV, StratifiedKFold grid = GridSearchCV(SVC(), {"C": [0.1, 1, 10], "gamma": [0.01, 0.1, 1]}, cv=StratifiedKFold(5), scoring="f1") grid.fit(X_train, y_train) print(grid.best_params_)

(Bayesian optimisation, e.g. Optuna, is a smarter third option.)

##### Q78 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 78.1** -- List out ALL the different ways to check accuracy / evaluate an ML model - after the evaluation phase, hyperparameter tuning, cross- validation, ROC-AUC, MSE, Type I/Type II, and so many others.

#### Why there isn't just "one" accuracy check

**Definition:** "Evaluation" is not a single number - it is a TOOLKIT, and different tools answer different questions (how WRONG is a number prediction? how often do we flag the wrong class? is the model STABLE across different data splits? is a setting CHOSEN well?).
**Simple:** Just like a doctor's full health check-up has many separate tests (BP, sugar, X-ray) - no single test tells the whole story - an ML model also needs several separate checks.

Below is the FULL list, grouped into categories, so revision is easy.

### A. CLASSIFICATION metrics (model predicts a CATEGORY)

```text
   Metric              | What it tells you                              | Formula / note
   ---------------------+--------------------------------------------------+------------------------------
   Confusion matrix    | The 4 raw counts everything else is built from | TP, FP, FN, TN (see Q42)
   Accuracy            | Fraction of ALL predictions that were correct  | (TP+TN)/Total - MISLEADING on
                        |                                                | imbalanced data (see FAQ 62)
   Precision           | Of all predicted POSITIVE, how many really are| TP/(TP+FP)
   Recall (Sensitivity)| Of all ACTUAL positive, how many we caught    | TP/(TP+FN) = 1 - Type II rate
   Specificity         | Of all ACTUAL negative, how many we correctly | TN/(TN+FP) = 1 - Type I rate
                        | left alone                                    |
   F1-score            | Single balance of precision and recall        | 2*P*R/(P+R)
   Type I error (alpha) | FALSE POSITIVE rate - wrongly flagging a      | FP/(FP+TN) - from Q55
                        | negative case as positive                     |
   Type II error (beta) | FALSE NEGATIVE rate - missing a real positive | FN/(FN+TP) - from Q55
                        | case                                          |
   ROC curve / AUC     | How well the model ranks positives above      | Area under TPR vs FPR curve
                        | negatives, across ALL thresholds               | (Q77); 0.5=random, 1.0=perfect
   PR-AUC               | Like ROC-AUC but for precision vs recall -    | Better than ROC-AUC on very
                        | better for imbalanced data                    | imbalanced data (e.g. fraud)
   Log loss /           | Penalises confident WRONG predictions more    | -mean[y*log(p)+(1-y)*log(1-p)]
   cross-entropy        | than unsure wrong ones                        | used while TRAINING too
   Cohen's Kappa        | Accuracy adjusted for what chance alone would | Useful for multi-class, imbalanced
                        | achieve                                       | data
   Multi-class versions| Precision/recall/F1 per class, then           | "macro" (treats classes equally)
                        | averaged                                      | vs "weighted" (by class size)
```

Verified example - disease test on 100 patients (20 sick, 80 healthy): TP=16, FN=4, FP=8, TN=72 Type I error (false alarm)  = 8/80  = 10.0%   -> Specificity = 90.0% Type II error (missed case) = 4/20  = 20.0%   -> Recall      = 80.0% Accuracy = 0.880   Precision = 0.667   F1 = 0.727
(Recall = 1 - Type II rate, and Specificity = 1 - Type I rate - this is
the direct link between Q55's hypothesis-testing errors and Q42's
classification metrics - they are literally the same numbers.)

### B. REGRESSION metrics (model predicts a NUMBER)

```text
   Metric    | What it tells you                              | Formula / note
   ----------+--------------------------------------------------+------------------------------
   MAE       | Average absolute error, in the SAME unit as y   | mean(|true - pred|)
   MSE       | Average SQUARED error - penalises big misses     | mean((true-pred)^2)
             | much more than small ones                        |
   RMSE      | Square root of MSE - back in the original unit,  | sqrt(MSE)
             | but still punishes big errors more                |
   R-squared | % of the variation in y EXPLAINED by the model    | 1 - SS_res/SS_tot (see Q70)
   Adjusted  | R^2 penalised for adding useless features         | prevents R^2 from always rising
   R-squared |                                                   | when you add more columns
   MAPE      | Average % error - easy to explain to managers    | mean(|true-pred|/true) * 100
```

Verified example - predicting 5 house prices (lakhs): true=[50,60,80,55,70]  pred=[48,65,75,60,68] MAE=3.80   MSE=16.60   RMSE=4.07   R^2=0.857   MAPE=6.1%

### C. CLUSTERING metrics (NO labels - unsupervised, see Q79)

**Silhouette score:** how close points are to their OWN cluster vs the nearest OTHER cluster (-1 to +1, higher is better).
**Elbow method:** plot error vs number of clusters K; pick the "elbow".
**Davies-Bouldin:** average similarity between each cluster and its most similar one (lower is better).

### D. RESAMPLING / VALIDATION TECHNIQUES (make metrics above trustworthy)

**Train/test split:** one-time quick check (see FAQ 43.2 - unreliable alone).
k-fold cross-validation: average + std across k splits (this question's main answer, Q78).
**Stratified k-fold:** k-fold that preserves class ratio in every fold
- essential for imbalanced data.
Leave-one-out (LOOCV)  : k-fold where k = number of rows; used only for VERY small datasets.
**Bootstrap resampling:** sample WITH replacement, many times, to estimate how a metric's value itself might vary.
**Time-series split:** folds respect TIME ORDER (never test on data from before the training period) - normal k-fold would leak future information.

### E. HYPERPARAMETER TUNING (choosing SETTINGS, not metrics themselves)

**Grid search:** try every combination (this question's main answer).
**Random search:** try random combinations - faster, nearly as good.
Bayesian optimisation (Optuna, Hyperopt): learns from past trials to pick the next promising combination - fewer trials needed.
**Early stopping:** stop training once validation score stops improving (very common for neural networks / boosting).
(Tuning uses one of the metrics in A/B/C above as its scoring target,
combined with cross-validation from D, so it is never done blindly.)

### F. STATISTICAL / RELIABILITY CHECKS (is the result trustworthy?)

**Confidence interval:** range the TRUE metric likely falls in, not just one point number.
**Paired significance test:** t-test / Wilcoxon on the SAME folds, to check if Model A beating Model B is real (FAQ 43.2).
**Learning curve:** accuracy vs training-set SIZE - shows if more data would help, and reveals overfitting (big gap between train and validation curve, see
**FAQ 68.1** -- on bias-variance).

**Calibration curve:** checks whether a predicted "80% probability" actually happens about 80% of the time.

### G. PRODUCTION / BUSINESS-LEVEL CHECKS (after deployment)

**A/B testing:** compare the model's REAL business impact (revenue, clicks, churn) on live traffic, not just offline metrics (FAQ 43.2).
Data / concept drift monitoring: track if incoming data or the true pattern is changing, making the model stale.
**Business metric:** the metric the COMPANY actually cares about (e.g. revenue per user), which may differ from the ML metric the model was trained/tuned on.

#### Python - verifying the metrics above on real numbers

import math
y_true = [50, 60, 80, 55, 70]
y_pred = [48, 65, 75, 60, 68]
errors = [t - p for t, p in zip(y_true, y_pred)]
mae  = sum(abs(e) for e in errors) / len(errors)
mse  = sum(e**2 for e in errors) / len(errors)
rmse = math.sqrt(mse)
ss_res = sum(e**2 for e in errors)
ss_tot = sum((t - sum(y_true)/len(y_true))**2 for t in y_true)
r2 = 1 - ss_res / ss_tot
print(f"MAE={mae:.2f} MSE={mse:.2f} RMSE={rmse:.2f} R2={r2:.3f}")
# MAE=3.80 MSE=16.60 RMSE=4.07 R2=0.857

TP, FN, FP, TN = 16, 4, 8, 72                 # from 20 sick, 80 healthy
precision, recall = TP/(TP+FP), TP/(TP+FN)
f1 = 2*precision*recall/(precision+recall)
type1 = FP/(FP+TN)                            # false alarm rate
type2 = FN/(FN+TP)                            # missed-case rate
print(f"Type I={type1:.1%} Type II={type2:.1%} " f"Precision={precision:.3f} Recall={recall:.3f} F1={f1:.3f}")
# Type I=10.0% Type II=20.0% Precision=0.667 Recall=0.800 F1=0.727
print("Recall == 1 - Type II:", round(recall,3) == round(1-type2,3))  # True
print("Specificity == 1 - Type I:", round(TN/(TN+FP),3) == round(1-type1,3))  # True

#### One-paragraph revision map

Pick the right METRIC (A: classification - accuracy/precision/recall/F1/
AUC/Type I/II; B: regression - MAE/MSE/RMSE/R^2; C: clustering -
silhouette) -> measure it RELIABLY (D: k-fold / stratified k-fold, not one
split) -> TUNE settings using that metric (E: grid/random/Bayesian search)
-> CONFIRM the result is real, not luck (F: confidence interval, paired
test, learning curve) -> finally VALIDATE in the real world (G: A/B test,
drift monitoring) before fully trusting the model.

Interview one-liner: "Evaluation isn't one number - I pick metrics based
on the problem (precision/recall/F1/AUC for classification, MSE/RMSE/R^2
for regression), measure them reliably with stratified k-fold cross-
validation instead of one split, tune hyperparameters with grid or random
search scored on that same metric, confirm differences with a paired
significance test and learning curves to rule out overfitting, and
finally validate with real A/B testing once deployed."

**FAQ 78.2** -- Of all these metrics, which one is used for which MODEL? Give one table connecting each algorithm to the metric that actually evaluates it.

#### The real rule: the metric follows the TASK, not the algorithm's name

**Definition:** A metric is NOT tied to one specific algorithm - it is tied to what the algorithm PREDICTS. Any classification algorithm (Logistic Regression, KNN, Naive Bayes, SVM, Decision Tree, Random Forest, Boosting, a neural net) can ALL be scored with the same classification metrics; any regression algorithm can all be scored with the same regression metrics.
**Simple:** The metric asks "what KIND of output did the model give?" - a number, a category, or a group - not "which algorithm made it?"
**Example:** Whether a restaurant bill is paid by cash, card, or UPI, the BILL AMOUNT is checked the same way (counting the total) - the payment method doesn't change how you verify the total.

#### Step 1 - group by what the algorithm OUTPUTS (this decides the metric family)

```text
   Output type            | Algorithms that give this output             | Metric family to use
   ------------------------+------------------------------------------------+-------------------------------
   A NUMBER                | Linear Regression, KNN (regression mode),     | MAE, MSE, RMSE, R^2,
   (regression)            | Decision Tree (regression), Random Forest     | Adjusted R^2, MAPE
                           | (regression), Gradient Boosting (regression), |
                           | Neural Network (regression head)              |
   A CATEGORY / probability| Logistic Regression, KNN (classifier), Naive  | Accuracy, Precision, Recall,
   (classification)        | Bayes, Decision Tree, SVM, Random Forest,     | F1, ROC-AUC, PR-AUC, Log loss,
                           | AdaBoost/XGBoost, Neural Network (classifier) | Type I/II error, Confusion matrix
   A GROUP, no labels      | K-Means, Hierarchical Clustering, DBSCAN      | Silhouette score, Elbow method,
   (clustering)            |                                                | Davies-Bouldin index
   FEWER FEATURES          | PCA, t-SNE, UMAP, LDA (as reducer)             | Explained variance ratio
   (dimensionality reduce) |                                                | (how much information is kept)
   PATTERNS / rules        | Apriori, FP-Growth                             | Support, Confidence, Lift (Q81)
   (association mining)    |                                                |
   A RANKED LIST            | Recommendation systems (any algorithm used    | Precision@K, Recall@K, NDCG,
   (ranking/recsys)        | to rank items), search engines                | MAP, Hit Rate (bonus - not core
                           |                                                | syllabus, but common interview Q)
```

#### Step 2 - one row per algorithm (direct answer table, as asked)

```text
   Algorithm                | Metric(s) you actually use to evaluate it
   --------------------------+--------------------------------------------------------------
   Linear Regression         | MSE, RMSE, MAE, R^2, Adjusted R^2
   Logistic Regression       | Accuracy, Precision, Recall, F1, ROC-AUC, Log loss
   KNN                       | Regression mode -> MSE/RMSE/R^2; Classifier mode -> Accuracy/
                             | Precision/Recall/F1 (same metrics as above, same output type)
   Naive Bayes               | Accuracy, Precision, Recall, F1, ROC-AUC (esp. for spam: Recall
                             | matters most - missing real spam vs. wrongly blocking a real mail)
   Decision Tree             | Classification -> Accuracy/Precision/Recall/F1; Regression ->
                             | MSE/RMSE/R^2 (same rule: depends on the LEAF type)
   SVM                       | Accuracy, Precision, Recall, F1, ROC-AUC (classification);
                             | MSE/R^2 if used as SVR (regression)
   Random Forest (Bagging)   | Same as its base task - classification or regression metrics;
                             | PLUS "out-of-bag (OOB) score" - a free built-in validation score
   AdaBoost / Gradient        | Same classification/regression metrics as above; training loss
   Boosting / XGBoost         | curve is watched closely (boosting can overfit if trained too long)
   K-Means                    | Silhouette score, Elbow method (inertia/WCSS vs K), Davies-Bouldin
   Hierarchical Clustering    | Silhouette score, Cophenetic correlation, dendrogram inspection
   DBSCAN                     | Silhouette score (careful with noise points), Davies-Bouldin
   PCA                        | Explained variance ratio / cumulative explained variance (Q61)
   Apriori / Association      | Support, Confidence, Lift (Q81)
   Neural Network             | Depends entirely on the TASK (see below) - there is no single
                             | "neural network metric"
```

#### Special case - Neural Networks (frequently asked: "what metric for deep

```text
   learning?") - the metric depends on the TASK, not on "it's a neural net":
   Task                       | Metric used
   ----------------------------+---------------------------------------------
   Image classification        | Accuracy, Precision, Recall, F1, Top-5 accuracy
   Object detection             | mAP (mean Average Precision), IoU (Intersection over Union)
   Image segmentation           | IoU, Dice coefficient
   Regression (e.g. price)      | MSE, RMSE, R^2 - same as Linear Regression
   Text classification          | Accuracy, F1, ROC-AUC - same as Logistic Regression
   Language models / text gen   | Perplexity, BLEU score (translation), ROUGE score (summarisation)
   Training progress itself     | Training loss vs Validation loss curve (watched every epoch to
                               | catch overfitting - see FAQ 68.1 on bias/variance)
```

#### Memory trick (ties FAQ 43.3's "when to use which model" to this)

"Classifiers share one metric family, regressors share another, and
clusterers share a third - the ALGORITHM changes, the metric family stays
fixed to the OUTPUT TYPE." So once you know Linear Regression's metrics
(MSE/RMSE/R^2), you automatically know them for every OTHER regression
algorithm too (KNN-regression, tree-regression, boosting-regression,
neural-net-regression) - no need to memorise them separately per
algorithm.

Interview one-liner: "Metrics are tied to the TASK, not the algorithm -
any classifier (logistic regression, SVM, decision tree, random forest,
even a neural net) is evaluated with accuracy/precision/recall/F1/ROC-AUC;
any regressor with MSE/RMSE/R^2; clustering with silhouette score; PCA
with explained variance; and Apriori with support/confidence/lift. The
only exception is deep learning on specialised tasks like object detection
or translation, where task-specific metrics like mAP, IoU, or BLEU are
used instead."

### Q79. Compare K-means, hierarchical clustering, and DBSCAN. Explain how to read a dendrogram and how the silhouette score and the elbow method evaluate clustering.

#### Clustering

**Definition:** Grouping similar data points together WITHOUT labels (unsupervised learning).
**Example:** Grouping customers by shopping behaviour for targeted offers.

#### K-means

**Definition:** Splits data into K groups by repeatedly assigning each point to the nearest centroid and moving each centroid to the mean of its points.
**Example:** Placing 3 delivery warehouses so that each customer is close to one.
+ fast, simple   - K must be given, finds only round (spherical) clusters, sensitive to outliers.

#### Hierarchical clustering

**Definition:** Builds a tree of clusters. Agglomerative (bottom-up): start with each point as its own cluster and repeatedly merge the two closest clusters (single / complete / average / Ward linkage).
**Example:** A family tree, or the biological classification of animals.
+ no need to choose K in advance, gives a dendrogram
- slow (O(n^2) memory or more), not suitable for very large data.

#### DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

**Definition:** Groups points that lie in dense regions; points in sparse regions are marked as noise. Uses eps (neighbourhood radius) and minPts (minimum neighbours for a core point).
**Example:** Finding crowded areas on a city map from GPS points - any shape, and isolated points are ignored.
+ finds any shape, detects outliers, no K needed
- struggles when clusters have different densities; sensitive to eps.

```text
   Feature        | K-means      | Hierarchical   | DBSCAN
   ---------------+--------------+----------------+-------------------
   Need K?        | Yes          | No (cut tree)  | No (eps, minPts)
   Cluster shape  | Spherical    | Depends on     | Any shape
                  |              | linkage        |
   Handles noise? | No           | No             | Yes (labels noise)
   Large data     | Good         | Poor           | Good with indexing
```

#### Dendrogram

**Definition:** The tree diagram from hierarchical clustering. The height where two branches join = the distance at which they were merged.
How to read: Draw a horizontal line across it. The number of vertical lines it cuts = the number of clusters. Cut across the tallest vertical gap (no merges) for natural clusters.

```text
           |      ____________
           |     |            |       <- cut here -> 2 clusters
           |   __|__        __|__
           |  |     |      |     |
           |  A     B      C     D
```

#### Silhouette score

**Definition:** For each point, s = (b - a) / max(a, b), where a = average distance to its own cluster and b = average distance to the nearest other cluster. Range -1 to +1; near +1 = well clustered, near 0 = on a border, negative = probably in the wrong cluster.
**Example:** Average silhouette 0.7 means customer groups are clearly separated. Pick the K with the highest average.

#### Elbow method

**Definition:** Plot WCSS (within-cluster sum of squares / inertia) against K. WCSS always drops as K grows; choose the K where the drop suddenly slows down - the "elbow".
**Example:** WCSS for K = 1..6: 1000, 400, 180, 160, 150, 145 -> elbow at K = 3.

### Q80. Compare L1 (Lasso) and L2 (Ridge) regularization. Explain geometrically why L1 produces sparse weights, and say when you would use Elastic Net.

#### Regularization

**Definition:** Adding a penalty for large weights to the loss function, so the model stays simple and does not overfit.
**Example:** A word limit on an essay forces you to keep only the important points.

#### L1 regularization (Lasso)

**Definition:** Penalty = lambda * sum |w|. It can push some weights to EXACTLY zero, so it also does feature selection.
**Example:** Of 100 features for predicting house price, Lasso keeps about 10 (area, location, ...) and sets the rest to 0.

#### L2 regularization (Ridge)

**Definition:** Penalty = lambda * sum w^2. It shrinks all weights towards zero but rarely makes them exactly zero; handles correlated features well.
**Example:** All features stay, but none gets a huge weight.

lambda (alpha) controls the strength: 0 = no regularization; too large =
underfitting.

Geometric reason L1 gives sparse weights (2 weights w1, w2):
- The loss contours are ellipses around the unregularised best point.
- The L1 constraint |w1| + |w2| <= t is a DIAMOND with corners on the axes.
- The L2 constraint w1^2 + w2^2 <= t is a CIRCLE.
- The solution is where the ellipse first touches the constraint shape. The diamond's corners stick out, so the ellipse usually touches a corner, where one weight = 0. The circle has no corners, so the touch point usually has both weights non-zero.

```text
            w2                          w2
             |  /\                       |  .--.
          ---+-<  >--- w1  (L1)       ---+-(    )--- w1  (L2)
             |  \/                       |  '--'
       corners on the axes          smooth, no corners
       -> weights become 0          -> weights small but non-zero
```

```text
   Feature                | L1 (Lasso)           | L2 (Ridge)
   -----------------------+----------------------+-----------------------
   Penalty                | sum |w|              | sum w^2
   Sparse weights         | Yes (feature select) | No
   Correlated features    | Picks one at random  | Shares weight among them
   Use when               | Many useless features| Most features useful
```

#### Elastic Net

**Definition:** Combines both penalties: lambda1*sum|w| + lambda2*sum w^2.
**Use when:** There are many features AND groups of correlated features (e.g. gene data, or many related marketing-spend columns). It selects features like Lasso but keeps correlated groups together like Ridge.

### Q81. Explain association rule mining with the Apriori algorithm. Define support, confidence, and lift, and generate rules from a small market- basket dataset.

#### Association rule mining

**Definition:** Finding "if X is bought then Y is also bought" patterns (X -> Y) in transaction data.
**Example:** Supermarkets place bread and butter close together; "Customers who bought this also bought..." on Amazon.

#### Support

**Definition:** How often an itemset appears in all transactions. support(X) = transactions containing X / total transactions
**Example:** Bread in 4 of 5 bills -> support = 0.8.

#### Confidence

**Definition:** How often the rule is true when X is bought. confidence(X -> Y) = support(X and Y) / support(X)
**Example:** Of the bills with butter, what fraction also have bread?

#### Lift

**Definition:** How much more likely Y is bought with X than on its own. lift(X -> Y) = confidence(X -> Y) / support(Y) > 1 = positive link, = 1 = independent, < 1 = negative link.

#### Apriori algorithm

**Definition:** Finds frequent itemsets level by level (1-item, 2-item, ...), using the Apriori property: "every subset of a frequent itemset must also be frequent", so any itemset with an infrequent subset is pruned without counting.
Steps: 1. Count 1-itemsets, keep those >= min support.
2. Join them to form 2-item candidates, prune, count, keep.
3. Repeat for larger itemsets until none are frequent.
4. Generate rules from frequent itemsets, keep those >= min confidence.

Market-basket dataset (5 transactions): T1: Bread, Milk, Butter T2: Bread, Milk T3: Bread, Butter T4: Bread, Milk, Butter T5: Milk, Jam Minimum support = 40% (count >= 2), minimum confidence = 60%

Step 1 - 1-itemsets: Bread 4 (0.8)  Milk 4 (0.8)  Butter 3 (0.6)  Jam 1 (0.2) -> Jam pruned

Step 2 - 2-itemsets: {Bread, Milk}   3 (0.6)   (T1, T2, T4) {Bread, Butter} 3 (0.6)   (T1, T3, T4) {Milk, Butter}  2 (0.4)   (T1, T4)        -> all frequent

Step 3 - 3-itemsets: {Bread, Milk, Butter} 2 (0.4)  (T1, T4)   -> frequent

```text
   Step 4 - rules:
   Rule                    | Support | Confidence      | Lift              | Keep?
   ------------------------+---------+-----------------+-------------------+------
   Butter -> Bread         | 0.6     | 3/3 = 1.00      | 1.00/0.8 = 1.25   | Yes
   Bread -> Butter         | 0.6     | 3/4 = 0.75      | 0.75/0.6 = 1.25   | Yes
   {Milk, Butter} -> Bread | 0.4     | 2/2 = 1.00      | 1.00/0.8 = 1.25   | Yes
   Milk -> Bread           | 0.6     | 3/4 = 0.75      | 0.75/0.8 = 0.94   | Weak (lift < 1)
   {Bread, Butter} -> Milk | 0.4     | 2/3 = 0.67      | 0.67/0.8 = 0.83   | Weak (lift < 1)
```

Insight: "Butter -> Bread" is a strong rule (100% confidence, lift 1.25)
-> place butter near bread or offer a combo. "Milk -> Bread" has 75%
confidence but lift < 1 - bread is popular anyway, so the rule is
misleading. This is why lift is checked, not only confidence.
