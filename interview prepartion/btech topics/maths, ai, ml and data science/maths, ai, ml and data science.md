# SUBJECT 8: MATHEMATICS, AI, ML AND DATA SCIENCE

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

### Q38. Explain conditional probability and Bayes' theorem. If 2% of transactions are fraudulent, a detector flags 90% of frauds, and it falsely flags 5% of genuine transactions, calculate the probability that a flagged transaction is fraudulent.

#### Probability

**Definition:** A number between 0 and 1 that says how likely an event is.
**Example:** Chance of rain tomorrow = 0.7 (70%).

#### Conditional probability

**Definition:** The probability of event A happening GIVEN that event B has already happened. Written P(A | B) = P(A and B) / P(B).
**Example:** P(traffic jam | it is raining) is higher than P(traffic jam) on a normal day.

#### Bayes' theorem

**Definition:** A formula to update a probability when new evidence arrives. It "reverses" a conditional probability: P(A | B) = P(B | A) * P(A) / P(B)
**Example:** A doctor knows how often a test is positive for sick people, and uses Bayes to find how likely a person with a positive test is actually sick.

Terms: Prior      P(A)     - belief before evidence (2% of transactions are fraud) Likelihood P(B | A) - how likely the evidence is if A is true (90%) Evidence   P(B)     - total probability of the evidence (all flags) Posterior  P(A | B) - updated belief after evidence (our answer)

Calculation: Given:  P(Fraud)              = 0.02    P(Genuine) = 0.98 P(Flag | Fraud)       = 0.90 P(Flag | Genuine)     = 0.05

Step 1 - total probability of a flag: P(Flag) = P(Flag|Fraud)*P(Fraud) + P(Flag|Genuine)*P(Genuine) = 0.90*0.02 + 0.05*0.98 = 0.018 + 0.049 = 0.067

Step 2 - Bayes: P(Fraud | Flag) = 0.018 / 0.067 = 0.2687  ->  about 26.9%

Check with 10,000 transactions: Frauds  = 200  -> flagged 90% = 180 Genuine = 9,800 -> wrongly flagged 5% = 490 Total flagged = 670 ; fraud among them = 180 / 670 = 26.9%

Interpretation: even with a 90% detector, only about 1 in 4 flagged
transactions is really fraud, because fraud is rare (low prior) and the 5%
false alarms on the huge genuine group add up. So flagged transactions
should go for a second check (OTP / manual review), not be blocked
directly.

### Q39. Explain BFS, uniform-cost search, and A* using route planning. What does it mean for an A* heuristic to be admissible?

#### Search problem

**Definition:** Finding a sequence of steps from a start state to a goal state, e.g. a path from one city to another.
**Example:** Google Maps finding a route from home to college.

Route map used (edge = road with cost in km): S-A = 1,  S-B = 4,  A-B = 2,  A-G = 10,  B-G = 3      (S = start, G = goal)

#### BFS (Breadth-First Search)

**Definition:** Explores level by level using a queue and finds the path with the FEWEST steps (edges), ignoring road costs.
**Example:** Fewest metro stations to change between, not shortest km.
**Result:** S -> A -> G (2 roads) but cost = 11 km - NOT the cheapest.

#### UCS (Uniform-Cost Search)

**Definition:** Always expands the node with the lowest total cost so far, g(n), using a priority queue. Finds the cheapest path when costs are positive (it is Dijkstra's idea).
**Example:** Choosing the route with the least total distance or fare.
**Trace:** S(0) -> add A(1), B(4) A(1) -> B improves to 3, add G(11) B(3) -> G improves to 6 G(6) -> goal reached
**Result:** S -> A -> B -> G, cost = 6 km (optimal).

#### A* search

**Definition:** Expands the node with the lowest f(n) = g(n) + h(n), where g(n) = cost so far and h(n) = estimated cost to the goal (heuristic). It is UCS plus a "sense of direction".
**Example:** Maps use straight-line distance to the destination as h(n), so they don't waste time exploring roads going the opposite way.
**Heuristic:** h(S)=5, h(A)=4, h(B)=2, h(G)=0
**Trace:** S f=0+5=5 -> add A f=1+4=5, B f=4+2=6 A f=5 -> B f=3+2=5, G f=11+0=11 B f=5 -> G f=6+0=6 G f=6 -> goal
**Result:** S -> A -> B -> G, cost = 6 (optimal), and on big maps A* expands far fewer nodes than UCS.

Comparison: Algorithm | Uses              | Optimal?               | Speed ----------+-------------------+------------------------+----------------- BFS       | number of steps   | only if all costs equal | fast, ignores cost UCS       | g(n)              | yes (positive costs)   | explores all directions A*        | g(n) + h(n)       | yes, if h is admissible | fastest with good h

#### Admissible heuristic

**Definition:** A heuristic that NEVER overestimates the true cost to reach the goal: h(n) <= actual cost from n to goal, for every n.
**Example:** Straight-line (air) distance is admissible for road travel - a road can never be shorter than the straight line.
**Check:** true costs to G: S=6, A=5, B=3, G=0
**h values:** S=5, A=4, B=2, G=0  -> all <= true cost -> admissible.
Why it matters: with an admissible heuristic, A* is guaranteed to return
the optimal path. If h overestimates, A* may skip the best route.
(Consistent heuristic: h(n) <= cost(n, n') + h(n') - a stronger property.)

### Q40. Compare supervised, unsupervised, and reinforcement learning. Give one application of each and identify what information the model learns from.

#### Machine Learning

**Definition:** Teaching computers to learn patterns from data and make decisions without being explicitly programmed with rules.
**Example:** Gmail learning to detect spam from millions of emails.

#### Supervised learning

**Definition:** The model learns from LABELLED data - inputs along with the correct answers - and learns to predict the answer for new inputs.
Learns from: Input-output pairs (X, y).
**Example:** Spam detection - emails labelled "spam" / "not spam". Also: house-price prediction (regression), loan approval (classification).

#### Unsupervised learning

**Definition:** The model learns from UNLABELLED data and finds hidden structure such as groups or patterns on its own.
Learns from: Only inputs X, no answers.
**Example:** Customer segmentation - an e-commerce site groups customers into "bargain hunters", "premium buyers", etc. Also: anomaly detection, market-basket analysis.

#### Reinforcement learning

**Definition:** An agent learns by trial and error, taking actions in an environment and receiving rewards or penalties, to maximise total reward over time.
Learns from: Rewards / penalties from its own actions.
**Example:** A robot or self-driving car learning to drive; AlphaGo learning to play Go; a game-playing bot. Like training a dog - treat for good behaviour.

```text
   Type           | Data              | Goal                   | Application
   ---------------+-------------------+------------------------+---------------
   Supervised     | Labelled (X, y)   | Predict y              | Spam filter
   Unsupervised   | Unlabelled (X)    | Find structure/groups  | Customer segments
   Reinforcement  | Rewards from env. | Best action policy     | Game AI, robots
```

### Q41. Explain overfitting and underfitting using training and validation results. Describe how regularization, cross-validation, and early stopping can help.

#### Overfitting

**Definition:** The model memorises the training data, including noise, so it performs very well on training data but poorly on new data.
**Example:** A student who memorises last year's question paper scores 100 on it but fails when new questions come.
**Signs:** Training accuracy 99%, validation accuracy 70% (big gap).

#### Underfitting

**Definition:** The model is too simple to learn the real pattern, so it performs poorly on BOTH training and new data.
**Example:** A student who studied only chapter 1 fails every paper.
**Signs:** Training accuracy 60%, validation accuracy 58% (both low).

#### Good fit

**Definition:** The model learns the general pattern - high and close training and validation scores.
**Signs:** Training 92%, validation 90%.

```text
   Situation    | Train score | Validation score | Fix
   -------------+-------------+------------------+---------------------------
   Underfitting | Low         | Low              | More complex model, more
                |             |                  | features, train longer
   Good fit     | High        | High (close)     | -
   Overfitting  | Very high   | Much lower       | Regularization, more data,
                |             |                  | simpler model, early stop
```

#### Regularization

**Definition:** Adding a penalty for large weights to the loss function, so the model stays simpler and does not memorise noise. L1 (Lasso) adds |w|, L2 (Ridge) adds w^2; dropout in neural networks.
**Example:** Like telling a student "explain in simple steps" - avoids over-complicated answers that only fit one question.

#### Cross-validation

**Definition:** Splitting data into k parts (folds), training on k-1 and testing on the remaining one, rotating k times, and averaging the score. Gives a reliable estimate and helps choose hyperparameters.
**Example:** Testing a student with 5 different question papers instead of one, then averaging.

#### Early stopping

**Definition:** While training, watch the validation loss and stop when it starts increasing, even if training loss is still going down.
**Example:** Stop practising the same paper once your mock-test scores stop improving.

```text
   Loss curve picture:
       Loss
        |\   training loss
        | \_______________
        |  \     ___----- validation loss starts rising -> overfitting
        |   \___/
        |       ^ stop here (early stopping point)
        +-------------------------- epochs
```

### Q42. Given TP=40, FP=10, FN=20, and TN=130, calculate accuracy, precision, recall, and F1-score. Explain which metric you would emphasize for fraud screening and why.

#### Confusion matrix

**Definition:** A table comparing actual and predicted classes - shows correct and wrong predictions of each type.
**Example:** Fraud system results for 200 transactions:

Predicted Fraud   Predicted Genuine
Actual Fraud           TP = 40           FN = 20
Actual Genuine         FP = 10           TN = 130

TP = fraud correctly caught       FN = fraud missed
FP = genuine wrongly flagged      TN = genuine correctly passed
Total = 40 + 10 + 20 + 130 = 200

#### Accuracy

**Definition:** Fraction of all predictions that are correct.
**Formula:** (TP + TN) / Total = (40 + 130) / 200 = 170 / 200 = 0.85 (85%)
**Example:** Out of 200 transactions, 170 were judged correctly.

#### Precision

**Definition:** Of everything the model flagged as positive, how many were really positive. "When it raises an alarm, is it right?"
**Formula:** TP / (TP + FP) = 40 / 50 = 0.80 (80%)
**Example:** Of 50 flagged transactions, 40 were real fraud.

#### Recall (Sensitivity / True Positive Rate)

**Definition:** Of all actual positives, how many the model caught. "How many frauds did we catch?"
**Formula:** TP / (TP + FN) = 40 / 60 = 0.667 (66.7%)
**Example:** Of 60 real frauds, 40 were caught and 20 escaped.

#### F1-score

**Definition:** The harmonic mean of precision and recall - one number that balances both.
**Formula:** 2 * P * R / (P + R) = 2 * 0.80 * 0.667 / (0.80 + 0.667) = 1.0667 / 1.4667 = 0.727 (72.7%)

Summary:  Accuracy 0.85 | Precision 0.80 | Recall 0.667 | F1 0.727

Which metric for fraud screening -> RECALL (first), then precision / F1:
- Missing a fraud (FN) means real money lost and an unhappy customer; a false alarm (FP) only costs an OTP or a phone call.
- Fraud is rare, so accuracy is misleading - a model that never flags anything can still have very high accuracy.
- Here recall is only 66.7%: one in three frauds escapes, so we would lower the decision threshold to catch more, while watching precision so the review team is not flooded with false alarms (PR curve / F1 / F2-score to balance).
Contrast: for a spam filter, precision matters more - you don't want an
important email (job offer) going to spam.

### Q43. Compare linear regression, logistic regression, and decision trees. For predicting whether a student will complete an online course, choose a starting model and explain your choice.

#### Linear regression

**Definition:** Predicts a continuous number by fitting a straight line: y = w1*x1 + w2*x2 + ... + b, minimising squared error.
**Example:** Predicting a house price from area and number of rooms.

#### Logistic regression

**Definition:** Predicts the probability of a class (yes/no) by passing a linear combination through the sigmoid function, which gives a value between 0 and 1.
**Example:** Probability that an email is spam; probability a loan will default.

#### Decision tree

**Definition:** Makes predictions by asking a series of if-else questions on features, splitting the data into branches until a leaf gives the answer. Works for classification and regression.
**Example:** "Is attendance > 75%? -> Did they submit assignments? -> Pass".

```text
   Feature            | Linear regression | Logistic regression | Decision tree
   -------------------+-------------------+---------------------+----------------
   Output             | Number            | Probability / class | Class or number
   Relationship       | Linear            | Linear (in log-odds)| Non-linear
   Interpretability   | High (weights)    | High (odds)         | High (rules)
   Needs scaling      | Helpful           | Helpful             | No
   Overfitting risk   | Low               | Low                 | High (if deep)
   Handles categories | Needs encoding    | Needs encoding      | Naturally
```

Choice for "will a student complete the online course?" (Yes / No): Start with LOGISTIC REGRESSION because:
- It is a binary classification problem -> linear regression is not suitable (it can predict values like 1.3 or -0.2).
- It gives a probability (e.g. 0.82 chance of completion), so the platform can rank students and send reminders to those below 0.4.
- It is simple, fast, and interpretable - coefficients show which factors matter (videos watched, quiz scores, days inactive), which is easy to explain to course coordinators.
- It is a strong baseline to compare against.
Then try a decision tree / random forest if the relationships look
non-linear (e.g. "drop-out risk jumps after 7 days of inactivity"), and
keep it only if it clearly beats the baseline on validation data.

##### Q43 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 43.1** -- What are the various parameters that decide which ML model is perfect for a given dataset?

#### Why this question matters

**Definition:** There is no single "best" algorithm for every problem (the "No Free Lunch" idea) - the right model depends on properties of YOUR data and YOUR problem. Choosing a model is really answering a checklist of questions about the dataset.
**Simple:** The model must FIT the data's shape, size, and purpose - like choosing footwear for an occasion: the "best" shoe depends on whether it's a wedding, a trek, or the gym.
**Example:** A hospital predicting readmission needs an EXPLAINABLE model (doctors must trust it); a video app recommending the next video just needs the MOST ACCURATE one - different priorities lead to different "best" models for similar-looking data.

#### The decision checklist (parameters, in the order you'd actually ask them)

```text
   Parameter                        | What to check                         | Real-life example
   ----------------------------------+----------------------------------------+------------------------------------
   1. Type of problem                | Predicting a NUMBER -> regression;    | House price (regression) vs
                                     | a CATEGORY -> classification; finding | spam/not-spam (classification) vs
                                     | groups -> clustering; no labels at    | customer segments (clustering) vs
                                     | all -> unsupervised                  | "which ads to show" (reinforcement)
   2. Size of the dataset            | Few rows (<1,000) -> simple models    | 50 patient records -> logistic
                                     | (linear/logistic, Naive Bayes); lots  | regression, NOT a deep neural net
                                     | of rows (lakhs+) -> complex models    | (would overfit badly); 10 crore
                                     | (deep learning, gradient boosting)    | clickstream rows -> neural net
                                     | can afford to be used                | justified
   3. Number of features             | Few features -> most models work;    | 500 patients x 20,000 gene markers
   (dimensionality)                  | MANY features vs FEW rows -> prefer  | -> regularized linear models (Lasso/
                                     | regularized / simple models, or do   | Ridge) or do PCA first, not a
                                     | dimensionality reduction (PCA) first | complex tree that will memorise noise
   4. Shape of the relationship      | A STRAIGHT LINE relationship ->      | Salary ~ years of experience (often
   (linear vs non-linear)            | linear/logistic regression; curved / | linear) vs house price near a metro
                                     | jumpy relationship -> trees, KNN,    | station (non-linear jump) -> tree/
                                     | kernel SVM, neural nets              | KNN captures the jump, a line cannot
   5. Interpretability needed        | Must EXPLAIN the decision (legal /   | Loan rejection, medical diagnosis,
                                     | medical / regulatory) -> linear/     | insurance claims -> must use
                                     | logistic regression, single decision | explainable models (regulations like
                                     | tree; "just get it right" -> neural  | RBI/GDPR require this); movie
                                     | nets, ensembles (black box OK)       | recommendation -> black box is fine
   6. Training time / compute budget | Need to retrain every hour on a      | Real-time fraud scoring -> fast
                                     | laptop -> fast simple models; have   | logistic regression / small tree;
                                     | GPUs and hours/days -> deep learning | Once-a-year cancer research model ->
                                     |                                      | can afford days of GPU training
   7. Prediction speed (latency)     | Must respond in milliseconds ->      | Ad bidding (must decide in <100 ms)
                                     | linear models, small trees; a few    | -> simple fast model; overnight
                                     | seconds is fine -> heavier ensembles | batch credit scoring -> can be heavy
   8. Noise / outliers in the data   | Very noisy -> regularized / robust   | Stock market data (very noisy) ->
                                     | models, ensembles (random forest);   | ensemble methods; clean sensor
                                     | clean data -> simpler models work    | readings -> simple regression is fine
   9. Missing values / messy data    | Lots of missing data -> tree-based   | Real-world hospital records (many
                                     | models (handle it natively) or       | blank fields) -> XGBoost/Random
                                     | needs heavy preprocessing for linear | Forest (handle NaN); clean lab data
                                     | models / neural nets                 | -> any model works
   10. Class balance (classification)| Highly imbalanced (1 fraud in 1,000) | Fraud detection -> models + SMOTE /
                                     | -> need resampling + the RIGHT       | class weights + precision-recall
                                     | metric, not just "accurate" models   | focus, not a model chosen on accuracy
   11. Need for probability vs label | Need a confidence score (e.g. rank   | "80% chance of default" to set
                                     | customers by risk) -> logistic       | interest rate -> logistic regression;
                                     | regression / calibrated models;      | "will it rain tomorrow, yes/no" only
                                     | only need yes/no -> any classifier   | -> any good classifier works
   12. Data type                     | Images -> CNN; sequences/text ->     | Chest X-ray diagnosis -> CNN;
                                     | RNN/Transformer; tabular rows ->     | customer complaint text -> Transformer/
                                     | tree-based models / linear models    | NLP model; bank transaction table ->
                                     |                                      | XGBoost / logistic regression
   13. Online/offline learning       | Data keeps streaming and patterns    | Spam detection (spam tactics
                                     | DRIFT -> models that update easily   | change weekly) -> online learning or
                                     | (SGD, online learning); data is      | frequent retraining; historical
                                     | fixed/stable -> any model, train once| weather patterns -> train once a year
```

#### Two of the most important parameters, demonstrated with code

(Because they often decide the winner all by themselves: the SHAPE of the
relationship, and the AMOUNT of training data.)

import random
random.seed(1)

def fit_linear(xs, ys):                  # simple least-squares line n = len(xs) mx, my = sum(xs) / n, sum(ys) / n a = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / \ sum((x - mx) ** 2 for x in xs) b = my - a * mx return lambda x: a * x + b

def knn_predict(xs, ys, k, xq):          # flexible, non-linear model order = sorted(range(len(xs)), key=lambda i: abs(xs[i] - xq)) return sum(ys[i] for i in order[:k]) / k

def mse(preds, trues): return sum((p - t) ** 2 for p, t in zip(preds, trues)) / len(preds)

TEST_X = list(range(1, 10))

def experiment(true_fn, n_train, noise=2): xs = [random.uniform(0, 10) for _ in range(n_train)] ys = [true_fn(x) + random.gauss(0, noise) for x in xs] true_vals = [true_fn(x) for x in TEST_X] lin = fit_linear(xs, ys) lin_mse = mse([lin(x) for x in TEST_X], true_vals) knn_mse = mse([knn_predict(xs, ys, 3, x) for x in TEST_X], true_vals) print(f"linear MSE={lin_mse:6.2f}   KNN MSE={knn_mse:6.2f}")

experiment(lambda x: 3 * x + 2, n_train=40)          # LINEAR pattern
experiment(lambda x: (x - 5) ** 2, n_train=40)       # NON-LINEAR pattern
experiment(lambda x: (x - 5) ** 2, n_train=5)        # NON-LINEAR, tiny data
experiment(lambda x: (x - 5) ** 2, n_train=300)      # NON-LINEAR, lots of data

Measured output: Pattern                          | linear regression | KNN (k=3) ---------------------------------+--------------------+----------- LINEAR, 40 rows                  | MSE =  0.01 (best) | MSE =  0.82 NON-LINEAR (curve), 40 rows      | MSE = 35.16        | MSE =  2.75 (best) NON-LINEAR, only 5 rows          | MSE = 47.99 (best!)| MSE = 52.29 NON-LINEAR, 300 rows             | MSE = 39.95        | MSE =  1.19 (best)

What this proves:
- On a LINEAR pattern, linear regression wins easily - simple models beat flexible ones when the true relationship IS simple (parameter 4).
- On a NON-LINEAR pattern with enough data, KNN wins by a huge margin - flexible models capture curves a straight line never can.
- But with only 5 NOISY points, KNN's advantage DISAPPEARS and it even loses - flexible models need enough data to "see" the real pattern instead of memorising noise (parameter 2 - connects to the bias-variance trade-off in machine learning.txt FAQ 68.1: low data pushes flexible models into high variance).
- With 300 points, KNN's advantage grows even bigger - more data lets flexible models shine.

#### A simple decision flow to START with

1. What am I predicting?  -> number / category / groups / sequence
2. How much clean, labeled data do I have?  -> little: simple model; lots: complex model can be justified
3. Does it need to be explained to a human?  -> yes: linear/logistic/tree; no: ensembles / neural nets allowed
4. Is the relationship likely to be a straight line, or curved/complex? -> straight: start linear; curved: start tree-based or kernel methods
5. Train it, measure on a held-out test set, and compare against a SIMPLE baseline before trusting a complex model (a complex model must clearly beat the baseline to justify its cost - see FAQ 7.1 on Big-O: the same "don't over-engineer" idea applies to choosing models, not just code).

Interview one-liner: "There's no universally best model - I check the
problem type, dataset size, dimensionality, whether the relationship looks
linear or not, how much interpretability and speed is required, and how
noisy or imbalanced the data is. I always start with a simple baseline
(linear/logistic regression) and only move to a more complex model if it
clearly beats that baseline on a held-out test set."

**FAQ 43.2** -- For a single task we try multiple models on the same dataset. How do we verify which one is actually best? What are the frequently used ways to check accuracy/performance?

#### Why "just compare accuracy numbers" is not enough

**Definition:** A single accuracy number from one lucky (or unlucky) train/ test split can be misleading - the "winner" can change just because of HOW the data happened to be split, not because one model is truly better.
**Simple:** Don't trust one exam result to rank students - check marks across SEVERAL tests before deciding who is genuinely better.
**Example:** Two students score 85 and 87 in one surprise quiz - that is not enough to say who is better overall; look at 5 tests across the term.

#### Frequently used ways, in the order you'd actually apply them

1. Simple train/test split (quick first check, NOT final proof)
**Definition:** Split data once (e.g. 80/20), train on one part, test on the other.
**Example:** A fast sanity check before investing more time.
**Problem:** The RESULT CHANGES depending on which rows ended up in the test set - an unreliable way to pick a final winner.

2. K-fold cross-validation (the standard, reliable way)
**Definition:** Split data into K parts (commonly K=5 or 10); train on K-1 parts, test on the remaining 1, repeat K times so every row is tested exactly once, then average the score.
**Example:** Instead of one surprise quiz, average a student's score across 5 different unit tests - much fairer judgement.
**What to look at:** the MEAN accuracy (overall performance) AND the STANDARD DEVIATION across folds (how STABLE/consistent the model is - low std = dependable, high std = risky).

3. Stratified K-fold (for imbalanced data - frequently asked)
**Definition:** Same as K-fold, but each fold keeps the SAME class proportion as the full dataset (e.g. always ~2% fraud in every fold).
**Example:** In fraud detection (1 fraud per 1,000), plain K-fold could accidentally put ZERO frauds in one fold - stratified K-fold prevents that.

4. Compare using the RIGHT metric, not just accuracy
**Definition:** Accuracy alone can hide a bad model (see Q42) - also compare precision, recall, F1, and ROC-AUC, chosen based on what matters for the problem.
**Example:** For cancer screening, compare models mainly on RECALL (catching real cases), not overall accuracy.

5. Statistical significance test (is the difference REAL or just luck?)
**Definition:** A paired test (paired t-test, or Wilcoxon signed-rank for non-normal scores) on the SAME folds' scores, to check if one model's advantage is bigger than random chance.
**Example:** Model A beats Model B by 1% - is that a real improvement, or could it just be noise? The test gives a clear yes/no.
(Connects to Subject 9, Q50 - the same idea used in research to decide
if one ML model is "meaningfully better" than another.)

6. Learning curves (train vs validation score as data size grows)
**Definition:** Plot accuracy against training set size for each model; shows whether a model is still improving with more data, or has plateaued, and reveals overfitting (big gap between train and validation curves - see FAQ 68.1 on bias and variance).
**Example:** A deep model that needs 1 lakh rows to beat a simple model may not be worth it if you only have 2,000 rows today.

7. Training time, inference speed, and resource cost (practical tie-breaker)
**Definition:** If two models perform about the same, prefer the simpler, cheaper, faster one (Occam's razor applied to ML).
**Example:** If logistic regression and a neural network both score 82% accuracy, deploy logistic regression - it is faster, cheaper to run, and easier to explain to a manager.

8. Business / real-world A-B testing (the final real-world proof)
**Definition:** Before fully trusting offline metrics, run the top model(s) live on a SMALL % of real traffic and compare the real business outcome (clicks, revenue, churn).
**Example:** A new recommendation model might score higher offline but actually reduce watch-time in a real A/B test online - offline metrics do not always match real-world impact.

Python - comparing 3 models on the SAME dataset, all 3 ways side by side:

import random
random.seed(3)
# Dataset: predict "will complete course" from videos watched + quiz score
N = 300
X, y = [], []
for _ in range(N): videos, quiz = random.uniform(0, 20), random.uniform(0, 100) score = 0.15*videos + 0.03*quiz - 2.0 + random.gauss(0, 1.0) X.append((videos, quiz)); y.append(1 if score > 0 else 0)

def majority_baseline(trX, trY): maj = 1 if sum(trY) >= len(trY)/2 else 0 return lambda x: maj

def threshold_stump(trX, trY):             # best single cut on quiz score best_t, best_acc = 0, 0 for t in range(0, 101, 2): preds = [1 if x[1] > t else 0 for x in trX] acc = sum(p == yt for p, yt in zip(preds, trY)) / len(trY) if acc > best_acc: best_acc, best_t = acc, t return lambda x: 1 if x[1] > best_t else 0

def knn_classifier(trX, trY, k=7): def predict(x): order = sorted(range(len(trX)), key=lambda i: (trX[i][0]-x[0])**2 + (trX[i][1]-x[1])**2) return 1 if sum(trY[i] for i in order[:k]) >= k/2 else 0 return predict

MODELS = {"Majority baseline": majority_baseline, "Threshold stump": threshold_stump, "KNN (k=7)": knn_classifier}

# ---- Way 1: ONE train/test split, repeated with different seeds ----
# seed=1: {'Majority': 0.700, 'Stump': 0.767, 'KNN': 0.800}
# seed=2: {'Majority': 0.633, 'Stump': 0.717, 'KNN': 0.817}
# seed=3: {'Majority': 0.733, 'Stump': 0.767, 'KNN': 0.867}
# -> every model's score JUMPS AROUND with the seed - risky to trust

# ---- Way 2: 5-fold cross-validation (mean +/- std) ----
# Majority baseline    mean=0.733  std=0.038
# Threshold stump      mean=0.730  std=0.037
# KNN (k=7)            mean=0.823  std=0.008   <- best AND most stable

# ---- Way 3: paired comparison on the SAME folds (KNN vs stump) ----
# mean difference = +0.093, t-statistic = 4.48
# -> KNN's advantage is large and consistent across folds, not luck

What the numbers teach (frequently asked follow-up):
- In the single-split test, the stump SOMETIMES beats the baseline and sometimes loses to it, depending only on the random seed - you could pick the "wrong winner" from a single split.
- Cross-validation's mean accuracy shows the stump (0.730) is actually about TIED with the majority baseline (0.733) - it is barely learning anything useful from quiz_score alone.
- KNN is the clear winner on BOTH counts: highest mean accuracy (0.823) AND lowest std (0.008, most stable across folds).
- The paired t-test confirms KNN's edge over the stump is large and consistent (t=4.48), not a coincidence.

Interview one-liner: "I never trust a single train/test split to pick the
best model - I use k-fold (or stratified k-fold) cross-validation to get a
mean and standard deviation per model, compare them on the metric that
matters for the problem (not just accuracy), check with a paired
significance test whether the difference is real, and only then consider
training cost and, where possible, validate the winner with a real A/B
test before fully trusting it."

**FAQ 43.3** -- One table: for each ML algorithm (decision tree, SVM, PCA, KNN, Naive Bayes, linear/logistic regression, bagging, boosting, and others) - when should we use which model?

#### How to read this table

**Definition:** Each row is one algorithm's "ID card" - what TYPE of problem it solves, the ONE condition where it shines, and the condition where you should AVOID it.
**Simple:** Match the algorithm's strength to your data's shape - like matching a tool to a job (hammer for nails, screwdriver for screws, not the other way round).

```text
   Algorithm           | Type (what it solves)       | USE it when ...                      | AVOID it when ...                    | Real-life example
   ---------------------+------------------------------+----------------------------------------+-----------------------------------------+---------------------------------
   Linear Regression    | Regression (number out)     | Relationship is roughly a straight     | Relationship is curved/complex, or     | Predicting salary from years of
                        |                              | line; need an interpretable model      | output must be a category              | experience
   Logistic Regression  | Classification (2+ classes) | Need a PROBABILITY + interpretable     | Classes are not linearly separable     | Spam/not-spam, loan default
                        |                              | model; want a strong fast baseline     | (complex boundary)                     | probability
   KNN                  | Classification / regression | Small-medium dataset, decision         | Large dataset (slow at prediction      | "Customers similar to you also
                        |                              | boundary is irregular, no training     | time), many features (curse of         | bought ..." recommendations
                        |                              | time wanted                            | dimensionality)                        |
   Naive Bayes          | Classification (esp. text)  | Features are roughly independent;      | Features are strongly correlated       | Spam filtering, sentiment
                        |                              | need a VERY fast, simple model with    | with each other (breaks its core        | analysis, document category
                        |                              | little data                            | assumption)                            | tagging
   Decision Tree        | Classification / regression | Need RULES a human can read; data      | Alone, on noisy data (overfits         | "Approve loan if income>50k AND
                        |                              | has non-linear splits / mixed types    | easily - usually combine into a        | credit_score>650" - visible rule
                        |                              | (numeric + categorical)                | forest instead)                        |
   SVM                  | Classification (margin-     | Clear margin between classes exists,   | Very large datasets (slow to train),   | Handwriting/digit recognition,
                        | based)                       | medium-size data, high-dimensional     | needs careful kernel/parameter          | face detection, bioinformatics
                        |                              | data (text, genes)                     | tuning                                 | gene classification
   Random Forest        | Classification / regression | Want high accuracy with little         | Need a simple, fully explainable       | Credit scoring, churn
   (Bagging)            |                              | tuning; data is noisy with outliers;   | single rule (forest = many trees,      | prediction, Kaggle baselines
                        |                              | want to reduce overfitting (variance)  | harder to explain than one tree)       |
   AdaBoost /            | Classification / regression | Need the HIGHEST accuracy possible;    | Data has a lot of noise/outliers       | Face detection (original
   Gradient Boosting /   |                              | okay with longer training time and     | (boosting can overfit to them);        | Viola-Jones used boosting),
   XGBoost (Boosting)    |                              | less interpretability                  | need fast training                     | Kaggle competition winners
   K-Means               | Clustering (unsupervised,   | Want to GROUP similar data, roughly    | Clusters are non-spherical / very      | Customer segmentation, image
                        | no labels)                   | know how many groups (K) exist,        | different sizes, or K is unknown       | compression, document grouping
                        |                              | spherical/well-separated clusters      | (try DBSCAN or hierarchical instead)   |
   PCA                   | Dimensionality reduction    | TOO MANY correlated features (curse    | Features are already few and           | Compressing 10,000 gene markers
                        | (unsupervised, preprocessing)| of dimensionality); want to speed up   | independent; need to EXPLAIN           | to 50 components before
                        |                              | training / visualize high-D data       | individual original features           | modelling; face recognition
   Neural Network /      | Classification / regression | HUGE dataset, complex patterns         | Small dataset (overfits badly),        | Image recognition, speech-to-
   Deep Learning          | (any complex pattern)        | (images, speech, text), accuracy       | need an explainable decision,          | text, ChatGPT-style language
                        |                              | matters more than explainability       | limited compute/time                   | models
   Apriori / Association | Pattern mining               | Want to find "items bought together"  | Need to PREDICT a specific outcome     | Market basket analysis
   Rules                 | (unsupervised)               | patterns in transactions               | (this finds patterns, not predictions) | ("bread -> butter")
```

#### Quick group-level summary (if the full table feels like too much at once)

```text
   Need to...                                    | Start with
   -----------------------------------------------+----------------------------------------
   Predict a NUMBER, simple relationship           | Linear Regression
   Predict a CATEGORY, need probability/explain    | Logistic Regression
   Predict a CATEGORY, no assumptions about shape  | Decision Tree -> Random Forest
   Squeeze out MAXIMUM accuracy, time available    | Gradient Boosting / XGBoost
   Text classification, very little data           | Naive Bayes
   Small dataset, irregular decision boundary      | KNN
   High-dimensional data (text, genes), clear gap  | SVM
   Too many correlated features                   | PCA (then feed into any model above)
   Group similar things, no labels                 | K-Means (-> DBSCAN if shapes are odd)
   Find "bought together" item patterns            | Apriori
   Massive data, images/speech/text, deep patterns | Neural Networks / Deep Learning
```

Memory trick: "Start simple (linear/logistic), add trees when the
relationship isn't a straight line, add an ensemble (bagging/boosting)
when a single tree overfits or underperforms, and only reach for deep
learning when the data is big enough and simple models plateau" - this
mirrors the checklist in FAQ 43.1 (dataset size, linearity, and
interpretability drive the choice) and the comparison method in FAQ 43.2
(cross-validate before trusting any "winner").

Interview one-liner: "I group algorithms by what they are built for -
linear/logistic for simple, interpretable relationships; trees and
ensembles (bagging/boosting) when the pattern is non-linear and accuracy
matters most; KNN and Naive Bayes as fast, low-data options; SVM for
high-dimensional data with a clear margin; PCA and K-Means as unsupervised
tools for reducing features or finding groups; and deep learning only once
the dataset is large enough to justify it."

### Q44. Explain K-means clustering using customer segmentation. Describe centroid assignment and updates, and explain how feature scaling and the choice of K affect results.

#### Clustering

**Definition:** An unsupervised method that groups similar data points together without using labels.
**Example:** A supermarket grouping customers by buying behaviour.

#### K-means clustering

**Definition:** Divides data into K groups, where each point belongs to the cluster with the nearest centre (centroid). It minimises the total squared distance of points to their centroids.
**Example:** An online store segments customers using annual spend and visits per month into K = 3 groups: "low spenders", "regular shoppers", "premium customers", and sends each group different offers.

Algorithm steps:
1. Choose K and pick K initial centroids (randomly, or k-means++).
2. Assignment step - assign every customer to the NEAREST centroid (usually Euclidean distance).
3. Update step - move each centroid to the MEAN of the customers assigned to it.
4. Repeat steps 2-3 until assignments stop changing (convergence).

Small example (1 feature - monthly spend in Rs. thousands): Data: 2, 3, 4, 10, 11, 12       K = 2, initial centroids 2 and 4
**Assign:** {2, 3} -> C1=2 ;  {4, 10, 11, 12} -> C2=4
**Update:** C1 = 2.5 ;  C2 = (4+10+11+12)/4 = 9.25
**Assign:** {2, 3, 4} -> C1 ; {10, 11, 12} -> C2
**Update:** C1 = 3 ; C2 = 11
**Assign:** no change -> stop. Clusters: low spenders and high spenders.

#### Feature scaling in K-means

**Definition:** Putting features on the same scale (standardization) before clustering.
**Why:** K-means uses distance. If annual spend is in rupees (0 - 5,00,000) and visits are 0-30, spend completely dominates and visits are ignored.
**Example:** Without scaling, clusters are formed only by spend; after standardization both spend and visit frequency shape the segments.

#### Choice of K

**Definition:** K is the number of clusters and must be chosen before running the algorithm.
**Effect:** Too small K -> very different customers are mixed together. Too large K -> tiny clusters that are not useful for business.
Methods    :
- Elbow method: plot inertia (within-cluster sum of squares) vs K and choose the K where the curve bends (stops dropping sharply).
- Silhouette score: measures how well each point fits its own cluster compared to others (-1 to 1, higher is better).
- Business sense: marketing team can run only 4 campaigns -> K about 4.

Limitations: sensitive to initial centroids (use k-means++ / multiple runs),
sensitive to outliers, and assumes roughly round, similar-sized clusters.

### Q45. Explain forward propagation, loss calculation, and backpropagation in a neural network. Describe what happens if the learning rate is too high or too low.

#### Neural network

**Definition:** A model made of layers of connected neurons; each neuron computes a weighted sum of its inputs plus a bias and applies an activation function.
**Example:** Recognising handwritten digits on a cheque.

#### Forward propagation

**Definition:** Passing the input through the network layer by layer to get the prediction: z = w*x + b, a = activation(z).
**Example:** An image enters, passes through hidden layers, and the output says "digit 7 with 92% probability".

#### Loss calculation

**Definition:** Measuring how wrong the prediction is using a loss function - MSE for regression, cross-entropy for classification.
**Example:** Predicted house price 48 lakh, actual 50 lakh -> loss measures that error of 2 lakh.

#### Backpropagation

**Definition:** Using the chain rule to calculate how much each weight contributed to the loss (the gradient), going backwards from output to input.
**Example:** After a team loses a match, the coach works backwards to see how much each player's mistake contributed.

#### Gradient descent (weight update)

**Definition:** Updating every weight in the direction that reduces the loss: w_new = w_old - learning_rate * (dLoss / dw)

Worked example - one neuron, linear output, loss L = (y - y_hat)^2: x = 1, w = 0.5, b = 0, true y = 1, learning rate = 0.1
**Forward:** y_hat = w*x + b = 0.5
**Loss:** L = (1 - 0.5)^2 = 0.25
Backward: dL/dw = -2 * (y - y_hat) * x = -2 * 0.5 * 1 = -1
**Update:** w = 0.5 - 0.1 * (-1) = 0.6
New prediction = 0.6 -> loss = 0.16 (smaller, so the model improved)

Training loop = forward -> loss -> backward -> update, repeated for many
epochs.

#### Learning rate

**Definition:** The step size used when updating weights.
**Example:** Walking downhill in fog - step size decides how fast and how safely you reach the bottom.

Too HIGH learning rate:
- Steps jump over the minimum; loss jumps up and down (oscillates) or even explodes (NaN), and the model never converges.
Too LOW learning rate:
- Very tiny steps; training is extremely slow and may get stuck in a poor local minimum / plateau before the time budget runs out.
Right learning rate:
- Loss decreases smoothly and steadily.
Fixes: try values like 0.1, 0.01, 0.001; use learning-rate schedules
(decay) or adaptive optimizers such as Adam.

### Q46. Compare CNNs and Transformers. Explain convolution and self-attention at a high level, and give an application where each is a sensible choice.

#### CNN (Convolutional Neural Network)

**Definition:** A neural network that uses small filters sliding over the input to detect local patterns (edges, textures, shapes), building up to whole objects in deeper layers.
**Example:** Detecting a tumour in an X-ray or recognising a face to unlock a phone.

#### Convolution

**Definition:** Sliding a small filter (e.g. 3x3) over an image and computing a weighted sum at each position, producing a feature map that shows where that pattern appears.
**Example:** Like scanning a page with a magnifying glass looking for one specific shape - the same filter is reused everywhere (weight sharing), so it works wherever the object appears.

#### Transformer

**Definition:** A neural network built on self-attention that looks at all parts of the input at the same time to understand how each part relates to every other part.
**Example:** ChatGPT, Google Translate, BERT in search engines.

#### Self-attention

**Definition:** For each word (token), the model computes how much it should "pay attention" to every other word, using Query, Key, and Value vectors: Attention = softmax(Q * K^T / sqrt(d)) * V.
**Example:** In "The animal didn't cross the road because IT was tired", attention links "it" to "animal", even though they are far apart.

```text
   Feature             | CNN                         | Transformer
   --------------------+-----------------------------+---------------------------
   Core operation      | Convolution (local filters) | Self-attention (global)
   Looks at            | Nearby pixels first         | All tokens at once
   Built-in assumption | Locality, translation       | Very few - learns relations
                       | invariance                  | from data
   Data needed         | Works with less data        | Needs large data / pretraining
   Compute             | Efficient on images         | Cost grows with length^2
   Best known for      | Images, video               | Text, speech, also images (ViT)
```

Sensible applications: CNN         -> Defect detection on a factory line or medical image classification with a few thousand labelled images; also runs fast on mobile/edge devices. Transformer -> Machine translation, chatbots, document summarisation, or sentiment analysis of reviews, where long-range context in text matters (usually by fine-tuning a pretrained model like BERT).

### Q47. Explain data leakage. A team scales the entire dataset before splitting it into training and test sets. Describe what goes wrong and how to correct the pipeline.

#### Data leakage

**Definition:** When information that would NOT be available at prediction time (especially from the test set or the target) sneaks into training, making the model look better than it really is.
**Example:** A student sees the exam paper before the exam - high marks, but no real learning. In the real world the model then fails.

Common types:
- Train-test contamination: preprocessing using test data (this case).
- Target leakage: a feature that is created after the outcome, e.g. using "loan_recovery_call_made" to predict loan default.
- Duplicate rows appearing in both train and test sets.
- Time leakage: using future data to predict the past.

What goes wrong when scaling before splitting:
- StandardScaler computes mean and SD on the WHOLE dataset, including the test rows.
- So the training data is transformed using statistics that already "know" the test set's distribution.
- The test score becomes optimistic (too good) and does not reflect performance on truly new data. The same problem occurs with imputation, PCA, feature selection, or SMOTE done before the split.

Wrong pipeline: X_scaled = StandardScaler().fit_transform(X)      # uses test data too X_train, X_test, y_train, y_test = train_test_split(X_scaled, y)

Correct pipeline - split first, fit only on training data: X_train, X_test, y_train, y_test = train_test_split( X, y, test_size=0.2, random_state=42, stratify=y)

scaler = StandardScaler()
X_train_s = scaler.fit_transform(X_train)   # learn mean/SD from train only
X_test_s  = scaler.transform(X_test)        # only APPLY to test

Best practice - use an sklearn Pipeline so cross-validation is also safe: from sklearn.pipeline import Pipeline from sklearn.preprocessing import StandardScaler from sklearn.linear_model import LogisticRegression from sklearn.model_selection import cross_val_score

pipe = Pipeline([ ("scaler", StandardScaler()), ("model",  LogisticRegression())
])
scores = cross_val_score(pipe, X_train, y_train, cv=5)  # scaler refit # in every fold
pipe.fit(X_train, y_train)
print(pipe.score(X_test, y_test))   # honest final test score

Rule to remember: "Split first. Fit on train. Transform test."
