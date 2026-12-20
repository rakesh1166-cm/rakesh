# Machine Learning — Semester Theory Question Bank: Answers

Exam level: B.Tech  
Answer length is matched to the marks: 2 marks = a short definition (3–4 lines),  
5 marks = explanation with points / example / table, 10 marks = detailed answer  
with headings, diagram and conclusion.  

## Module 1 — Introduction to machine learning

### Short-answer questions

#### Q1. Define machine learning and state its main purpose. — 2 Marks

**Ans:** Machine learning (ML) is a branch of Artificial Intelligence in which a computer  
learns patterns from data and improves its performance on a task through experience,  
without being explicitly programmed with rules.  
Tom Mitchell's definition: "A program learns from experience E with respect to task T  
and performance measure P, if its performance on T, measured by P, improves with E."  
Main purpose: to make predictions or decisions on new, unseen data automatically.  

#### Q2. What is supervised learning? Give one example. — 2 Marks

**Ans:** Supervised learning is a type of ML in which the model is trained on labelled  
data, i.e. every input (X) comes with the correct output (Y). The model learns a  
mapping f(X) -> Y and uses it to predict labels for new inputs.  
Example: Predicting house prices from area and location (regression), or classifying  
an e-mail as spam / not spam (classification).  

#### Q3. What is unsupervised learning? Give one example. — 2 Marks

**Ans:** Unsupervised learning is a type of ML in which the model is trained on unlabelled  
data. There is no correct output; the model discovers hidden structure, groups or  
patterns in the data by itself.  
Example: Customer segmentation – grouping customers by purchase behaviour using  
k-means clustering.  

#### Q4. Define semi-supervised learning. — 2 Marks

**Ans:** Semi-supervised learning uses a small amount of labelled data together with a  
large amount of unlabelled data for training. The labelled data guides the learning,  
and the unlabelled data helps the model understand the overall data distribution.  
It is used when labelling is costly, e.g. medical image labelling by doctors.  

#### Q5. What is reinforcement learning? — 2 Marks

**Ans:** Reinforcement learning (RL) is a type of ML in which an agent learns by  
interacting with an environment. The agent takes actions, receives rewards or  
penalties, and learns a policy that maximizes the total (cumulative) reward over time.  
Example: A robot learning to walk, or a program learning to play chess.  

#### Q6. Differentiate between machine learning and traditional programming. — 5 Marks

**Ans:**

In traditional programming, a programmer writes explicit rules; the computer applies  
those rules to input data to produce output.  
In machine learning, the computer is given data and the expected outputs; it learns  
the rules (the model) by itself.  

```text
    Traditional:  Data + Rules (program)  --> Output
    ML:           Data + Output (labels)  --> Rules (model)
```

| Basis              | Traditional programming          | Machine learning                    |
|--------------------|----------------------------------|-------------------------------------|
| Logic              | Written manually by programmer   | Learned automatically from data     |
| Input              | Data + rules                     | Data + expected outputs             |
| Output             | Answers                          | A model (rules) that gives answers  |
| Handling change    | Code must be rewritten           | Model is retrained on new data      |
| Complex problems   | Hard (face/speech recognition)   | Well suited                         |
| Data requirement   | Little data needed               | Large amount of data needed         |
| Example            | Calculator, payroll program      | Spam filter, recommendation system  |

#### Q7. Explain semi-supervised learning with a suitable real-world example. — 5 Marks

**Ans:**

Semi-supervised learning lies between supervised and unsupervised learning. It is  
trained on a small labelled dataset and a large unlabelled dataset.  

Why it is needed: Labelling data is expensive and slow (needs experts), but  
unlabelled data is cheap and plentiful.  

How it works (self-training approach):  
1. Train a model on the small labelled dataset.  
2. Use the model to predict labels for the unlabelled data ("pseudo-labels").  
3. Add the most confident predictions to the training set.  
4. Retrain the model and repeat until performance stops improving.  

Real-world example – Medical image diagnosis:  
A hospital has 1,00,000 X-ray images, but doctors have labelled only 1,000 as  
"pneumonia" or "normal". A model is first trained on the 1,000 labelled images,  
then it pseudo-labels the remaining images and is retrained on the larger set. This  
gives better accuracy than using only the 1,000 labelled images.  

Other examples: Google Photos face grouping (you name a few faces and it labels the  
rest), web page classification, speech recognition.  

### Long-answer questions

#### Q1. Explain the types of machine learning — supervised, unsupervised, semi-supervised and reinforcement learning — with suitable examples of each. — 10 Marks

**Ans:**

Machine learning algorithms are classified by the kind of data and feedback  
available during training.  

```text
                       Machine Learning
          ______________________|__________________________
         |               |                 |               |
    Supervised     Unsupervised     Semi-supervised   Reinforcement
   (labelled)      (unlabelled)    (few labels +     (rewards from
                                    many unlabelled)   environment)
```

1. Supervised learning  
   - Training data contains inputs together with correct outputs (labels).  
   - The model learns a function that maps inputs to outputs.  
   - Two types:  
   a) Classification – output is a category. Example: spam / not spam,  
   disease / no disease.  
   b) Regression – output is a continuous number. Example: predicting house price,  
   temperature.  
   - Algorithms: linear regression, logistic regression, decision tree, SVM, kNN.  

2. Unsupervised learning  
   - Training data has no labels.  
   - The model finds hidden patterns, groups or structure.  
   - Tasks:  
   a) Clustering – grouping similar items. Example: customer segmentation.  
   b) Dimensionality reduction – reducing the number of features. Example: PCA.  
   c) Association – finding rules. Example: "people who buy bread also buy butter".  
   - Algorithms: k-means, hierarchical clustering, DBSCAN, PCA.  

3. Semi-supervised learning  
   - Uses a small amount of labelled data and a large amount of unlabelled data.  
   - Useful when labelling is costly.  
   - Example: Medical images where only a few are labelled by doctors; face tagging  
   in Google Photos.  
   - Methods: self-training, pseudo-labelling.  

4. Reinforcement learning  
   - An agent interacts with an environment, takes actions and receives rewards or  
   penalties.  
   - The goal is to learn a policy that maximizes cumulative reward.  
   - No labelled data; learning happens by trial and error.  
   - Example: Game playing (AlphaGo, chess), self-driving cars, robot navigation.  
   - Algorithms: Q-learning, Deep Q-Network (DQN).  

Comparison:  

| Basis      | Supervised      | Unsupervised    | Semi-supervised    | Reinforcement      |
|------------|-----------------|-----------------|--------------------|--------------------|
| Data       | Labelled        | Unlabelled      | Few labels + many  | No fixed dataset;  |
|            |                 |                 | unlabelled         | reward signals     |
| Goal       | Predict output  | Find structure  | Predict output     | Maximize reward    |
| Feedback   | Direct (labels) | None            | Partial            | Delayed (reward)   |
| Example    | Spam filter     | Segmentation    | Medical imaging    | Game playing       |

Conclusion: The choice of learning type depends on whether labels are available,  
how costly labelling is, and whether the problem involves sequential decisions.  

**Quick revision (easy version):**

1. **Supervised Learning**
   - Input and output both are given.
   - Dataset contains a target column (label).
   - Model learns from examples with correct answers.
   - Example: Predict house prices.
2. **Unsupervised Learning**
   - Only input data is given.
   - No target/output column is provided.
   - Model discovers hidden patterns or groups.
   - Example: Customer clustering.
3. **Semi-supervised Learning**
   - A small part of the data has a target column; most of the data has none.
   - Model learns from the few labelled examples and uses the unlabelled data to improve.
   - Example: Medical X-rays where only a few images are labelled by doctors.
4. **Reinforcement Learning**
   - No predefined target column like supervised learning.
   - Agent takes actions and receives rewards or penalties.
   - Model learns through trial and error.
   - Example: Robot learning to walk or AI playing chess.

**Easy Difference:**
- Supervised = Learn from correct answers.
- Unsupervised = Discover hidden patterns.
- Semi-supervised = Learn from a few correct answers plus lots of unlabelled data.
- Reinforcement = Learn from rewards and penalties.

#### Q2. Describe the steps of the machine learning workflow (data, model, training, evaluation, deployment) with a neat labelled diagram. — 10 Marks

**Ans:**

The ML workflow is the step-by-step process of building a machine learning solution,  
from collecting data to using the model in the real world.  

```text
  +-------------+   +--------------+   +-------------+   +-------------+
  | 1. Problem  |-->| 2. Data      |-->| 3. Data     |-->| 4. Model    |
  | definition  |   | collection   |   | preparation |   | selection   |
  +-------------+   +--------------+   +-------------+   +-------------+
                                                                |
  +-------------+   +--------------+   +-------------+          v
  | 8. Monitor  |<--| 7. Deploy    |<--| 6. Evaluate |<--+-------------+
  | & retrain   |   |              |   |             |   | 5. Training |
  +-------------+   +--------------+   +-------------+   +-------------+
        |                                     |  (poor result: tune / change model)
        +----------- feedback loop -----------+------------------> back to step 3/4
```

Step 1 – Problem definition: Decide what to predict, the type of problem  
(classification, regression, clustering) and the success metric.  
Example: "Predict whether a customer will leave in the next month."  

Step 2 – Data collection: Gather data from databases, files, APIs, sensors, surveys.  
The quality and quantity of data decide how good the model can be.  

Step 3 – Data preparation (pre-processing):  
 - Handle missing values and remove duplicates and outliers.  
 - Encode categorical variables (one-hot / label encoding).  
 - Scale features (standardization / normalization).  
 - Feature engineering and feature selection.  
 - Split data into training, validation and test sets.  
This step usually takes most of the project time.  

Step 4 – Model selection: Choose suitable algorithms based on the problem, e.g.  
logistic regression, decision tree, random forest, SVM.  

Step 5 – Training: The model learns its parameters from the training data by  
minimizing a cost (loss) function, e.g. using gradient descent. Hyperparameters are  
tuned using the validation set.  

Step 6 – Evaluation: Test the model on unseen test data using metrics:  
 - Classification: accuracy, precision, recall, F1, ROC-AUC.  
 - Regression: MSE, RMSE, MAE, R-squared.  
If results are poor, go back and improve data, features or the model.  

Step 7 – Deployment: Save (serialize) the model and make it available to users,  
e.g. through a REST API, web application or mobile app, for batch or real-time  
predictions.  

Step 8 – Monitoring and maintenance: Track model performance in production, detect  
data drift and concept drift, and retrain the model with new data when needed.  

Conclusion: The ML workflow is iterative, not linear; models are continuously  
improved through feedback from evaluation and monitoring.  

#### Q3. Compare machine learning with traditional programming and discuss the situations in which machine learning is the better choice. — 10 Marks

**Ans:**

Traditional programming: The programmer studies the problem, writes explicit rules  
(if-else logic, formulas) and the computer applies them to data.  
Machine learning: The programmer provides data and examples of correct answers; the  
algorithm learns the rules automatically.  

```text
        Traditional programming              Machine learning
     +--------+                          +--------+
     |  Data  |--+                       |  Data  |--+
     +--------+  |   +---------+         +--------+  |   +-----------+
                 +-->| Computer|-->Output             +-->| Learning  |--> Model
     +--------+  |   +---------+         +--------+  |   | algorithm |   (rules)
     | Rules  |--+                       | Output |--+   +-----------+
     +--------+                          +--------+
```

Comparison:  

| Basis              | Traditional programming            | Machine learning                    |
|--------------------|------------------------------------|-------------------------------------|
| Approach           | Rule-based, written by humans      | Data-driven, learned by algorithm   |
| Input              | Data + rules                       | Data + labels/outputs               |
| Output             | Result                             | Model that produces results         |
| Adaptability       | Must rewrite code for changes      | Retrain on new data                 |
| Complexity limit   | Fails when rules are too complex   | Handles complex, fuzzy patterns     |
| Data needed        | Little                             | Large, good-quality data            |
| Explainability     | Fully transparent                  | Can be a "black box"                |
| Correctness        | Deterministic, exact               | Probabilistic, may make errors      |
| Example            | Banking interest calculation       | Fraud detection                     |

Situations where ML is the better choice:  
1. Rules are too complex to write by hand – e.g. recognizing faces, handwriting or  
   speech; nobody can write if-else rules for every face.  
2. The problem keeps changing – e.g. spam filtering, where spammers change their  
   tricks; an ML model can be retrained on new spam.  
3. Large amounts of data are available – e.g. recommendation systems on Amazon or  
   Netflix, which learn from millions of user interactions.  
4. Personalization is needed – e.g. news feeds, product recommendations for each user.  
5. Finding hidden patterns – e.g. customer segmentation, fraud detection, medical  
   diagnosis from scans.  
6. Prediction from historical data – e.g. stock trends, demand forecasting, churn  
   prediction.  

Situations where traditional programming is better:  
 - The rules are simple and well known (tax calculation, sorting).  
 - 100% exact, explainable results are required.  
 - Little or no data is available.  

Conclusion: ML is preferred when the logic is too complex or changes over time and  
enough data exists; traditional programming is preferred for fixed, well-defined  
rules.  

## Module 2 — Linear models

### Short-answer questions

#### Q1. Define linear regression. — 2 Marks

**Ans:** Linear regression is a supervised learning algorithm that models the  
relationship between a dependent variable (y) and one or more independent variables  
(x) by fitting a straight line:  
`y = b0 + b1*x1 + b2*x2 + ... + bn*xn`  
where b0 is the intercept and b1..bn are the coefficients. It is used to predict  
continuous values such as price or salary.  

#### Q2. What is a cost function? Name the cost function used in linear regression. — 2 Marks

**Ans:** A cost function measures how far the model's predictions are from the actual  
values; training tries to minimize it.  
Linear regression uses the Mean Squared Error (MSE):  
`J(b) = (1/n) * Σ (y_i − ŷ_i)²`  
(Often written as 1/(2n) to simplify the derivative.)  

#### Q3. What is the learning rate in gradient descent? — 2 Marks

**Ans:** The learning rate (α, alpha) is a hyperparameter that controls the size of the  
step taken towards the minimum of the cost function in each iteration:  
`b = b − α * (∂J/∂b)`  
Too small a value makes training slow; too large a value can overshoot the minimum  
and fail to converge.  

#### Q4. What is the sigmoid function and why is it used in logistic regression? — 2 Marks

**Ans:** The sigmoid function is σ(z) = 1 / (1 + e^(−z)). It maps any real number to a  
value between 0 and 1.  
In logistic regression it converts the linear output z = b0 + b1x into a probability  
of belonging to the positive class, which is then compared with a threshold (0.5) to  
assign a class.  

#### Q5. Define regularization and state its purpose. — 2 Marks

**Ans:** Regularization is a technique that adds a penalty term on the size of the model  
coefficients to the cost function:  
`Cost = Loss + λ * (penalty on weights)`  
Purpose: to prevent overfitting by keeping the model simple, so that it generalizes  
better to new data.  

#### Q6. State the assumptions of linear regression. — 5 Marks

**Ans:**

1. Linearity – The relationship between the independent variables and the dependent  
   variable is linear.  
2. Independence of errors – The residuals (errors) are independent of each other;  
   no autocorrelation (important in time-series data).  
3. Homoscedasticity – The residuals have constant variance at all levels of the  
   independent variables (no funnel shape in the residual plot).  
4. Normality of errors – The residuals are approximately normally distributed.  
5. No multicollinearity – The independent variables are not highly correlated with  
   each other (checked using correlation matrix or VIF).  
6. No significant outliers – Extreme values can distort the fitted line.  
If these assumptions are violated, the coefficients and predictions may become  
unreliable.  

#### Q7. Differentiate between Ridge (L2) and Lasso (L1) regularization. — 5 Marks

**Ans:**

Ridge cost  = MSE + λ Σ bj²       (L2 – sum of squares of coefficients)  
Lasso cost  = MSE + λ Σ |bj|      (L1 – sum of absolute coefficients)  

| Basis                 | Ridge (L2)                           | Lasso (L1)                              |
|-----------------------|--------------------------------------|-----------------------------------------|
| Penalty               | Square of coefficients               | Absolute value of coefficients          |
| Effect on weights     | Shrinks them close to zero, never    | Can shrink some exactly to zero         |
|                       | exactly zero                         |                                         |
| Feature selection     | No                                   | Yes (automatic)                         |
| Multicollinearity     | Handles well; spreads weight among   | Picks one feature from a correlated     |
|                       | correlated features                  | group, drops others                     |
| Resulting model       | All features kept                    | Sparse, simpler model                   |
| Best when             | Many features are all useful         | Only a few features are important       |

#### Q8. Explain the one-vs-rest strategy for multi-class classification with an example. — 5 Marks

**Ans:**

One-vs-rest (OvR), also called one-vs-all, converts a multi-class problem with K  
classes into K separate binary classification problems.  
Steps:  
1. For each class k, train a binary classifier: "class k" (positive) vs "all other  
   classes" (negative).  
2. For a new input, run all K classifiers; each gives a score/probability.  
3. Assign the class whose classifier gives the highest score.  

Example: Classifying fruits into Apple, Banana, Orange.  
 - Classifier 1: Apple vs (Banana, Orange)  
 - Classifier 2: Banana vs (Apple, Orange)  
 - Classifier 3: Orange vs (Apple, Banana)  
For a new fruit, the scores are 0.2, 0.7, 0.1, so it is classified as Banana.  

Advantages: Simple; works with any binary classifier (logistic regression, SVM).  
Limitation: Each classifier sees imbalanced data; scores may not be well calibrated.  

#### Q9. Differentiate between linear regression and logistic regression. — 5 Marks

**Ans:**

| Basis              | Linear regression                     | Logistic regression                     |
|--------------------|---------------------------------------|-----------------------------------------|
| Problem type       | Regression                            | Classification                          |
| Output             | Continuous value (−∞ to +∞)           | Probability (0 to 1) → class label      |
| Equation           | y = b0 + b1x                          | p = 1 / (1 + e^−(b0 + b1x))             |
| Curve              | Straight line                         | S-shaped sigmoid curve                  |
| Cost function      | Mean Squared Error                    | Log-loss (binary cross-entropy)         |
| Parameter fitting  | Least squares / gradient descent      | Maximum likelihood / gradient descent   |
| Example            | Predicting house price                | Predicting spam / not spam              |

### Long-answer questions

#### Q1. Explain how gradient descent works to minimize the cost function in linear regression. Illustrate the effect of a very small and a very large learning rate. — 10 Marks

**Ans:**

Gradient descent is an iterative optimization algorithm used to find the values of  
the parameters (b0, b1) that minimize the cost function.  

Model:          ŷ = b0 + b1 x  
Cost function:  J(b0, b1) = (1/2n) Σ (ŷ\_i − y\_i)²  

Idea: The cost function of linear regression is bowl-shaped (convex). Gradient  
descent starts at a random point and keeps moving "downhill" in the direction of the  
negative gradient (steepest descent) until it reaches the bottom (minimum).  

Algorithm:  
1. Initialize b0 and b1 (e.g. to 0).  
2. Compute predictions ŷ for all training examples.  
3. Compute the gradients (partial derivatives):  
`∂J/∂b0 = (1/n) Σ (ŷ_i − y_i)`  
`∂J/∂b1 = (1/n) Σ (ŷ_i − y_i) x_i`  
4. Update the parameters simultaneously:  
`b0 = b0 − α ∂J/∂b0`  
`b1 = b1 − α ∂J/∂b1`  
5. Repeat steps 2–4 until the cost stops decreasing (convergence) or a maximum number  
   of iterations is reached.  

```text
  Cost J
    |  \                         /
    |   \                       /
    |    *  start              /
    |     \ *                 /
    |      \  *              /
    |       \   * steps     /
    |        \    *  *  * /
    |         \_____*____/
    |             minimum
    +----------------------------- parameter b
```

Effect of the learning rate (α):  

(a) Very small α:  
   - Very tiny steps are taken.  
   - Converges, but takes a very large number of iterations; training is slow.  

```text
     J |\                /
       | *              /
       |  ***          /
       |     *****    /
       |          ****  (slowly reaches minimum)
```

(b) Very large α:  
   - Steps are so big that they jump over the minimum.  
   - The cost may oscillate or even increase, and the algorithm diverges.  

```text
     J |\  *         * /
       | \     *  *   /
       |  \   *  *   /    (bouncing from side to side, overshooting)
       |   \________/
```

(c) Good α: Cost decreases steadily and converges quickly.  

Types of gradient descent:  
 - Batch GD: uses all training examples per update (stable, slow for big data).  
 - Stochastic GD: uses one example per update (fast, noisy).  
 - Mini-batch GD: uses small batches (common in practice).  

Practical tips: Scale features so that gradient descent converges faster; plot cost  
vs iterations to choose α (try 0.001, 0.01, 0.1 …).  

Conclusion: Gradient descent minimizes the cost by repeatedly moving parameters  
opposite to the gradient; choosing a suitable learning rate is essential for fast  
and stable convergence.  

#### Q2. Describe logistic regression for binary classification. Explain the role of the sigmoid function, the decision boundary and the log-loss cost function. — 10 Marks

**Ans:**

Logistic regression is a supervised learning algorithm used for binary  
classification (output 0 or 1). Despite its name, it is a classification algorithm.  
It predicts the probability that an input belongs to the positive class.  

1. Linear part:  
`z = b0 + b1x1 + b2x2 + ... + bnxn`  

2. Sigmoid function:  
`p = σ(z) = 1 / (1 + e^(−z))`  
   - Converts z (any real number) into a probability between 0 and 1.  
   - z → +∞  ⇒ p → 1;  z → −∞  ⇒ p → 0;  z = 0  ⇒ p = 0.5.  

```text
       p
     1 |                  ________
       |               _/
   0.5 |- - - - - - - *
       |           _/
     0 |_________/
       +-----------------+----------- z
                         0
```

3. Decision boundary:  
   - A threshold is applied to the probability:  
   predict class 1 if p ≥ 0.5, else class 0.  
   - p ≥ 0.5 is the same as z ≥ 0, so the decision boundary is the line/plane  
`b0 + b1x1 + b2x2 = 0`  
   - With two features, this is a straight line separating the two classes.  
   Non-linear boundaries can be obtained by adding polynomial features.  
   - The threshold can be changed (e.g. 0.3) to trade precision against recall.  

```text
     x2 |  o  o      /  x  x
        |   o   o   /  x   x
        |  o  o    /  x  x        o = class 0, x = class 1
        |    o    /     x         / = decision boundary
        +---------------------- x1
```

4. Log-loss (binary cross-entropy) cost function:  
   MSE is not used because with the sigmoid it gives a non-convex cost with many  
   local minima. Instead logistic regression uses:  
`J = −(1/n) Σ [ y_i log(p_i) + (1 − y_i) log(1 − p_i) ]`  
   - If y = 1: cost = −log(p); small when p ≈ 1, very large when p ≈ 0.  
   - If y = 0: cost = −log(1 − p); small when p ≈ 0, very large when p ≈ 1.  
   - Heavily penalizes confident wrong predictions.  
   - It is convex, so gradient descent finds the global minimum.  
   The parameters are found by minimizing log-loss (equivalent to maximum likelihood  
   estimation) using gradient descent.  

Example: Predicting whether a student passes (1) or fails (0) from hours studied.  
If z = −4 + 1.5 × hours, then for 4 hours: z = 2, p = 0.88 → predicted "pass".  

Advantages: Simple, fast, gives probabilities, coefficients are interpretable.  
Limitations: Assumes a linear decision boundary; sensitive to outliers and  
multicollinearity.  
Applications: Spam detection, disease prediction, credit default, churn prediction.  

#### Q3. Discuss Ridge, Lasso and Elastic Net regularization. Explain how each controls overfitting and when each should be preferred. — 10 Marks

**Ans:**

Overfitting happens when a model learns noise in the training data; in linear models  
this often shows up as very large coefficient values. Regularization adds a penalty  
on the coefficients to the cost function so that the model stays simple.  
`Regularized cost = Loss (MSE) + λ × Penalty`  
λ (lambda / alpha) controls the strength: λ = 0 → ordinary regression; very large λ  
→ coefficients pushed towards zero (underfitting).  

1. Ridge regression (L2 regularization)  
   Cost = MSE + λ Σ bj²  
   - Penalizes the square of the coefficients.  
   - Shrinks all coefficients towards zero, but none become exactly zero.  
   - Reduces variance; handles multicollinearity well by sharing weight among  
   correlated features.  
   - Prefer when: most features are useful and many are correlated.  

2. Lasso regression (L1 regularization)  
   Cost = MSE + λ Σ |bj|  
   - Penalizes the absolute value of the coefficients.  
   - Can make some coefficients exactly zero ⇒ performs automatic feature selection.  
   - Produces a sparse, easy-to-interpret model.  
   - With correlated features, it tends to pick one and ignore the others.  
   - Prefer when: there are many features but only a few are believed to be  
   important.  

3. Elastic Net  
   Cost = MSE + λ1 Σ |bj| + λ2 Σ bj²  
   (in scikit-learn: alpha and l1\_ratio mix the two penalties)  
   - Combines L1 and L2 penalties.  
   - Performs feature selection like Lasso and handles correlated groups of features  
   like Ridge.  
   - Prefer when: number of features is large (even larger than samples) and features  
   are correlated.  

Geometric view (two coefficients b1, b2):  
   Ridge constraint region is a circle; Lasso constraint region is a diamond. The  
   error contours usually touch the diamond at a corner, where one coefficient is  
   zero — that is why Lasso gives sparse solutions.  

```text
        b2                         b2
        |   .--.                   |    /\
        |  (    )  Ridge           |   /  \  Lasso
     ---+--(----)----- b1       ---+--<    >---- b1
        |   '--'                   |   \  /
        |                          |    \/
```

Comparison:  

| Basis               | Ridge (L2)      | Lasso (L1)        | Elastic Net         |
|---------------------|-----------------|-------------------|---------------------|
| Penalty             | Σ b²            | Σ \|b\|             | Σ \|b\| + Σ b²        |
| Zero coefficients   | No              | Yes               | Yes                 |
| Feature selection   | No              | Yes               | Yes                 |
| Correlated features | Handles well    | Picks one         | Handles well        |
| Use case            | Many useful,    | Few important     | Many correlated     |
|                     | correlated feat.| features          | features            |

Choosing λ: done with cross-validation (e.g. RidgeCV, LassoCV). Features must be  
scaled before regularization because the penalty depends on coefficient size.  

Conclusion: All three methods reduce overfitting by penalizing large weights; Ridge  
shrinks, Lasso shrinks and selects, and Elastic Net balances both.  

#### Q4. Compare the one-vs-rest and softmax approaches for multi-class classification and justify which is suitable for a problem with many mutually exclusive classes. — 10 Marks

**Ans:**

Multi-class classification means assigning one of K (>2) classes to each input, e.g.  
classifying a handwritten digit as 0–9.  

1. One-vs-rest (OvR)  
   - Trains K separate binary classifiers; classifier k separates class k from all  
   other classes.  
   - Prediction: run all K classifiers and select the class with the highest score.  
   - Each classifier is trained independently; probabilities from different  
   classifiers do not necessarily add up to 1.  

```text
     Input --> [Clf 1: A vs rest] --> 0.6
           --> [Clf 2: B vs rest] --> 0.3     --> choose max --> Class A
           --> [Clf 3: C vs rest] --> 0.4
```

2. Softmax (multinomial logistic regression)  
   - One single model computes a score z\_k for every class and converts the scores  
   into probabilities using the softmax function:  
`P(class k) = e^(z_k) / Σ_j e^(z_j)`  
   - All probabilities lie between 0 and 1 and add up to exactly 1.  
   - Trained with categorical cross-entropy loss: J = −Σ y\_k log(p\_k).  
   - Prediction: the class with the highest probability.  

```text
     Input --> [Linear scores z1, z2, z3] --> [Softmax] --> 0.62, 0.23, 0.15 --> Class A
```

Comparison:  

| Basis                  | One-vs-rest                        | Softmax                             |
|------------------------|------------------------------------|-------------------------------------|
| Number of models       | K binary models                    | One model                           |
| Training               | Independent for each class         | Joint, all classes together         |
| Probabilities          | Not normalized, may not sum to 1   | Sum to 1 (true distribution)        |
| Class relationship     | Ignores competition between classes| Classes compete directly            |
| Class imbalance        | Each model sees "1 vs many"        | No artificial imbalance             |
| Training cost          | Grows with K; can be parallelized  | Single optimization                 |
| Multi-label support    | Yes (one input, many labels)       | No (exactly one class)              |
| Base classifier        | Any binary model (SVM, LR)         | Logistic regression / neural nets   |

Which is suitable for many mutually exclusive classes?  
Softmax is more suitable, because:  
1. Mutually exclusive means each input belongs to exactly one class; softmax models  
   this directly since probabilities sum to 1.  
2. It produces well-calibrated, comparable probabilities, useful for confidence  
   scores and decision-making.  
3. One model is trained instead of K models, which is efficient when K is large  
   (e.g. 1000 image categories).  
4. It avoids the severe imbalance OvR faces when one class is compared against  
   hundreds of others.  
This is why softmax is the standard output layer in neural networks for image and  
text classification.  

OvR is preferred when the classes are not mutually exclusive (multi-label problems,  
e.g. a movie can be both "comedy" and "romance") or when the base algorithm is  
inherently binary, like SVM.  

Conclusion: For many mutually exclusive classes, softmax is the better choice; OvR  
is simpler and suits multi-label tasks or binary-only classifiers.  

## Module 3 — Model evaluation

### Short-answer questions

#### Q1. Why is a dataset split into training, validation and test sets? — 2 Marks

**Ans:** To measure how well the model works on unseen data.  
 - Training set (≈70%): used to learn the model parameters.  
 - Validation set (≈15%): used to tune hyperparameters and choose between models.  
 - Test set (≈15%): used only once at the end to give an unbiased estimate of final  
   performance.  
Evaluating on training data alone would hide overfitting.  

#### Q2. Define precision and recall. — 2 Marks

**Ans:**

Precision = TP / (TP + FP): out of all items predicted positive, how many are  
actually positive. ("How correct are my positive predictions?")  
Recall (sensitivity) = TP / (TP + FN): out of all actual positives, how many the  
model found. ("How many positives did I catch?")  

#### Q3. What is the F1 score? — 2 Marks

**Ans:** The F1 score is the harmonic mean of precision and recall:  
`F1 = 2 × (Precision × Recall) / (Precision + Recall)`  
It ranges from 0 to 1 and is high only when both precision and recall are high. It is  
useful for imbalanced datasets.  

#### Q4. Define R-squared. — 2 Marks

**Ans:** R-squared (coefficient of determination) measures the proportion of variance in  
the target variable explained by the regression model:  
`R² = 1 − (SS_res / SS_tot) = 1 − Σ(y − ŷ)² / Σ(y − ȳ)²`  
R² = 1 means perfect fit; R² = 0 means the model is no better than predicting the  
mean.  

#### Q5. What is overfitting? — 2 Marks

**Ans:** Overfitting occurs when a model learns the training data too closely, including  
its noise, so it performs very well on training data but poorly on new data.  
Sign: low training error, high test error (high variance).  
Remedies: more data, regularization, simpler model, cross-validation, pruning.  

#### Q6. What is underfitting? — 2 Marks

**Ans:** Underfitting occurs when a model is too simple to capture the underlying pattern  
of the data, so it performs poorly on both training and test data.  
Sign: high training error and high test error (high bias).  
Remedies: more complex model, more/better features, less regularization.  

#### Q7. Explain k-fold cross-validation with an example. — 5 Marks

**Ans:**

k-fold cross-validation is a technique to evaluate a model more reliably than a  
single train/test split.  
Steps:  
1. Shuffle the data and divide it into k equal parts (folds).  
2. For i = 1 to k: train the model on k−1 folds and test it on the i-th fold.  
3. Record the score for each fold.  
4. Final score = average of the k scores (the standard deviation shows stability).  

Example (k = 5, 1000 records → 5 folds of 200):  

```text
  Iteration 1: [Test][Train][Train][Train][Train]  → 82%
  Iteration 2: [Train][Test][Train][Train][Train]  → 85%
  Iteration 3: [Train][Train][Test][Train][Train]  → 80%
  Iteration 4: [Train][Train][Train][Test][Train]  → 84%
  Iteration 5: [Train][Train][Train][Train][Test]  → 84%
  Average accuracy = 83%
```

Every record is used for testing exactly once and for training k−1 times.  
Stratified k-fold keeps the class ratio the same in every fold (used for imbalanced  
classification). Common values: k = 5 or 10.  

#### Q8. Differentiate between MSE, RMSE and MAE. — 5 Marks

**Ans:**

MSE  = (1/n) Σ (y − ŷ)²  
RMSE = √MSE  
MAE  = (1/n) Σ |y − ŷ|  

| Basis                 | MSE                    | RMSE                    | MAE                      |
|-----------------------|------------------------|-------------------------|--------------------------|
| Formula               | Mean of squared errors | Square root of MSE      | Mean of absolute errors  |
| Unit                  | Square of target unit  | Same as target          | Same as target           |
| Effect of large error | Heavily penalized      | Heavily penalized       | Penalized linearly       |
| Outlier sensitivity   | High                   | High                    | Low (robust)             |
| Interpretability      | Hard (squared units)   | Easy                    | Easiest                  |
| Differentiability     | Smooth, used as loss   | Smooth                  | Not differentiable at 0  |

Example: errors 2, 2, 8 → MAE = 4, MSE = 24, RMSE ≈ 4.9 (RMSE is pulled up by the  
large error 8).  

#### Q9. Explain the confusion matrix with a suitable example. — 5 Marks

**Ans:**

A confusion matrix is a table that summarizes the predictions of a classification  
model by comparing predicted classes with actual classes.  

   Predicted Positive   Predicted Negative  
   Actual Positive            TP                   FN  
   Actual Negative            FP                   TN  

 - TP (True Positive): actual positive, predicted positive.  
 - TN (True Negative): actual negative, predicted negative.  
 - FP (False Positive, Type I error): actual negative, predicted positive.  
 - FN (False Negative, Type II error): actual positive, predicted negative.  

Example: A spam filter tested on 100 e-mails (30 spam, 70 not spam):  
   Pred. Spam   Pred. Not spam  
   Actual Spam              25             5  
   Actual Not spam          10            60  
TP = 25, FN = 5, FP = 10, TN = 60  
Accuracy  = (25 + 60)/100 = 85%  
Precision = 25/(25 + 10) = 71.4%  
Recall    = 25/(25 + 5)  = 83.3%  
The confusion matrix shows the type of errors made, which accuracy alone hides.  

### Long-answer questions

#### Q1. Describe the classification metrics accuracy, precision, recall, F1 score and ROC-AUC. Explain why accuracy can be misleading for an imbalanced dataset. — 10 Marks

**Ans:**

All these metrics are derived from the confusion matrix:  
   Predicted +    Predicted −  
   Actual +                TP             FN  
   Actual −                FP             TN  

1. Accuracy = (TP + TN) / (TP + TN + FP + FN)  
   Fraction of all predictions that are correct. Good when classes are balanced.  

2. Precision = TP / (TP + FP)  
   Of all predicted positives, how many are truly positive. Important when false  
   positives are costly, e.g. spam filter (a genuine mail should not go to spam).  

3. Recall (Sensitivity, TPR) = TP / (TP + FN)  
   Of all actual positives, how many were detected. Important when false negatives  
   are costly, e.g. cancer detection, fraud detection.  

4. F1 score = 2PR / (P + R)  
   Harmonic mean of precision and recall; balances both. Useful for imbalanced data.  
   Precision and recall have a trade-off: lowering the threshold increases recall  
   but reduces precision.  

5. ROC curve and AUC  
   - ROC (Receiver Operating Characteristic) curve plots True Positive Rate (recall)  
`against False Positive Rate, FPR = FP / (FP + TN), for all thresholds.`  
   - AUC (Area Under the Curve) summarizes the curve into one number between 0 and 1.  
`AUC = 1: perfect, AUC = 0.5: random guessing.`  
   - AUC is threshold-independent and measures how well the model ranks positives  
   above negatives.  

```text
     TPR 1 |      ____------
           |   _-´      .´
           |  /      .´        upper curve = good model
           | /    .´  random (AUC = 0.5)
           |/  .´
         0 +----------------- FPR
           0                1
```

Why accuracy is misleading for imbalanced data:  
Suppose 1000 bank transactions contain only 10 frauds (1%). A useless model that  
always predicts "not fraud" gives:  
   TP = 0, FN = 10, FP = 0, TN = 990  
   Accuracy = 990/1000 = 99%  — looks excellent  
   Recall   = 0/10 = 0%       — it catches no fraud at all  
Accuracy is dominated by the majority class, so it hides the failure on the minority  
class, which is usually the class we care about. For imbalanced data we should use  
precision, recall, F1 score, ROC-AUC or Precision–Recall AUC instead.  

Conclusion: The right metric depends on the cost of errors — precision for costly  
false alarms, recall for costly misses, F1 for balance and AUC for ranking quality.  

#### Q2. Explain the bias-variance trade-off with a neat labelled diagram. Relate it to overfitting and underfitting. — 10 Marks

**Ans:**

The prediction error of a model on new data can be decomposed as:  
`Expected error = Bias² + Variance + Irreducible error (noise)`  

Bias: Error due to wrong or overly simple assumptions in the model. A high-bias model  
misses the true pattern. Example: fitting a straight line to curved data.  

Variance: Error due to the model being too sensitive to the training data. A  
high-variance model changes a lot when trained on a different sample and fits noise.  
Example: a very deep decision tree.  

Irreducible error: Noise in the data that no model can remove.  

The trade-off: As model complexity increases, bias decreases but variance increases.  
We cannot reduce both indefinitely; the goal is the complexity at which total error  
is minimum.  

```text
   Error
     |\                                        /  Variance
     | \  Bias²                              /
     |  \                                 /
     |   \         Total error         /
     |    \      \_______________/   /
     |     \         * optimum    /
     |      \___               /
     |          \_____    ___/
     |                \_/
     +-------------------------------------------> Model complexity
       Underfitting      Optimal       Overfitting
       (high bias,                     (low bias,
        low variance)                   high variance)
```

Dartboard analogy:  
 - Low bias, low variance: shots grouped at the centre (ideal).  
 - High bias, low variance: shots grouped but away from the centre.  
 - Low bias, high variance: shots scattered around the centre.  
 - High bias, high variance: scattered and away from the centre.  

Relation to underfitting and overfitting:  

| Basis           | Underfitting (high bias)       | Overfitting (high variance)          |
|-----------------|--------------------------------|--------------------------------------|
| Model           | Too simple                     | Too complex                          |
| Training error  | High                           | Very low                             |
| Test error      | High                           | High                                 |
| Example         | Linear model on curved data    | Degree-15 polynomial, deep tree      |
| Remedies        | More features, complex model,  | More data, regularization, pruning,  |
|                 | less regularization            | dropout, simpler model, ensembles    |

Example: Fitting house prices:  
 - Degree-1 polynomial → misses the curve (underfit).  
 - Degree-3 polynomial → follows the trend (good fit).  
 - Degree-15 polynomial → passes through every point but wiggles wildly (overfit).  

Conclusion: A good model balances bias and variance; techniques such as  
cross-validation, regularization and ensembles help find this balance.  

#### Q3. Describe the procedure of k-fold cross-validation with a diagram and compare it with a simple train/test split. — 10 Marks

**Ans:**

Cross-validation estimates how well a model generalizes to unseen data. In k-fold  
cross-validation every observation is used for both training and testing.  

Procedure:  
1. Shuffle the dataset randomly.  
2. Split it into k equal-sized folds.  
3. For each fold i (i = 1 … k):  
   a) Use fold i as the validation (test) set.  
   b) Use the remaining k−1 folds as the training set.  
   c) Train the model and record its score on fold i.  
4. Report the mean (and standard deviation) of the k scores.  
5. After choosing the best model/hyperparameters, retrain it on the full training data.  

Diagram (k = 5):  

```text
           Fold 1   Fold 2   Fold 3   Fold 4   Fold 5      Score
   Iter 1 [ TEST ] [Train ] [Train ] [Train ] [Train ]  →  s1
   Iter 2 [Train ] [ TEST ] [Train ] [Train ] [Train ]  →  s2
   Iter 3 [Train ] [Train ] [ TEST ] [Train ] [Train ]  →  s3
   Iter 4 [Train ] [Train ] [Train ] [ TEST ] [Train ]  →  s4
   Iter 5 [Train ] [Train ] [Train ] [Train ] [ TEST ]  →  s5
                                    Final score = (s1+s2+s3+s4+s5)/5
```

Variants:  
 - Stratified k-fold: keeps the class proportions the same in every fold.  
 - Leave-One-Out (LOOCV): k = n; each sample is a test set once (very costly).  
 - Time-series split: training always uses past data, testing uses future data.  
 - Repeated k-fold: repeat k-fold several times with different shuffles.  

Simple train/test split (hold-out method):  
The data is divided once, e.g. 80% train and 20% test; the model is trained once and  
evaluated once.  

Comparison:  

| Basis                 | Train/test split                  | k-fold cross-validation              |
|-----------------------|-----------------------------------|--------------------------------------|
| Number of trainings   | 1                                 | k                                    |
| Data usage            | Test data never used for training | Every point used for train and test  |
| Reliability           | Depends on the random split; high | More stable; average of k scores     |
|                       | variance in estimate              |                                      |
| Computation           | Fast                              | k times slower                       |
| Small datasets        | Wastes data                       | Makes best use of data               |
| Error spread info     | No                                | Yes (standard deviation of scores)   |
| Best for              | Very large datasets, quick checks | Small/medium datasets, model tuning  |

Conclusion: k-fold cross-validation gives a more reliable and less biased estimate of  
model performance, at a higher computational cost; a hold-out split is enough for  
very large datasets.  

#### Q4. Discuss the regression metrics MSE, RMSE, MAE and R-squared, and justify which metric is suitable when large errors must be penalized heavily. — 10 Marks

**Ans:**

Regression metrics measure the difference between actual values y and predicted  
values ŷ.  

1. Mean Squared Error (MSE)  
   MSE = (1/n) Σ (y\_i − ŷ\_i)²  
   - Squares each error, so large errors grow much faster than small ones.  
   - Unit is the square of the target unit (e.g. rupees²), hard to interpret.  
   - Smooth and differentiable, so it is commonly used as a training loss.  
   - Sensitive to outliers.  

2. Root Mean Squared Error (RMSE)  
   RMSE = √[(1/n) Σ (y\_i − ŷ\_i)²]  
   - Square root of MSE; has the same unit as the target, so it is interpretable.  
   - Still penalizes large errors heavily because errors are squared before averaging.  

3. Mean Absolute Error (MAE)  
   MAE = (1/n) Σ |y\_i − ŷ\_i|  
   - Average absolute difference; same unit as the target.  
   - Every error contributes in proportion to its size (linear penalty).  
   - Robust to outliers.  

4. R-squared (R²)  
   R² = 1 − Σ(y\_i − ŷ\_i)² / Σ(y\_i − ȳ)²  
   - Proportion of variance in y explained by the model; usually between 0 and 1.  
   - Unit-free, so it allows comparison across problems.  
   - R² always increases when features are added, so Adjusted R² is used:  
`Adjusted R² = 1 − (1 − R²)(n − 1)/(n − p − 1)`  
   - Does not tell the size of the error in real units.  

Illustration: Two models with errors  
   Model A: 3, 3, 3, 3   → MAE = 3,   RMSE = 3  
   Model B: 0, 0, 0, 12  → MAE = 3,   RMSE = 6  
Both have the same MAE, but RMSE shows that Model B makes one very large error.  

Comparison:  

| Metric | Unit          | Penalty on large errors | Outlier sensitivity | Interpretability      |
|--------|---------------|-------------------------|---------------------|-----------------------|
| MSE    | target²       | Very high (squared)     | High                | Low                   |
| RMSE   | target        | High                    | High                | Good                  |
| MAE    | target        | Linear                  | Low                 | Very good             |
| R²     | none (0–1)    | Indirect (uses squares) | Moderate            | Good for comparison   |

Which metric when large errors must be penalized heavily?  
RMSE (or MSE) is suitable. Because errors are squared, an error of 10 counts 100  
times as much as an error of 1, so a model that makes occasional big mistakes gets a  
much worse score. RMSE is preferred over MSE for reporting because it is in the same  
unit as the target. Example: in electricity demand forecasting, a large  
under-prediction can cause a blackout, so RMSE is the right metric.  
MAE is suitable when all errors matter equally or when the data has outliers that  
should not dominate the score.  

Conclusion: Use RMSE/MSE to punish big errors, MAE for robust average error, and R²  
to judge how much variation the model explains.  

## Module 4 — Tree-based methods

### Short-answer questions

#### Q1. Define a decision tree. — 2 Marks

**Ans:** A decision tree is a supervised learning algorithm that represents decisions as a  
tree-like structure. Each internal node tests a feature, each branch represents an  
outcome of the test, and each leaf node gives a class label (classification) or a  
value (regression). It splits data recursively into purer subsets.  

#### Q2. What is Gini impurity? — 2 Marks

**Ans:** Gini impurity measures how often a randomly chosen sample from a node would be  
misclassified if labelled according to the class distribution of that node:  
`Gini = 1 − Σ p_i²`  
Gini = 0 means the node is pure (one class). For two classes the maximum is 0.5.  
It is used by the CART algorithm to choose splits.  

#### Q3. Define entropy and information gain. — 2 Marks

**Ans:**

Entropy measures the impurity or uncertainty of a node: Entropy = −Σ p\_i log2(p\_i).  
It is 0 for a pure node and 1 for a 50-50 two-class node.  
Information gain is the reduction in entropy after a split:  
`IG = Entropy(parent) − Σ (n_child / n) × Entropy(child)`  
The feature with the highest information gain is chosen for splitting (ID3 algorithm).  

#### Q4. What is bagging? — 2 Marks

**Ans:** Bagging (Bootstrap Aggregating) is an ensemble method that trains many models on  
different bootstrap samples (random samples with replacement) of the training data  
and combines their predictions — majority voting for classification, averaging for  
regression. It reduces variance. Example: Random Forest.  

#### Q5. What is boosting? — 2 Marks

**Ans:** Boosting is an ensemble method that trains weak learners sequentially, where  
each new model focuses on correcting the errors of the previous models. The final  
model is a weighted combination of all learners. It mainly reduces bias.  
Examples: AdaBoost, Gradient Boosting, XGBoost, LightGBM.  

#### Q6. Differentiate between Gini impurity and entropy as splitting criteria. — 5 Marks

**Ans:**

Gini = 1 − Σ p\_i²            Entropy = −Σ p\_i log2(p\_i)  

| Basis                | Gini impurity                       | Entropy                               |
|----------------------|-------------------------------------|---------------------------------------|
| Formula              | 1 − Σ p\_i²                          | −Σ p\_i log2 p\_i                       |
| Range (2 classes)    | 0 to 0.5                            | 0 to 1                                |
| Computation          | Faster (no logarithm)               | Slower (uses logarithm)               |
| Used in              | CART (scikit-learn default)         | ID3, C4.5 (via information gain)      |
| Behaviour            | Tends to isolate the most frequent  | Tends to produce more balanced trees  |
|                      | class                               |                                       |

Example: a node with 8 "Yes" and 2 "No" (p = 0.8, 0.2):  
Gini = 1 − (0.64 + 0.04) = 0.32;  Entropy = −(0.8 log2 0.8 + 0.2 log2 0.2) ≈ 0.72.  
In practice both give very similar trees.  

#### Q7. Explain feature randomness in random forests and why it improves performance. — 5 Marks

**Ans:**

In a random forest, each tree is trained on a bootstrap sample, and in addition, at  
every split only a random subset of features is considered (not all features).  
Typical subset size: √(total features) for classification, total/3 for regression  
(the max\_features parameter).  

Why it improves performance:  
1. Decorrelates the trees – If one feature is very strong, every tree in plain  
   bagging would split on it first, and all trees would look alike. Random feature  
   selection forces trees to use different features, so they become different.  
2. Averaging uncorrelated trees reduces variance much more than averaging similar  
   trees, so the forest generalizes better.  
3. Lets weaker but useful features contribute to predictions.  
4. Speeds up training because fewer features are evaluated at each split.  
Example: In loan prediction, "income" may dominate; feature randomness makes some  
trees split on "credit history" or "age" instead, giving a more robust ensemble.  

#### Q8. Differentiate between bagging and boosting. — 5 Marks

**Ans:**

| Basis               | Bagging                                | Boosting                                |
|---------------------|----------------------------------------|-----------------------------------------|
| Training            | Models trained in parallel,            | Models trained sequentially, each       |
|                     | independently                          | depends on the previous one             |
| Data sampling       | Bootstrap samples (with replacement)   | Re-weights samples / fits residuals,    |
|                     |                                        | focus on misclassified points           |
| Model weights       | Equal vote for all models              | Better models get higher weight         |
| Main goal           | Reduce variance                        | Reduce bias (and variance)              |
| Base learners       | Strong, deep trees                     | Weak learners (shallow trees, stumps)   |
| Overfitting         | Less prone                             | Can overfit noisy data if not tuned     |
| Speed               | Parallelizable, faster                 | Sequential, slower                      |
| Examples            | Random Forest, Bagged trees            | AdaBoost, Gradient Boosting, XGBoost    |

### Long-answer questions

#### Q1. Explain how a decision tree is constructed using information gain. Illustrate with a suitable example and a neat diagram. — 10 Marks

**Ans:**

A decision tree is built top-down by recursively choosing the feature that best  
separates the classes. The ID3 algorithm uses information gain as the criterion.  

Key formulas:  
Entropy(S) = −Σ p\_i log2(p\_i)  
IG(S, A)   = Entropy(S) − Σ\_v (|S\_v| / |S|) × Entropy(S\_v)  

Algorithm (ID3):  
1. Compute the entropy of the whole dataset (root node).  
2. For each feature, compute the information gain of splitting on it.  
3. Select the feature with the highest information gain as the node.  
4. Create a branch for each value of that feature and divide the data.  
5. Repeat steps 1–4 recursively on each subset.  
6. Stop when a node is pure, no features remain, or a stopping criterion (max depth,  
   min samples) is met; the leaf takes the majority class.  

Example: "Play Tennis" dataset (14 days: 9 Yes, 5 No).  
Entropy(S) = −(9/14)log2(9/14) − (5/14)log2(5/14) ≈ 0.940  

Feature "Outlook":  
Sunny    (5 days: 2 Yes, 3 No) → entropy ≈ 0.971  
Overcast (4 days: 4 Yes, 0 No) → entropy = 0  
Rain     (5 days: 3 Yes, 2 No) → entropy ≈ 0.971  
Weighted entropy = (5/14)(0.971) + (4/14)(0) + (5/14)(0.971) ≈ 0.694  
IG(Outlook) = 0.940 − 0.694 = 0.246  

Computing the same for the other features:  
IG(Humidity) ≈ 0.151, IG(Wind) ≈ 0.048, IG(Temperature) ≈ 0.029  
Outlook has the highest gain, so it becomes the root. The process repeats inside the  
Sunny branch (best feature: Humidity) and the Rain branch (best feature: Wind).  

Resulting tree:  

```text
                       [Outlook]
              /            |            \
          Sunny        Overcast          Rain
            |              |               |
       [Humidity]        (Yes)          [Wind]
        /      \                       /      \
     High    Normal                 Strong    Weak
      |         |                      |        |
    (No)      (Yes)                  (No)     (Yes)
```

Avoiding overfitting: limit max depth, set minimum samples per leaf, or prune the  
tree (pre-pruning / post-pruning).  

Advantages: easy to understand and visualize, handles numerical and categorical data,  
needs little pre-processing (no scaling).  
Limitations: overfits easily, unstable (small data changes give a different tree),  
biased towards features with many values.  

Conclusion: A decision tree is built by repeatedly splitting on the feature with the  
maximum information gain until the leaves are pure or a stopping rule is met.  

#### Q2. Describe the working of the random forest algorithm. Discuss its advantages, limitations and applications. — 10 Marks

**Ans:**

Random forest is an ensemble learning algorithm that builds many decision trees and  
combines their predictions. It is based on bagging plus random feature selection.  

Working:  
1. From a training set of n samples, create B bootstrap samples (each of size n,  
   drawn randomly with replacement).  
2. For each bootstrap sample, grow a decision tree:  
   - At every node, select a random subset of m features (m ≈ √p for classification).  
   - Choose the best split only among these m features.  
   - Grow the tree deep, usually without pruning.  
3. Prediction for a new sample:  
   - Classification: each tree votes; the majority class wins.  
   - Regression: average of all tree predictions.  
4. Out-of-bag (OOB) evaluation: about one-third of the samples are not in a given  
   bootstrap sample; they are used to estimate the error without a separate test set.  

```text
                        Training data
            ____________/     |      \___________
           /                  |                  \
     Bootstrap 1         Bootstrap 2   ...  Bootstrap B
          |                   |                  |
       Tree 1              Tree 2      ...     Tree B
     (random features)  (random features)  (random features)
          |                   |                  |
       Class A             Class B     ...     Class A
           \__________________|__________________/
                              |
                  Majority vote / Average
                              |
                     Final prediction: Class A
```

Important hyperparameters: n\_estimators (number of trees), max\_features, max\_depth,  
min\_samples\_leaf, bootstrap.  

Advantages:  
1. High accuracy; usually much better than a single decision tree.  
2. Reduces overfitting through averaging of many decorrelated trees.  
3. Handles large datasets with many features, both numerical and categorical.  
4. Robust to outliers and noise; no feature scaling needed.  
5. Gives feature importance scores.  
6. OOB error gives built-in validation.  
7. Trees can be trained in parallel.  

Limitations:  
1. Less interpretable than a single tree ("black box").  
2. Large memory and slower prediction with many trees.  
3. Not good at extrapolation in regression (cannot predict beyond training range).  
4. Can be biased towards features with many categories.  
5. On very high-dimensional sparse data (like text), linear models may do better.  

Applications:  
 - Banking: credit scoring, loan default and fraud detection.  
 - Healthcare: disease prediction, patient risk analysis.  
 - E-commerce: customer churn prediction, product recommendation.  
 - Remote sensing: land cover classification from satellite images.  
 - Stock market behaviour analysis.  

Conclusion: Random forest combines bagging and random feature selection to give an  
accurate, robust and easy-to-use model; it is one of the most widely used  
algorithms for tabular data.  

#### Q3. Explain AdaBoost and Gradient Boosting. Compare them and discuss where XGBoost and LightGBM are commonly used. — 10 Marks

**Ans:**

Boosting combines many weak learners (models slightly better than random guessing,  
usually shallow trees) sequentially so that each one corrects the mistakes of the  
previous ones.  

1. AdaBoost (Adaptive Boosting)  
   Working:  
   1. Assign equal weights to all training samples (w = 1/n).  
   2. Train a weak learner (often a decision stump — a one-split tree).  
   3. Compute its weighted error ε, and its importance α = ½ ln((1 − ε)/ε).  
   4. Increase the weights of misclassified samples and decrease the weights of  
   correctly classified ones, so the next learner focuses on hard samples.  
   5. Repeat for M rounds.  
   6. Final prediction: weighted vote  F(x) = sign(Σ α\_m h\_m(x)).  

   Round 1: stump → misclassified points get bigger weights  
   Round 2: new stump focuses on those points → re-weight  
   Round 3: ...  
   Final  : α1·h1 + α2·h2 + α3·h3 + ...  

2. Gradient Boosting  
   Working:  
   1. Start with a simple initial prediction F0 (e.g. mean of y).  
   2. Compute the residuals (negative gradients of the loss), r = y − F(x) for MSE.  
   3. Fit a small regression tree to these residuals.  
   4. Update the model: F\_m(x) = F\_(m−1)(x) + η × h\_m(x), where η is the learning rate.  
   5. Repeat for M trees.  
   It is "gradient" boosting because each tree moves the model in the direction that  
   reduces the loss most — gradient descent in function space. Any differentiable  
   loss can be used (MSE, log-loss, etc.).  

Comparison:  

| Basis               | AdaBoost                             | Gradient Boosting                      |
|---------------------|--------------------------------------|----------------------------------------|
| How errors are used | Re-weights misclassified samples     | Fits new trees to residuals/gradients  |
| Loss function       | Exponential loss                     | Any differentiable loss                |
| Base learner        | Usually decision stumps              | Shallow trees (depth 3–8)              |
| Learner weight      | α based on its accuracy              | Learning rate η (shrinkage)            |
| Outliers / noise    | Very sensitive                       | Less sensitive (with robust loss)      |
| Flexibility         | Mainly classification                | Classification, regression, ranking    |

XGBoost (Extreme Gradient Boosting):  
 - Optimized gradient boosting with L1/L2 regularization, second-order gradients,  
   handling of missing values, tree pruning and parallel processing.  
 - Commonly used in: Kaggle competitions, credit scoring, fraud detection, sales  
   forecasting, click-through-rate prediction.  

LightGBM (Light Gradient Boosting Machine, Microsoft):  
 - Uses histogram-based splitting and leaf-wise tree growth, plus GOSS and EFB, so it  
   is very fast and memory-efficient; supports categorical features directly.  
 - Commonly used for very large datasets: ad click prediction, recommendation and  
   ranking systems, real-time risk scoring.  

Conclusion: AdaBoost focuses on hard examples by re-weighting them, Gradient Boosting  
fits each new tree to the remaining errors; XGBoost and LightGBM are fast,  
regularized implementations of gradient boosting used widely in industry for  
structured (tabular) data.  

#### Q4. Discuss how feature importance is obtained from tree-based models and explain its use in interpreting a model. — 10 Marks

**Ans:**

Feature importance tells how much each input feature contributes to the predictions  
of a model. Tree-based models give it naturally.  

Methods:  
1. Impurity-based importance (Mean Decrease in Impurity, MDI)  
   - Each time a feature is used to split a node, the impurity (Gini/entropy/MSE)  
   decreases.  
   - Importance of feature f = Σ over all nodes splitting on f of  
   (samples at node / total samples) × impurity decrease  
   - In random forests and boosting, this is averaged over all trees and normalized  
   so that importances sum to 1.  
   - Available as feature\_importances\_ in scikit-learn.  
   - Drawback: biased towards high-cardinality / continuous features and computed on  
   training data.  

2. Permutation importance (Mean Decrease in Accuracy)  
   - Measure model score on validation data.  
   - Randomly shuffle one feature's values and measure the score again.  
   - Importance = drop in score. A large drop means the model relies on that feature.  
   - Model-agnostic and less biased, but slower.  

3. Split count (frequency) importance  
   - Number of times a feature is used for splitting (used in XGBoost as "weight").  
   - XGBoost also offers "gain" (average improvement) and "cover".  

4. SHAP values (advanced)  
   - Based on game theory; gives the contribution of each feature to each individual  
   prediction, positive or negative. TreeSHAP computes it efficiently for trees.  

Example – Loan approval model (random forest):  

```text
   Credit score     ████████████████  0.42
   Annual income    ██████████        0.26
   Debt ratio       ██████            0.15
   Employment years ████              0.10
   Age              ██                0.05
   Gender           ▏                 0.02
```

Uses in interpreting a model:  
1. Understanding the model: shows which factors drive predictions, making a "black  
   box" model more understandable to business users.  
2. Feature selection: features with near-zero importance can be removed, giving a  
   simpler and faster model.  
3. Debugging and detecting data leakage: if an unexpected feature (e.g. "loan ID" or  
   a post-event field) is very important, something is wrong.  
4. Fairness checks: shows whether sensitive attributes (gender, religion) influence  
   decisions.  
5. Domain validation and trust: experts can check that important features make  
   sense.  
6. Business insight: e.g. "credit score matters most", guiding policy.  

Cautions: Importance shows association, not causation; correlated features share  
(split) importance; impurity-based importance can be misleading, so permutation  
importance or SHAP are recommended for final interpretation.  

Conclusion: Tree-based models provide feature importance through impurity decrease,  
split counts or permutation tests, which helps explain, simplify, debug and trust the  
model.  

## Module 5 — Support Vector Machines and instance-based methods

### Short-answer questions

#### Q1. Define a support vector. — 2 Marks

**Ans:** Support vectors are the training data points that lie closest to the decision  
boundary (hyperplane) in an SVM. They lie on the margin boundaries and decide the  
position and orientation of the hyperplane; removing other points does not change  
the boundary, but removing a support vector does.  

#### Q2. What is a margin in SVM? — 2 Marks

**Ans:** The margin is the distance between the separating hyperplane and the nearest  
data points (support vectors) of either class. For hyperplane w·x + b = 0 the margin  
width is 2/||w||. SVM chooses the hyperplane with the maximum margin, which gives  
better generalization.  

#### Q3. What is the kernel trick? — 2 Marks

**Ans:** The kernel trick lets an SVM learn a non-linear boundary by implicitly mapping  
data into a higher-dimensional space where it becomes linearly separable, without  
computing the mapping explicitly. A kernel function K(x, y) = φ(x)·φ(y) gives the dot  
product in that space directly. Examples: polynomial, RBF kernels.  

#### Q4. What is the k-Nearest Neighbors algorithm? — 2 Marks

**Ans:** kNN is a simple, non-parametric, instance-based (lazy) supervised algorithm.  
To classify a new point, it finds the k closest training points using a distance  
measure and assigns the majority class among them (or the average value for  
regression). It does no training; all work is done at prediction time.  

#### Q5. Name two distance metrics used in kNN. — 2 Marks

**Ans:**

1. Euclidean distance: d = √Σ (x\_i − y\_i)²  (straight-line distance)  
2. Manhattan distance: d = Σ |x\_i − y\_i|    (city-block distance)  
Others: Minkowski, cosine, Hamming (for categorical data).  

#### Q6. Differentiate between hard-margin and soft-margin SVM. — 5 Marks

**Ans:**

| Basis                 | Hard-margin SVM                       | Soft-margin SVM                          |
|-----------------------|---------------------------------------|------------------------------------------|
| Misclassification     | Not allowed; all points must be on    | Allowed; some points may be inside the   |
|                       | the correct side outside the margin   | margin or misclassified                  |
| Data requirement      | Data must be perfectly linearly       | Works with overlapping / noisy data      |
|                       | separable                             |                                          |
| Slack variables       | None                                  | Slack ξ\_i measure violations             |
| Objective             | Minimize ½\|\|w\|\|²                      | Minimize ½\|\|w\|\|² + C Σ ξ\_i               |
| Outliers              | Very sensitive; one outlier can ruin  | Robust                                   |
|                       | the boundary                          |                                          |
| Parameter             | —                                     | C controls the trade-off: large C → fewer|
|                       |                                       | errors, narrow margin; small C → wider   |
|                       |                                       | margin, more errors allowed              |
| Practical use         | Rare                                  | Standard (used in practice)              |

#### Q7. Explain how the value of k affects the performance of kNN. — 5 Marks

**Ans:**

k is the number of neighbours used to make a prediction.  
 - Small k (e.g. k = 1):  
   - Decision boundary is very irregular and follows noise.  
   - Low bias, high variance → overfitting; sensitive to outliers.  
 - Large k (e.g. k = 50):  
   - Boundary becomes very smooth; local patterns are ignored.  
   - High bias, low variance → underfitting; majority class may dominate.  
 - Moderate k: balances bias and variance.  

Choosing k:  
 - Use cross-validation: try k = 1, 3, 5, … and pick the k with the lowest validation  
   error (plot error vs k — the "elbow").  
 - Use an odd k for binary classification to avoid ties.  
 - A rule of thumb is k ≈ √n.  
Example: In a dataset with a few mislabelled points, k = 1 copies the wrong label,  
whereas k = 7 outvotes the noisy neighbour.  

#### Q8. Differentiate between Euclidean and Manhattan distance with an example. — 5 Marks

**Ans:**

Euclidean: d = √[(x1 − x2)² + (y1 − y2)²]  — straight-line ("as the crow flies").  
Manhattan: d = |x1 − x2| + |y1 − y2|        — distance along grid lines ("city block").  

Example: P(1, 2) and Q(4, 6)  
Euclidean = √[(4 − 1)² + (6 − 2)²] = √(9 + 16) = 5  
Manhattan = |4 − 1| + |6 − 2| = 3 + 4 = 7  

| Basis              | Euclidean                         | Manhattan                         |
|--------------------|-----------------------------------|-----------------------------------|
| Path               | Shortest straight line            | Sum of horizontal + vertical moves|
| Minkowski p        | p = 2 (L2 norm)                   | p = 1 (L1 norm)                   |
| Outlier effect     | Large differences dominate        | Less affected by one large diff.  |
| High dimensions    | Less effective                    | Often works better                |
| Use case           | Continuous, low-dimensional data  | Grid-like paths, high-dim. data   |

### Long-answer questions

#### Q1. Explain the principle of margin maximization in Support Vector Machines with a neat labelled diagram. — 10 Marks

**Ans:**

A Support Vector Machine (SVM) is a supervised algorithm for classification (and  
regression) that finds the best hyperplane to separate two classes.  

Hyperplane: In n dimensions, a hyperplane is defined as w·x + b = 0, where w is the  
weight vector (normal to the plane) and b is the bias. Points with w·x + b > 0 belong  
to one class and < 0 to the other.  

Problem: Many hyperplanes can separate the data. Which one is best?  
SVM answer: Choose the hyperplane with the maximum margin — the largest distance to  
the nearest points of both classes.  

Diagram:  

```text
        x2
        |    o     o
        |  o    o        Class −1 (o)
        |     o    (o) ←── support vector
        |  - - - - - - - - - - - -   w·x + b = −1  (margin boundary)
        |   ------------------------   w·x + b =  0  (optimal hyperplane)
        |  - - - - - - - - - - - -   w·x + b = +1  (margin boundary)
        |        (x) ←── support vector
        |      x     x     x        Class +1 (x)
        |   x     x     x
        +------------------------------------ x1
              |<-- margin = 2/||w|| -->|
```

Mathematics:  
 - The two margin boundaries are w·x + b = +1 and w·x + b = −1.  
 - The distance between them (margin) = 2/||w||.  
 - Maximizing 2/||w|| is the same as minimizing ½||w||².  
 - Optimization problem (hard margin):  
   minimize   ½ ||w||²  
   subject to y\_i (w·x\_i + b) ≥ 1  for all i  
   This is a convex quadratic programming problem with a unique solution, solved  
   using Lagrange multipliers. Only points with non-zero multipliers are the support  
   vectors.  
 - Soft margin (for non-separable data): minimize ½||w||² + C Σ ξ\_i, where slack ξ\_i  
   allows some violations and C controls the penalty.  

Why maximize the margin?  
1. A wide margin means the boundary is far from both classes, so small changes or  
   noise in new data are less likely to cause misclassification — better  
   generalization.  
2. Statistical learning theory shows a larger margin gives a lower bound on  
   generalization error.  
3. The solution depends only on support vectors, making the model compact.  

Advantages: effective in high-dimensional spaces, memory-efficient, works well with  
clear margins, flexible through kernels.  
Limitations: slow on very large datasets, sensitive to the choice of C and kernel,  
needs feature scaling, does not give probabilities directly.  

Conclusion: SVM selects the separating hyperplane that maximizes the margin between  
the classes; the boundary is determined only by the support vectors.  

#### Q2. Describe the kernel trick and explain the linear, polynomial and RBF kernels. Discuss when each kernel is suitable. — 10 Marks

**Ans:**

Need: Many datasets are not linearly separable in their original space. For example,  
points of class A form a circle inside points of class B — no straight line can  
separate them.  

Idea: Map the data to a higher-dimensional feature space using a function φ(x) where  
the classes become linearly separable.  
Example: points on a line x: class B at x = −2, 2 and class A at x = 0. Mapping  
φ(x) = (x, x²) lifts them into 2D, where a horizontal line separates them.  

```text
   Original 1D (not separable)        After mapping φ(x) = (x, x²)
                                          x²|  B           B
     B     A     B                          |- - - - - - - - -  ← linear boundary
   --*-----*-----*-- x                      |        A
    −2     0     2                          +------------------- x
```

Kernel trick: The SVM optimization only needs dot products between data points.  
A kernel function computes the dot product in the high-dimensional space directly  
from the original vectors:  
`K(x, y) = φ(x) · φ(y)`  
So we never compute φ(x) explicitly, saving huge computation (the space can even be  
infinite-dimensional).  

1. Linear kernel  
   K(x, y) = x · y  
   - No mapping; gives a straight-line (hyperplane) boundary.  
   - Fast, few parameters (only C).  
   - Suitable when: data is linearly separable, number of features is very large  
   (e.g. text classification with thousands of words), or the dataset is huge.  

2. Polynomial kernel  
   K(x, y) = (γ x · y + r)^d  
   - d = degree, r = constant term.  
   - Creates curved boundaries using feature interactions up to degree d.  
   - Suitable when: interactions between features matter, e.g. image processing,  
   natural language tasks where combinations of features are meaningful.  
   - High degrees can overfit and are numerically unstable.  

3. RBF (Radial Basis Function / Gaussian) kernel  
   K(x, y) = exp(−γ ||x − y||²)  
   - Similarity decreases with distance; maps data into an infinite-dimensional  
   space.  
   - γ controls the influence of each point: large γ → very wiggly boundary  
   (overfitting); small γ → smooth boundary (underfitting).  
   - Can model very complex boundaries.  
   - Suitable when: there is no prior knowledge about the data, the relationship is  
   non-linear, and the number of features is small/medium compared with samples.  
   It is the default kernel in most libraries.  

Comparison:  

| Kernel     | Formula                 | Boundary     | Parameters  | Best suited for                    |
|------------|-------------------------|--------------|-------------|------------------------------------|
| Linear     | x·y                     | Straight     | C           | Linearly separable, text, many     |
|            |                         |              |             | features                           |
| Polynomial | (γx·y + r)^d            | Curved       | C, d, γ, r  | Feature interactions, images       |
| RBF        | exp(−γ\|\|x − y\|\|²)       | Very flexible| C, γ        | General non-linear data (default)  |

Choosing the kernel: start with linear (fast baseline); if performance is poor, try  
RBF; tune C and γ using grid search with cross-validation.  

Conclusion: The kernel trick lets SVMs learn non-linear boundaries efficiently;  
linear, polynomial and RBF kernels are chosen depending on data separability,  
dimensionality and size.  

#### Q3. Explain the working of the kNN algorithm with a suitable example. Discuss its advantages, limitations and the method of choosing k. — 10 Marks

**Ans:**

k-Nearest Neighbors (kNN) is a supervised, non-parametric, instance-based algorithm.  
It is called a lazy learner because it does not build a model during training; it  
simply stores the training data and does the work during prediction.  

Working:  
1. Choose the number of neighbours k and a distance metric (e.g. Euclidean).  
2. Scale the features (important since distance depends on scale).  
3. For a new point, compute its distance to every training point.  
4. Sort the distances and select the k nearest points.  
5. Classification: assign the majority class among the k neighbours (optionally  
   weight votes by 1/distance). Regression: take the average of their values.  

Example: Classify a fruit with weight = 150 g and sweetness = 7 as Apple or Orange.  

| Fruit  | Weight | Sweetness | Distance to (150, 7) |
|--------|--------|-----------|----------------------|
| Apple  | 140    | 8         | √(100 + 1)  ≈ 10.0   |
| Apple  | 155    | 6         | √(25 + 1)   ≈ 5.1    |
| Orange | 170    | 5         | √(400 + 4)  ≈ 20.1   |
| Orange | 160    | 6         | √(100 + 1)  ≈ 10.0   |
| Apple  | 145    | 7         | √(25 + 0)   = 5.0    |

With k = 3, the nearest are distances 5.0 (Apple), 5.1 (Apple), 10.0 (Apple/Orange  
tie, take either) → majority = Apple. The fruit is classified as Apple.  

```text
     Sweetness
        |     A        O = Orange, A = Apple, ? = new point
        |  A    ?  A         circle = k nearest neighbours
        |      A     O
        |          O    O
        +--------------------- Weight
```

Advantages:  
1. Simple to understand and implement.  
2. No training phase; new data can be added easily.  
3. Naturally handles multi-class problems.  
4. Non-parametric: makes no assumption about data distribution; can learn complex  
   boundaries.  
5. Works for both classification and regression.  

Limitations:  
1. Slow prediction for large datasets (distance to every point must be computed).  
2. High memory use (stores all training data).  
3. Sensitive to feature scaling and irrelevant features.  
4. Suffers from the curse of dimensionality — distances become less meaningful in  
   high dimensions.  
5. Sensitive to noisy data and imbalanced classes.  

Choosing k:  
 - Small k → overfitting (noisy boundary); large k → underfitting (too smooth).  
 - Use cross-validation: evaluate validation error for k = 1, 3, 5, … 25 and choose  
   the k with minimum error.  
 - Choose odd k for binary classification to avoid ties.  
 - Rule of thumb: k ≈ √n (n = number of training samples).  
 - Weighted kNN reduces sensitivity to k by giving closer neighbours more influence.  

Applications: recommendation systems, handwriting recognition, medical diagnosis,  
pattern recognition, filling missing values (KNN imputation).  

Conclusion: kNN classifies a point by the majority of its k closest neighbours; it is  
simple and flexible, but k and feature scaling must be chosen carefully.  

#### Q4. Compare SVM and kNN for a classification problem and justify which is suitable for a large, high-dimensional dataset. — 10 Marks

**Ans:**

SVM: Finds a maximum-margin hyperplane between classes (with kernels for non-linear  
boundaries). It is an eager learner — builds a model during training.  
kNN: Stores the training data and classifies a new point by the majority vote of its  
k nearest neighbours. It is a lazy learner — no model built during training.  

Comparison:  

| Basis                    | SVM                                      | kNN                                     |
|--------------------------|------------------------------------------|-----------------------------------------|
| Type                     | Eager, parametric model (hyperplane)     | Lazy, instance-based                    |
| Training time            | High (quadratic optimization)            | Almost zero (just store data)           |
| Prediction time          | Fast — depends only on support vectors   | Slow — distance to all training points  |
| Memory                   | Stores only support vectors              | Stores the entire dataset               |
| High dimensions          | Works well (margin-based, kernels)       | Poor — curse of dimensionality          |
| Decision boundary        | Global, maximum margin                   | Local, can be very irregular            |
| Noise / outliers         | Robust with soft margin (C)              | Sensitive, especially for small k       |
| Hyperparameters          | C, kernel, γ                             | k, distance metric                      |
| Feature scaling          | Required                                 | Required                                |
| Interpretability         | Moderate (support vectors, weights)      | Easy (look at neighbours)               |
| Probabilities            | Not direct (needs calibration)           | Fraction of neighbour votes             |
| Adding new data          | Needs retraining                         | Simply add points                       |

Which is suitable for a large, high-dimensional dataset?  
SVM (especially linear SVM) is more suitable, for these reasons:  
1. Curse of dimensionality: In high dimensions all points become almost equally far  
   from each other, so "nearest" neighbours are not truly near; kNN accuracy drops.  
   SVM relies on margins, not local distance, and is known to work well in  
   high-dimensional spaces (e.g. text with thousands of features).  
2. Prediction speed: kNN must compute distances to all n training points for every  
   prediction — O(n·d) per query — which is very slow when n and d are large. SVM  
   predicts using only the hyperplane (w·x + b) or support vectors.  
3. Memory: kNN keeps the whole dataset in memory; SVM keeps only the model.  
4. Generalization: maximum-margin training gives good generalization with less  
   overfitting to noise.  

Practical note: For a very large number of samples, kernel SVM training becomes slow  
(it scales between O(n²) and O(n³)). In that case a linear SVM (e.g. LinearSVC, SGD  
with hinge loss) is used, which trains quickly even on millions of samples with  
thousands of features. kNN is better only for small, low-dimensional datasets where  
local patterns matter, or when the data changes very often.  

Example: Classifying news articles (100,000 documents, 50,000 word features) — a  
linear SVM gives high accuracy with fast prediction, while kNN would be slow and  
inaccurate.  

Conclusion: For large, high-dimensional data, a (linear) SVM is the better choice  
because it is accurate in high dimensions, memory-efficient and fast at prediction;  
kNN suits small, low-dimensional problems.  

## Module 6 — Unsupervised learning

### Short-answer questions

#### Q1. Define clustering. — 2 Marks

**Ans:** Clustering is an unsupervised learning technique that groups unlabelled data  
points so that points in the same group (cluster) are more similar to each other than  
to points in other groups. Similarity is usually measured by distance.  
Example: grouping customers by buying behaviour. Algorithms: k-means, hierarchical,  
DBSCAN.  

#### Q2. What is a centroid in k-means clustering? — 2 Marks

**Ans:** A centroid is the centre of a cluster, computed as the mean of all data points  
assigned to that cluster. In k-means, each point is assigned to the nearest centroid,  
and centroids are recomputed repeatedly until they stop changing.  

#### Q3. What is a dendrogram? — 2 Marks

**Ans:** A dendrogram is a tree-like diagram that shows the sequence of merges (or splits)  
in hierarchical clustering. The height at which two clusters join shows the distance  
between them. Cutting the dendrogram at a chosen height gives the desired number of  
clusters.  

#### Q4. What is dimensionality reduction? — 2 Marks

**Ans:** Dimensionality reduction is the process of reducing the number of input features  
while keeping as much important information as possible. It reduces computation,  
removes noise and redundancy, avoids the curse of dimensionality and helps  
visualization.  
Examples: PCA, t-SNE, LDA.  

#### Q5. Define an anomaly (outlier). — 2 Marks

**Ans:** An anomaly (outlier) is a data point that differs significantly from the majority  
of the data and does not follow the expected pattern. It may indicate an error, noise  
or an important rare event.  
Example: a sudden ₹5 lakh transaction on a card that normally spends ₹2,000 (possible  
fraud).  

#### Q6. Differentiate between k-means and hierarchical clustering. — 5 Marks

**Ans:**

| Basis                  | k-means                                 | Hierarchical clustering                   |
|------------------------|-----------------------------------------|-------------------------------------------|
| Number of clusters     | Must specify k in advance               | Not needed; chosen by cutting dendrogram  |
| Approach               | Partitional, iterative refinement       | Builds a hierarchy (agglomerative/divisive)|
| Output                 | Flat set of k clusters                  | Dendrogram (tree of clusters)             |
| Complexity             | O(n·k·t) – fast, scalable               | O(n²) or more – slow for large data       |
| Result                 | Depends on initial centroids; may vary  | Deterministic (same result every time)    |
| Cluster shape          | Spherical, similar size                 | Depends on linkage; more flexible         |
| Reassignment           | Points can move between clusters        | Merges are final, cannot be undone        |
| Best for               | Large datasets                          | Small datasets, understanding hierarchy   |

#### Q7. Explain the elbow method for choosing the number of clusters. — 5 Marks

**Ans:**

The elbow method helps choose the number of clusters k in k-means.  
Steps:  
1. Run k-means for different values of k (e.g. 1 to 10).  
2. For each k, compute WCSS (Within-Cluster Sum of Squares, also called inertia):  
`WCSS = Σ over clusters Σ over points ||x − centroid||²`  
3. Plot WCSS against k.  
4. WCSS always decreases as k increases. Initially the drop is sharp, then it becomes  
   slow. The point where the curve bends like an elbow is chosen as the optimal k.  

```text
  WCSS
    |*
    | *
    |  *
    |   *  ← elbow (k = 3)
    |      *  *  *  *  *
    +------------------------ k
      1  2  3  4  5  6  7
```

Beyond the elbow, adding clusters gives little improvement. Limitation: the elbow is  
not always clear; then the silhouette score can be used instead.  

#### Q8. Differentiate between PCA and t-SNE. — 5 Marks

**Ans:**

| Basis               | PCA                                     | t-SNE                                    |
|---------------------|-----------------------------------------|------------------------------------------|
| Full form           | Principal Component Analysis            | t-distributed Stochastic Neighbour       |
|                     |                                         | Embedding                                |
| Type                | Linear                                  | Non-linear                               |
| Preserves           | Global structure, maximum variance      | Local structure (neighbourhoods)         |
| Output              | Principal components (interpretable)    | 2D/3D embedding (not interpretable)      |
| Determinism         | Same result every time                  | Random; varies between runs              |
| Speed               | Fast, scalable                          | Slow on large datasets                   |
| New data            | Can transform new points                | Cannot directly transform new points     |
| Main use            | Pre-processing, compression, noise      | Visualization of high-dimensional data   |
|                     | reduction                               | clusters                                 |
| Parameters          | Number of components                    | Perplexity, learning rate                |

### Long-answer questions

#### Q1. Describe the steps of the k-means clustering algorithm with a suitable example. Discuss its limitations. — 10 Marks

**Ans:**

k-means is a partition-based unsupervised algorithm that divides n data points into k  
clusters, where each point belongs to the cluster with the nearest centroid. Its goal  
is to minimize the within-cluster sum of squares (WCSS):  
`J = Σ_{j=1..k} Σ_{x ∈ Cj} ||x − μj||²`  

Steps:  
1. Choose the number of clusters k.  
2. Initialize k centroids randomly (or using k-means++ for better starting points).  
3. Assignment step: assign each data point to the nearest centroid (usually  
   Euclidean distance).  
4. Update step: recompute each centroid as the mean of the points assigned to it.  
5. Repeat steps 3 and 4 until the centroids do not change (convergence) or the  
   maximum number of iterations is reached.  

```text
   Start → [Choose k] → [Init centroids] → [Assign points] → [Update centroids]
                                               ↑                   |
                                               +--- not converged -+
                                                       | converged
                                                       v
                                                 Final clusters
```

Example: 1D data: {2, 4, 10, 12, 3, 20, 30, 11, 25}, k = 2.  
Initial centroids: C1 = 2, C2 = 4  
Iteration 1: Cluster 1 = {2, 3}; Cluster 2 = {4, 10, 12, 20, 30, 11, 25}  
`New C1 = 2.5, C2 = 16`  
Iteration 2: Cluster 1 = {2, 3, 4} (4 is closer to 2.5 than to 16), and  
`Cluster 2 = {10, 11, 12, 20, 25, 30}; C1 = 3, C2 = 18`  
Iteration 3: Cluster 1 = {2, 3, 4, 10} (10 is 7 from 3 and 8 from 18),  
`Cluster 2 = {11, 12, 20, 25, 30}; C1 = 4.75, C2 = 19.6`  
Iteration 4: Cluster 1 = {2, 3, 4, 10, 11, 12}; Cluster 2 = {20, 25, 30};  
`C1 = 7, C2 = 25`  
Iteration 5: assignments do not change → converged.  
Final clusters: {2, 3, 4, 10, 11, 12} and {20, 25, 30}.  

Real-world example: A shopping mall groups customers by annual income and spending  
score into 5 segments (high income–high spending, low income–low spending, etc.) for  
targeted marketing.  

Choosing k: elbow method, silhouette score, or domain knowledge.  

Limitations:  
1. k must be specified in advance.  
2. Sensitive to initial centroids — may converge to a local minimum (use k-means++  
   and multiple runs, n\_init).  
3. Assumes spherical, similarly sized clusters; fails on elongated or irregular  
   shapes (e.g. moons, rings).  
4. Sensitive to outliers, since the mean is pulled by extreme values.  
5. Requires feature scaling, as it uses distance.  
6. Works only with numerical data (mean is undefined for categories — use k-modes).  
7. Struggles with clusters of different densities.  

Advantages: simple, fast, scales to large datasets, easy to interpret.  

Conclusion: k-means repeatedly assigns points to the nearest centroid and updates  
centroids until stable; it is efficient but needs k in advance and works best for  
compact, spherical clusters.  

#### Q2. Explain agglomerative hierarchical clustering with a neat dendrogram and describe the different linkage methods. — 10 Marks

**Ans:**

Hierarchical clustering builds a hierarchy of clusters. It has two types:  
 - Agglomerative (bottom-up): start with each point as its own cluster and merge.  
 - Divisive (top-down): start with one cluster and split.  
Agglomerative is the most common.  

Algorithm (agglomerative):  
1. Treat each of the n data points as a separate cluster.  
2. Compute the distance (proximity) matrix between all clusters.  
3. Merge the two closest clusters into one.  
4. Update the distance matrix using a linkage method.  
5. Repeat steps 3–4 until only one cluster remains.  
6. Draw the dendrogram and cut it at a suitable height to get the final clusters.  

Example: Five points A, B, C, D, E.  
 - A and B are closest → merge (A, B) at height 1.  
 - D and E merge at height 2.  
 - C joins (D, E) at height 3.  
 - (A, B) and (C, D, E) merge at height 6.  

Dendrogram:  

```text
  Height
    6 |          ______________________
      |         |                      |
    3 |         |               _______|_____
      |         |              |             |
    2 |         |              |          ___|___
    1 |      ___|___           |         |       |
      |     |       |          |         |       |
    0 +-----A-------B----------C---------D-------E-----
          - - - - - - - - - - - - - - - - - - - - - -  ← cut at height 4 → 2 clusters:
                                                          {A, B} and {C, D, E}
```

The longest vertical gap not crossed by any horizontal line suggests the best place  
to cut.  

Linkage methods (how distance between two clusters is measured):  
1. Single linkage (minimum):  
   d(A, B) = min distance between any point in A and any point in B.  
   - Can find elongated, non-spherical clusters.  
   - Suffers from the "chaining effect" (long thin clusters); sensitive to noise.  
2. Complete linkage (maximum):  
   d(A, B) = max distance between any point in A and any point in B.  
   - Produces compact clusters of similar diameter.  
   - Sensitive to outliers.  
3. Average linkage (UPGMA):  
   d(A, B) = average of all pairwise distances between points of A and B.  
   - Compromise between single and complete linkage.  
4. Centroid linkage:  
   d(A, B) = distance between the centroids of A and B.  
5. Ward's linkage:  
   Merges the pair of clusters that gives the minimum increase in total  
   within-cluster variance.  
   - Produces compact, equal-sized clusters; similar to k-means objective.  
   - Most commonly used default.  

```text
     Single         Complete         Average
   A ●──────● B   A ●─────────● B   A ●──┬──● B
    (nearest)      (farthest)         (mean of all pairs)
```

Advantages: no need to specify the number of clusters in advance, dendrogram gives a  
visual summary, deterministic results, works with any distance measure.  
Limitations: O(n²) memory and O(n²)–O(n³) time, not suitable for large datasets;  
merges cannot be undone; sensitive to noise depending on linkage.  
Applications: gene expression analysis, document taxonomy, customer hierarchy,  
species classification (phylogenetic trees).  

Conclusion: Agglomerative clustering repeatedly merges the closest clusters, records  
the process in a dendrogram, and the linkage method decides how "closest" is  
measured.  

#### Q3. Explain the DBSCAN algorithm, including core points, border points and noise. Compare it with k-means for clusters of arbitrary shape. — 10 Marks

**Ans:**

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is a  
density-based clustering algorithm. It defines clusters as dense regions of points  
separated by regions of low density, and marks isolated points as noise.  

Parameters:  
 - eps (ε): radius of the neighbourhood around a point.  
 - minPts: minimum number of points required inside the ε-neighbourhood (including  
   the point itself) to form a dense region.  

Types of points:  
1. Core point: has at least minPts points within distance ε.  
2. Border point: has fewer than minPts points within ε, but lies within ε of a core  
   point.  
3. Noise (outlier) point: neither a core point nor a border point.  

```text
         . . .                      ○ = core point
       . ○ ○ ○ .                    ● = border point
       ● ○ ○ ○ ●        ✕           ✕ = noise
         . ○ ○ .
             ●
```

Concepts:  
 - Directly density-reachable: q is within ε of a core point p.  
 - Density-reachable: there is a chain of core points from p to q.  
 - Density-connected: two points both reachable from a common core point.  
A cluster = a maximal set of density-connected points.  

Algorithm:  
1. Pick an unvisited point p and find all points within ε.  
2. If p has ≥ minPts neighbours, it is a core point: start a new cluster and add all  
   its neighbours.  
3. For every neighbour that is also a core point, add its neighbours too (expand the  
   cluster recursively).  
4. If p is not a core point and not reachable from one, mark it as noise (it may  
   later become a border point of another cluster).  
5. Repeat until all points are visited.  

Choosing parameters: minPts ≥ dimensions + 1 (commonly 4–5 for 2D); eps from the  
"k-distance graph" elbow.  

Comparison with k-means for arbitrary-shaped clusters:  
Consider two half-moon shapes or a ring around a central blob:  
 - k-means assigns points to the nearest centroid, so it cuts the moons in a straight  
   line and splits rings incorrectly, because it assumes spherical clusters.  
 - DBSCAN follows the dense regions and correctly identifies each moon and the ring.  

   k-means result               DBSCAN result  
   (( AAAA|BBBB ))              (( AAAAAAAAA ))  
   ( AAAA|BBBB )                ( BBBBBBBBB )  
   wrong split                  correct shapes  

| Basis                  | k-means                              | DBSCAN                                 |
|------------------------|--------------------------------------|----------------------------------------|
| Basis of clustering    | Distance to centroids                | Density of points                      |
| Number of clusters     | Must give k                          | Found automatically                    |
| Cluster shape          | Spherical / convex only              | Arbitrary shapes                       |
| Outliers               | Assigned to some cluster; distort    | Explicitly labelled as noise           |
|                        | centroids                            |                                        |
| Parameters             | k                                    | eps, minPts                            |
| Varying density        | Struggles                            | Also struggles (single eps)            |
| Scalability            | Very fast                            | Moderate (fast with spatial index)     |
| Result                 | Depends on initialization            | Deterministic for core points          |

Advantages of DBSCAN: finds arbitrary shapes, robust to noise, no need for k.  
Limitations: hard to choose eps, fails with clusters of very different densities,  
struggles in high dimensions.  
Applications: geographic/GPS data clustering, anomaly detection, image segmentation.  

Conclusion: DBSCAN groups dense regions and labels sparse points as noise, so it is  
far better than k-means for clusters of arbitrary shape and data containing outliers.  

#### Q4. Explain Principal Component Analysis (PCA) and discuss its role in dimensionality reduction, along with its advantages and limitations. — 10 Marks

**Ans:**

Principal Component Analysis (PCA) is an unsupervised linear technique that  
transforms the original correlated features into a new set of uncorrelated features  
called principal components (PCs), ordered so that the first few capture most of the  
variance in the data.  

Idea: Find new axes (directions) along which the data varies the most.  
 - PC1 = direction of maximum variance.  
 - PC2 = direction of next-highest variance, perpendicular (orthogonal) to PC1.  
 - and so on.  

```text
      x2 |          .  . PC1
         |       . .  ./
         |     .  . /.
         |   . .  /  .        PC1 captures the long spread,
         |  .  / .            PC2 (⊥ to PC1) captures the small spread
         |   / . PC2
         +------------------ x1
```

Steps of PCA:  
1. Standardize the data (mean 0, variance 1), because PCA is affected by scale.  
2. Compute the covariance matrix of the features.  
3. Compute the eigenvectors and eigenvalues of the covariance matrix.  
   - Eigenvectors = directions of principal components.  
   - Eigenvalues = amount of variance along each direction.  
4. Sort the eigenvectors by decreasing eigenvalue.  
5. Choose the top k components, e.g. those explaining 90–95% of total variance  
   (explained variance ratio = λ\_i / Σλ), or use a scree plot.  
6. Project the data onto these k components:  Z = X · W\_k.  

Role in dimensionality reduction:  
 - Reduces many correlated features to a few components, e.g. 100 features → 10 PCs  
   keeping 95% of the information.  
 - Removes redundancy (multicollinearity) between features.  
 - Reduces noise, since low-variance components often contain noise.  
 - Speeds up training of ML models and reduces overfitting.  
 - Enables visualization of high-dimensional data in 2D/3D.  
 - Used for compression (e.g. images — "eigenfaces" in face recognition).  

Example: A dataset of students with features Maths, Physics and Chemistry marks,  
which are highly correlated. PCA may find that PC1 ("overall science ability")  
explains 85% of the variance, so the three features can be replaced by one.  

Advantages:  
1. Removes correlated features and reduces dimensionality.  
2. Improves algorithm speed and can reduce overfitting.  
3. Reduces noise.  
4. Helps visualization.  
5. Unsupervised — needs no labels; deterministic and fast.  

Limitations:  
1. Principal components are combinations of original features, so they are hard to  
   interpret.  
2. Captures only linear relationships; fails on non-linear structure (use kernel PCA  
   or t-SNE).  
3. Sensitive to feature scaling and to outliers.  
4. Some information is lost when components are dropped.  
5. Maximum variance does not always mean most useful for classification (PCA ignores  
   labels; LDA uses them).  

Conclusion: PCA reduces dimensionality by projecting data onto orthogonal directions  
of maximum variance; it is fast and effective for correlated numerical data but  
produces less interpretable features and handles only linear structure.  

#### Q5. Discuss the basic approaches to anomaly detection and their applications. — 10 Marks

**Ans:**

Anomaly detection is the task of identifying data points, events or observations that  
deviate significantly from normal behaviour.  

Types of anomalies:  
1. Point anomaly: a single unusual value (e.g. a ₹1 lakh transaction among ₹500 ones).  
2. Contextual anomaly: unusual in a specific context (e.g. 35°C is normal in summer  
   but abnormal in winter).  
3. Collective anomaly: a group of points that is unusual together (e.g. a sequence of  
   failed logins).  

Basic approaches:  

1. Statistical methods  
   - Assume normal data follows a distribution; points in low-probability regions are  
   anomalies.  
   - Z-score: z = (x − μ)/σ; |z| > 3 is an anomaly.  
   - IQR method: anomaly if x < Q1 − 1.5·IQR or x > Q3 + 1.5·IQR (box plot).  
   - Simple and fast, but assume a distribution and work best on low-dimensional  
   data.  

2. Distance-based methods  
   - Anomalies are far from their neighbours.  
   - kNN distance: a point whose distance to its k-th nearest neighbour is large is an  
   outlier.  

3. Density-based methods  
   - Anomalies lie in low-density regions.  
   - LOF (Local Outlier Factor): compares a point's local density with that of its  
   neighbours; LOF >> 1 means outlier.  
   - DBSCAN noise points are anomalies.  

4. Clustering-based methods  
   - Cluster the data (e.g. k-means); points far from every centroid or in very small  
   clusters are anomalies.  

5. Isolation-based methods  
   - Isolation Forest: builds random trees that split data randomly. Anomalies are few  
   and different, so they get isolated with fewer splits (short path length).  
   - Fast and works well in high dimensions.  

6. Model / boundary-based methods  
   - One-Class SVM: learns a boundary around normal data; points outside are  
   anomalies.  
   - Autoencoders (neural networks): trained to reconstruct normal data; a high  
   reconstruction error indicates an anomaly.  

7. Supervised and semi-supervised approaches  
   - Supervised: if labelled anomalies exist, train a classifier (with imbalance  
   handling).  
   - Semi-supervised: train only on normal data and flag anything that does not fit.  

```text
     Normal points  ● ● ● ● ●
                   ● ● ● ● ●            ✕   ← anomaly (far from dense region)
                    ● ● ● ●
```

Comparison summary:  

| Approach        | Example method      | Strength                    | Weakness                    |
|-----------------|---------------------|-----------------------------|-----------------------------|
| Statistical     | Z-score, IQR        | Simple, fast                | Assumes distribution        |
| Distance-based  | kNN distance        | No distribution assumption  | Slow on big data            |
| Density-based   | LOF, DBSCAN         | Local anomalies             | Parameter sensitive         |
| Isolation-based | Isolation Forest    | Fast, high dimensions       | Less interpretable          |
| Boundary-based  | One-Class SVM       | Flexible boundary           | Needs tuning, slow          |

Applications:  
1. Banking and finance: credit card fraud detection, money laundering.  
2. Cybersecurity: network intrusion detection, unusual login behaviour.  
3. Manufacturing / IoT: detecting machine faults from sensor readings (predictive  
   maintenance).  
4. Healthcare: abnormal ECG signals, unusual patient vitals.  
5. E-commerce: fake reviews, bot activity.  
6. Data cleaning: removing erroneous entries before training models.  

Challenges: anomalies are rare (imbalanced data), labels are often unavailable,  
normal behaviour changes over time, and false alarms are costly.  

Conclusion: Anomaly detection uses statistical, distance, density, isolation and  
model-based approaches to find rare, unusual patterns; it is vital in fraud  
detection, security and fault monitoring.  

## Module 7 — Probabilistic and generative models

### Short-answer questions

#### Q1. State Bayes' theorem. — 2 Marks

**Ans:** Bayes' theorem gives the probability of a hypothesis H given evidence E:  
`P(H | E) = [ P(E | H) × P(H) ] / P(E)`  
 - P(H | E): posterior probability  
 - P(E | H): likelihood  
 - P(H): prior probability  
 - P(E): evidence (marginal probability)  
It updates our belief about H after observing E.  

#### Q2. Why is the Naive Bayes classifier called "naive"? — 2 Marks

**Ans:** It is called "naive" because it makes the simplifying assumption that all  
features are conditionally independent of each other given the class label. In real  
data features are often correlated (e.g. the words "free" and "offer"), so this  
assumption is naive, yet the classifier still works well in practice.  

#### Q3. What is a Gaussian Mixture Model? — 2 Marks

**Ans:** A Gaussian Mixture Model (GMM) is a probabilistic model that assumes the data is  
generated from a mixture of several Gaussian (normal) distributions, each with its  
own mean, covariance and mixing weight:  
`p(x) = Σ_k π_k N(x | μ_k, Σ_k)`  
It is used for soft clustering, where each point has a probability of belonging to  
each cluster.  

#### Q4. Define a Hidden Markov Model. — 2 Marks

**Ans:** A Hidden Markov Model (HMM) is a statistical model of a sequence in which the  
system moves between hidden (unobservable) states according to the Markov property,  
and each hidden state produces an observable output with some probability. It is  
defined by states, observations, transition probabilities, emission probabilities  
and initial state probabilities.  

#### Q5. Differentiate between generative and discriminative models. — 5 Marks

**Ans:**

| Basis                 | Generative models                       | Discriminative models                    |
|-----------------------|-----------------------------------------|------------------------------------------|
| What they learn       | Joint probability P(X, Y) — how the     | Conditional probability P(Y \| X) or the  |
|                       | data of each class is generated         | decision boundary directly               |
| Prediction            | Uses Bayes' rule: P(Y\|X) ∝ P(X\|Y)P(Y)   | Directly predicts Y from X               |
| Can generate data     | Yes (can sample new X)                  | No                                       |
| Missing data          | Can handle it naturally                 | Difficult                                |
| Small datasets        | Work well (strong assumptions)          | Need more data                           |
| Accuracy (large data) | Usually lower                           | Usually higher                           |
| Examples              | Naive Bayes, GMM, HMM, GANs             | Logistic regression, SVM, decision trees,|
|                       |                                         | neural network classifiers               |

#### Q6. Differentiate between Gaussian Mixture Models and k-means clustering. — 5 Marks

**Ans:**

| Basis                 | k-means                                 | Gaussian Mixture Model                   |
|-----------------------|-----------------------------------------|------------------------------------------|
| Assignment            | Hard: each point belongs to one cluster | Soft: probability for each cluster       |
| Cluster shape         | Spherical, equal size                   | Elliptical, any size/orientation         |
|                       |                                         | (via covariance)                         |
| Parameters            | Centroids only                          | Means, covariances, mixing weights       |
| Algorithm             | Assign–update iterations                | Expectation-Maximization (EM)            |
| Model type            | Distance-based, non-probabilistic       | Probabilistic, generative                |
| Speed                 | Faster                                  | Slower                                   |
| Relation              | Special case of GMM with equal spherical| More general                             |
|                       | covariance and hard assignments         |                                          |

Example: For overlapping customer groups, GMM can say a customer is 70% in group A and  
30% in group B; k-means must assign them to only one.  

#### Q7. Explain the components of a Hidden Markov Model: states, observations, transition and emission probabilities. — 5 Marks

**Ans:**

An HMM is written λ = (A, B, π).  
1. Hidden states (S = {s1, …, sN}): the true conditions of the system that we cannot  
   see directly. Example: weather = {Rainy, Sunny}.  
2. Observations (O = {o1, …, oM}): the visible outputs produced by the hidden states.  
   Example: a person's activity = {Walk, Shop, Clean}.  
3. Transition probabilities (A): a\_ij = P(state j at t+1 | state i at t) — the chance  
   of moving from one hidden state to another. Example: P(Sunny → Rainy) = 0.4.  
4. Emission (observation) probabilities (B): b\_j(o) = P(observation o | state j) — the  
   chance that a state produces an observation. Example: P(Walk | Sunny) = 0.6.  
5. Initial state probabilities (π): π\_i = P(first state is i).  

```text
        0.7          0.6
       ┌──┐  0.3   ┌──┐
       │ Rainy ───→ Sunny │         hidden states (with transitions)
       └──┘ ←─── └──┘
          │   0.4    │
          ↓          ↓
     Walk/Shop/   Walk/Shop/        observations (with emission probabilities)
       Clean        Clean
```

### Long-answer questions

#### Q1. Explain the working of the Naive Bayes classifier with a suitable spam-classification example. Discuss its advantages and limitations. — 10 Marks

**Ans:**

Naive Bayes is a probabilistic supervised classifier based on Bayes' theorem with the  
assumption that features are conditionally independent given the class.  

Bayes' theorem:  
`P(C | X) = P(X | C) × P(C) / P(X)`  
For features X = (x1, x2, …, xn), with the naive independence assumption:  
   P(C | X) ∝ P(C) × P(x1 | C) × P(x2 | C) × … × P(xn | C)  
Prediction: choose the class with the highest posterior:  
`Ĉ = argmax_C  P(C) Π P(xi | C)`  
(P(X) is the same for all classes, so it is ignored.)  

Working (training and prediction):  
1. Compute the prior P(C) of each class from training data.  
2. Compute the likelihood P(xi | C) of each feature value for each class.  
3. For a new sample, multiply the prior and likelihoods for each class.  
4. Assign the class with the highest product (log probabilities are added in practice  
   to avoid very small numbers).  
5. Apply Laplace (add-one) smoothing so that unseen words do not give zero  
   probability:  
`P(word | C) = (count(word, C) + 1) / (total words in C + |V|)`  

Types:  
 - Multinomial NB: word counts (text classification).  
 - Bernoulli NB: binary features (word present/absent).  
 - Gaussian NB: continuous features assumed normally distributed.  

Spam-classification example:  
Training data: 100 e-mails, 40 spam and 60 not spam (ham).  
Priors: P(Spam) = 0.4, P(Ham) = 0.6  
Word likelihoods (after smoothing):  

| Word     | P(word \| Spam) | P(word \| Ham) |
|----------|----------------|---------------|
| "free"   | 0.30           | 0.02          |
| "offer"  | 0.20           | 0.05          |
| "meeting"| 0.01           | 0.15          |

New e-mail: "free offer"  
Spam score = 0.4 × 0.30 × 0.20 = 0.024  
Ham score  = 0.6 × 0.02 × 0.05 = 0.0006  
Normalized: P(Spam | e-mail) = 0.024 / (0.024 + 0.0006) ≈ 0.976  
→ The e-mail is classified as SPAM.  

```text
  E-mail text → [Tokenize words] → [Bag of words / counts] → [Compute P(Spam)·ΠP(w|Spam)
                                                              and P(Ham)·ΠP(w|Ham)]
                                                           → [Pick larger] → Spam / Ham
```

Advantages:  
1. Very simple, fast to train and predict.  
2. Works well with high-dimensional data like text.  
3. Needs relatively little training data.  
4. Handles multi-class problems naturally.  
5. Not much affected by irrelevant features.  
6. Gives probabilistic output.  

Limitations:  
1. Independence assumption is rarely true; correlated features are double-counted.  
2. Zero-frequency problem (needs smoothing).  
3. Probability estimates are poorly calibrated (often too close to 0 or 1), even when  
   classification is correct.  
4. Gaussian NB assumes normally distributed features.  
5. Usually less accurate than complex models on large datasets.  

Applications: spam filtering, sentiment analysis, news/document categorization,  
medical diagnosis, real-time prediction.  

Conclusion: Naive Bayes combines class priors with feature likelihoods using Bayes'  
theorem under an independence assumption; despite the "naive" assumption it is a  
fast and effective baseline, especially for text classification.  

#### Q2. Describe Gaussian Mixture Models and explain, conceptually, how the Expectation-Maximization approach is used to fit them. — 10 Marks

**Ans:**

A Gaussian Mixture Model (GMM) assumes that the data is generated by a mixture of K  
Gaussian distributions (components). Each component k has:  
 - mean μ\_k (centre of the cluster),  
 - covariance Σ\_k (shape, size and orientation),  
 - mixing weight π\_k (fraction of data from that component, Σ π\_k = 1).  

Probability density:  
`p(x) = Σ_{k=1..K} π_k · N(x | μ_k, Σ_k)`  

```text
      density
         |      /\           /\
         |     /  \    __   /  \        Three Gaussian components;
         |    /    \  /  \ /    \       their weighted sum is the mixture
         |___/      \/    X      \____
         +--------------------------------- x
              comp 1  comp 2  comp 3
```

Use: soft clustering and density estimation. Each point gets a probability  
(responsibility) of belonging to each cluster instead of a hard label.  

Problem: We do not know which component generated each point (hidden/latent  
variable), so we cannot directly compute the means and covariances. The  
Expectation-Maximization (EM) algorithm solves this.  

EM algorithm (conceptual):  
1. Initialization: choose K and initial values of μ\_k, Σ\_k and π\_k (randomly or from  
   k-means).  

2. E-step (Expectation): Using the current parameters, compute for each point the  
   responsibility — the probability that it came from each component:  
`γ_ik = π_k N(x_i | μ_k, Σ_k) / Σ_j π_j N(x_i | μ_j, Σ_j)`  
   ("Given the current clusters, how much does each point belong to each cluster?")  

3. M-step (Maximization): Re-estimate the parameters using the responsibilities as  
   weights:  
`N_k  = Σ_i γ_ik`  
`μ_k  = (1/N_k) Σ_i γ_ik x_i                   (weighted mean)`  
`Σ_k  = (1/N_k) Σ_i γ_ik (x_i − μ_k)(x_i − μ_k)ᵀ (weighted covariance)`  
`π_k  = N_k / n                                 (fraction of points)`  
   ("Given the soft assignments, what are the best cluster parameters?")  

4. Check convergence: compute the log-likelihood  
`log L = Σ_i log Σ_k π_k N(x_i | μ_k, Σ_k)`  
   Repeat E and M steps until the log-likelihood stops increasing.  

```text
        [Initialize μ, Σ, π]
                 |
                 v
        [E-step: compute responsibilities γ]  <-----+
                 |                                  |
                 v                                  |
        [M-step: update μ, Σ, π]                    |
                 |                                  |
                 v                                  |
        [Log-likelihood converged?] -- No ----------+
                 | Yes
                 v
           Final GMM
```

Properties of EM: each iteration never decreases the likelihood; it converges to a  
local maximum, so multiple initializations are used.  

Choosing K: Bayesian Information Criterion (BIC) or Akaike Information Criterion  
(AIC) — choose the K with the lowest value.  

Advantages: soft assignments, flexible elliptical clusters, provides a probability  
density (useful for anomaly detection).  
Limitations: need to choose K, sensitive to initialization, can converge to local  
optima, slower than k-means, assumes Gaussian-shaped clusters, covariance may  
become singular.  

Applications: speaker identification, image segmentation, anomaly detection,  
customer segmentation with overlapping groups, density estimation.  

Conclusion: A GMM models data as a weighted sum of Gaussians; EM fits it by  
alternating between estimating soft memberships (E-step) and updating the Gaussian  
parameters (M-step) until convergence.  

#### Q3. Give an overview of Hidden Markov Models with a neat labelled diagram and discuss their applications. — 10 Marks

**Ans:**

A Hidden Markov Model (HMM) is a probabilistic model for sequential data. The system  
passes through a sequence of hidden states that cannot be observed directly; at each  
time step the current hidden state emits an observable symbol.  

Assumptions:  
1. Markov property: the next state depends only on the current state:  
`P(q_t | q_(t−1), …, q_1) = P(q_t | q_(t−1))`  
2. Output independence: an observation depends only on the current hidden state.  

Components: λ = (A, B, π)  
 - N hidden states S = {s1, …, sN}  
 - M observation symbols V = {v1, …, vM}  
 - Transition matrix A: a\_ij = P(q\_(t+1) = s\_j | q\_t = s\_i)  
 - Emission matrix B: b\_j(k) = P(o\_t = v\_k | q\_t = s\_j)  
 - Initial distribution π: π\_i = P(q\_1 = s\_i)  

Example: Weather (hidden) and a friend's activity (observed).  
Hidden states: Rainy, Sunny. Observations: Walk, Shop, Clean.  
π = {Rainy: 0.6, Sunny: 0.4}  
A: Rainy→Rainy 0.7, Rainy→Sunny 0.3, Sunny→Rainy 0.4, Sunny→Sunny 0.6  
B: Rainy: Walk 0.1, Shop 0.4, Clean 0.5;  Sunny: Walk 0.6, Shop 0.3, Clean 0.1  

Diagram:  

```text
                    0.7                         0.6
                  ┌─────┐                     ┌─────┐
                  │     ▼        0.3          │     ▼
     start ──→ ( Rainy ) ───────────────────→ ( Sunny )
       π           ▲    ←─────────────────────     │
                   │             0.4               │
       emission    │ 0.1/0.4/0.5        0.6/0.3/0.1│ emission
                   ▼                               ▼
           [Walk | Shop | Clean]         [Walk | Shop | Clean]
                 (observed)                     (observed)
```

Time-unrolled view:  

```text
   Hidden:     q1 ──→ q2 ──→ q3 ──→ q4        (Rainy/Sunny — not seen)
                │      │      │      │
   Observed:   o1     o2     o3     o4        (Walk, Shop, Clean — seen)
```

Three fundamental problems of HMMs:  
1. Evaluation: Given λ and an observation sequence O, find P(O | λ).  
   Solved by the Forward (or Backward) algorithm.  
2. Decoding: Given λ and O, find the most likely sequence of hidden states.  
   Solved by the Viterbi algorithm (dynamic programming).  
3. Learning: Given O, find the parameters λ that maximize P(O | λ).  
   Solved by the Baum–Welch algorithm (a form of EM).  

Applications:  
1. Speech recognition: hidden states are phonemes/words, observations are acoustic  
   features.  
2. Natural language processing: part-of-speech tagging (hidden = noun/verb/adjective,  
   observed = words), named entity recognition.  
3. Bioinformatics: gene prediction, protein sequence analysis (hidden = coding/  
   non-coding regions).  
4. Handwriting and gesture recognition.  
5. Finance: modelling hidden market regimes (bull/bear) from observed prices.  
6. Activity recognition from sensor data and weather prediction.  

Limitations: Markov assumption ignores long-range dependencies; number of states must  
be chosen; needs much data for large state spaces. In many NLP tasks HMMs have been  
replaced by CRFs and neural networks (RNNs, Transformers).  

Conclusion: An HMM models a sequence of hidden states that emit observations; with  
the Forward, Viterbi and Baum–Welch algorithms it is used for evaluation, decoding  
and learning in speech, language and biological sequence problems.  

## Module 8 — Feature engineering and data preparation

### Short-answer questions

#### Q1. What is feature engineering? — 2 Marks

**Ans:** Feature engineering is the process of creating, transforming and selecting input  
variables (features) from raw data to improve the performance of a machine learning  
model. It uses domain knowledge.  
Examples: extracting "day of week" from a date, creating "BMI" from height and weight,  
encoding categories, scaling values.  

#### Q2. Define one-hot encoding. — 2 Marks

**Ans:** One-hot encoding converts a categorical variable into binary columns, one for each  
category; the column for the category present is 1 and all others are 0.  
Example: Colour = {Red, Green, Blue} → Red = [1, 0, 0], Green = [0, 1, 0],  
Blue = [0, 0, 1]. It avoids implying any order among categories.  

#### Q3. What is feature scaling? — 2 Marks

**Ans:** Feature scaling is the process of bringing all numerical features to a similar  
range so that features with large values do not dominate. It is important for  
distance-based and gradient-based algorithms (kNN, SVM, k-means, linear models).  
Methods: standardization (z-score) and normalization (min-max).  

#### Q4. What is an imbalanced dataset? — 2 Marks

**Ans:** An imbalanced dataset is one in which the classes are not represented equally —  
one class (majority) has far more samples than another (minority).  
Example: fraud detection with 99.5% genuine and 0.5% fraud transactions. Models tend  
to be biased towards the majority class.  

#### Q5. What is SMOTE? — 2 Marks

**Ans:** SMOTE (Synthetic Minority Over-sampling Technique) balances a dataset by creating  
new synthetic samples of the minority class. For a minority sample, it picks one of  
its k nearest minority neighbours and creates a new point on the line between them:  
`x_new = x + rand(0, 1) × (x_neighbour − x)`  

#### Q6. Differentiate between standardization and normalization. — 5 Marks

**Ans:**

Standardization (z-score): x' = (x − μ) / σ  
Normalization (min-max):   x' = (x − x\_min) / (x\_max − x\_min)  

| Basis               | Standardization                         | Normalization (min-max)                 |
|---------------------|-----------------------------------------|-----------------------------------------|
| Result              | Mean = 0, standard deviation = 1        | Values in a fixed range [0, 1]          |
| Range               | Not bounded                             | Bounded                                 |
| Outliers            | Less affected                           | Strongly affected (outlier squeezes     |
|                     |                                         | other values)                           |
| Assumption          | Works best for roughly normal data      | No distribution assumption              |
| Used with           | Linear/logistic regression, SVM, PCA    | Neural networks, kNN, image pixels      |
| scikit-learn        | StandardScaler                          | MinMaxScaler                            |

Example: Ages {20, 30, 40}: normalization → {0, 0.5, 1}; standardization →  
{−1.22, 0, 1.22}.  

#### Q7. Differentiate between label encoding and one-hot encoding with an example. — 5 Marks

**Ans:**

Label encoding assigns each category an integer: Small = 0, Medium = 1, Large = 2.  
One-hot encoding creates one binary column per category.  

Example: City = {Delhi, Mumbai, Chennai}  
Label encoding: Delhi = 0, Mumbai = 1, Chennai = 2  
One-hot encoding:  

| City    | Delhi | Mumbai | Chennai |
|---------|-------|--------|---------|
| Delhi   |   1   |   0    |    0    |
| Mumbai  |   0   |   1    |    0    |
| Chennai |   0   |   0    |    1    |

| Basis                  | Label encoding                         | One-hot encoding                        |
|------------------------|----------------------------------------|-----------------------------------------|
| Output                 | Single integer column                  | Multiple binary columns                 |
| Implied order          | Yes — model may think Chennai > Delhi  | No order implied                        |
| Dimensionality         | Does not increase                      | Increases (one column per category)     |
| Suitable for           | Ordinal data (Low < Medium < High),    | Nominal data (city, colour) with        |
|                        | tree-based models                      | linear models, kNN, SVM                 |
| High cardinality       | Handles easily                         | Too many columns (curse of dimension)   |

#### Q8. Explain class weighting as a method of handling imbalanced data. — 5 Marks

**Ans:**

Class weighting handles imbalance by giving a higher penalty (weight) to errors on the  
minority class in the loss function, instead of changing the data.  
 - Weighted loss: Loss = Σ w\_c × loss\_i, where w\_c is the weight of the sample's class.  
 - A common formula ("balanced"): w\_c = n\_samples / (n\_classes × n\_samples\_in\_class\_c)  
Example: 950 genuine and 50 fraud transactions:  
   w\_genuine = 1000 / (2 × 950) ≈ 0.53  
   w\_fraud   = 1000 / (2 × 50)  = 10  
So misclassifying one fraud costs about 19 times more than misclassifying a genuine  
transaction, forcing the model to pay attention to fraud.  
In scikit-learn: class\_weight='balanced' in LogisticRegression, SVC,  
RandomForestClassifier; in XGBoost: scale\_pos\_weight.  
Advantages: no new or deleted data, no extra training time, no risk of synthetic  
noise. Limitation: very large weights can cause overfitting to the minority class or  
unstable training; the decision threshold may still need tuning.  

### Long-answer questions

#### Q1. Discuss the different techniques of handling missing data, with their advantages and limitations. — 10 Marks

**Ans:**

Missing data means some feature values are not recorded (blank, NaN, null). Most ML  
algorithms cannot handle missing values directly, so they must be treated.  

Types of missingness:  
1. MCAR (Missing Completely At Random): missingness is unrelated to any data (e.g. a  
   sensor randomly fails).  
2. MAR (Missing At Random): missingness depends on other observed variables (e.g.  
   older people skip the "income" question).  
3. MNAR (Missing Not At Random): missingness depends on the missing value itself (e.g.  
   high earners hide income).  

Techniques:  

1. Deletion methods  
   a) Listwise deletion (drop rows): remove any row with a missing value.  
   + Simple; unbiased if MCAR.  
   − Loses data; can bias results if not MCAR.  
   b) Drop columns: remove features with a large share (e.g. > 50–60%) of missing values.  
   + Removes unreliable features.  
   − May lose useful information.  

2. Simple imputation (fill with a statistic)  
   a) Mean imputation – for numerical, roughly symmetric data.  
   b) Median imputation – for numerical, skewed data or data with outliers.  
   c) Mode imputation – for categorical data (most frequent value).  
   d) Constant / new category – fill with 0 or "Unknown".  
   + Simple, fast, keeps all rows.  
   − Reduces variance, distorts distributions and correlations; ignores  
   relationships between features.  

3. Forward fill / backward fill / interpolation (time-series data)  
   - Replace a missing value with the previous or next value, or interpolate between  
   neighbours.  
   + Preserves time trends.  
   − Only valid for ordered data; poor for long gaps.  

4. KNN imputation  
   - Fill the missing value with the average (or mode) of the k most similar rows.  
   + Uses relationships between features; more accurate than mean.  
   − Slow on large data; sensitive to scaling and choice of k.  

5. Regression / model-based imputation  
   - Train a model to predict the missing feature from other features.  
   + Uses feature relationships.  
   − Underestimates variability; computationally costly.  

6. Multiple imputation (MICE – Multiple Imputation by Chained Equations)  
   - Iteratively models each feature with missing values as a function of the  
   others; creates several imputed datasets and combines results.  
   + Statistically sound; captures uncertainty.  
   − Complex and slow.  

7. Missing indicator  
   - Add a binary feature "was\_missing" (1 if missing), along with imputation.  
   + Keeps the information that the value was missing (useful for MNAR).  
   − Adds extra features.  

8. Algorithms that handle missing values natively  
   - XGBoost, LightGBM and some decision tree implementations learn the best direction  
   for missing values.  
   + No pre-processing needed.  
   − Limited to these algorithms.  

Summary:  

| Technique             | Best for                   | Main drawback                   |
|-----------------------|----------------------------|---------------------------------|
| Deletion              | Few missing values, MCAR   | Data loss, bias                 |
| Mean/median/mode      | Quick baseline             | Distorts variance               |
| Interpolation/ffill   | Time series                | Only ordered data               |
| KNN imputation        | Related features           | Slow, scale-sensitive           |
| Regression / MICE     | Important analyses         | Complex                         |
| Missing indicator     | Informative missingness    | More features                   |

Important practice: compute imputation values (e.g. mean) on the training set only and  
apply them to the test set, to avoid data leakage.  

Conclusion: The method of handling missing data should be chosen according to the  
amount and type of missingness, the data type and the model; simple imputation is a  
good baseline, while KNN or MICE give better estimates.  

#### Q2. Explain the filter, wrapper and embedded methods of feature selection with suitable examples. — 10 Marks

**Ans:**

Feature selection chooses a subset of the most relevant features and removes  
irrelevant or redundant ones.  
Benefits: reduces overfitting, improves accuracy, reduces training time, makes models  
easier to interpret, reduces the curse of dimensionality.  

1. Filter methods  
   - Select features using statistical measures of the relationship between each  
   feature and the target, independent of any ML model.  
   - Done before training, as a pre-processing step.  

```text
       All features → [Statistical test / score] → Selected features → Model
```

   Common techniques:  
   - Correlation coefficient (Pearson): for numerical features and target.  
   - Chi-square test: categorical features vs categorical target.  
   - ANOVA F-test: numerical features vs categorical target.  
   - Mutual information: any type of relationship.  
   - Variance threshold: remove features with almost constant values.  
   Example: In house-price prediction, keep features with |correlation| > 0.3 with  
   price (area, number of rooms) and drop the rest.  
   + Fast, scalable, model-independent, less overfitting.  
   − Ignores feature interactions; may keep redundant features.  

2. Wrapper methods  
   - Use a specific ML model to evaluate subsets of features; the subset giving the  
   best model performance (via cross-validation) is selected.  

```text
       All features → [Generate subset] → [Train model & evaluate] → best subset
                            ↑________________________|
```

   Common techniques:  
   - Forward selection: start with no features; add the feature that improves the  
   model most, one at a time.  
   - Backward elimination: start with all features; remove the least useful one at a  
   time.  
   - Recursive Feature Elimination (RFE): repeatedly train the model and remove the  
   feature with the lowest importance/coefficient.  
   - Exhaustive search: try all combinations (only for few features).  
   Example: Using RFE with logistic regression to select the best 10 of 50 features  
   for diabetes prediction.  
   + Considers feature interactions; usually gives the best accuracy for the chosen  
   model.  
   − Computationally very expensive; higher risk of overfitting; results depend on  
   the model.  

3. Embedded methods  
   - Feature selection happens during model training as part of the learning  
   algorithm.  

```text
       All features → [Model training + selection together] → Selected features
```

   Common techniques:  
   - Lasso (L1) regularization: shrinks coefficients of unimportant features to  
   exactly zero.  
   - Elastic Net.  
   - Tree-based feature importance: decision trees, random forests, XGBoost rank  
   features by importance (SelectFromModel).  
   Example: Lasso regression on 100 gene-expression features keeps only 12 with  
   non-zero coefficients.  
   + More efficient than wrapper methods, considers interactions, less prone to  
   overfitting.  
   − Specific to the algorithm used; less interpretable than filter scores.  

Comparison:  

| Basis             | Filter                 | Wrapper                    | Embedded                  |
|-------------------|------------------------|----------------------------|---------------------------|
| Uses a model?     | No                     | Yes, repeatedly            | Yes, during training      |
| Speed             | Fastest                | Slowest                    | Moderate                  |
| Interactions      | Ignored                | Considered                 | Considered                |
| Overfitting risk  | Low                    | High                       | Moderate                  |
| Examples          | Correlation, chi-square| Forward/backward, RFE      | Lasso, tree importance    |

Conclusion: Filter methods are quick screening tools, wrapper methods search for the  
best subset using a model, and embedded methods select features as part of training;  
in practice a filter step is often followed by an embedded or wrapper method.  

#### Q3. Describe the techniques for handling imbalanced datasets, including SMOTE and class weighting, and justify which is suitable for a fraud-detection problem. — 10 Marks

**Ans:**

An imbalanced dataset has a very unequal class distribution (e.g. 99% genuine and 1%  
fraud). Standard models then favour the majority class and achieve high accuracy  
while missing the minority class.  

Techniques:  

A. Data-level techniques (resampling)  
1. Random undersampling: randomly remove majority-class samples.  
   + Fast, reduces training size.  − Throws away useful information.  
2. Random oversampling: duplicate minority-class samples.  
   + No information loss.  − Exact copies cause overfitting.  
3. SMOTE (Synthetic Minority Over-sampling Technique):  
   Steps:  
   a) For each minority sample x, find its k nearest minority neighbours (k = 5).  
   b) Randomly choose one neighbour x\_nn.  
   c) Create a synthetic sample on the line between them:  
`x_new = x + λ (x_nn − x),  λ ∈ [0, 1]`  
   d) Repeat until the desired balance is reached.  

```text
        ●(x)  ·  ·  ✚(new)  ·  ·  ●(neighbour)
```

   + Creates new, varied samples; less overfitting than duplication.  
   − Can create noisy samples in overlapping regions; works poorly in very high  
   dimensions; only for numeric features (SMOTE-NC for categorical).  
   Variants: Borderline-SMOTE, ADASYN, SMOTE + Tomek links (cleaning).  
4. Combined sampling: SMOTE + undersampling.  

B. Algorithm-level techniques  
5. Class weighting (cost-sensitive learning):  
   Errors on the minority class are given higher weight in the loss function,  
   e.g. w\_c = n / (k × n\_c).  
   + No change to data, no synthetic noise, easy (class\_weight='balanced',  
   scale\_pos\_weight in XGBoost).  
   − Very large weights may make training unstable or overfit.  
6. Ensemble methods for imbalance: Balanced Random Forest, EasyEnsemble,  
   RUSBoost; gradient boosting generally handles imbalance well.  
7. Anomaly-detection approach: treat the minority class as anomalies (Isolation  
   Forest, One-Class SVM) when it is extremely rare.  

C. Evaluation and decision-level techniques  
8. Use proper metrics: precision, recall, F1, PR-AUC, ROC-AUC — not accuracy.  
9. Threshold tuning: lower the decision threshold (e.g. from 0.5 to 0.2) to catch  
   more positives, chosen using the precision–recall curve.  
10. Stratified splits / stratified k-fold to keep class ratios in every fold.  

Important: resampling such as SMOTE must be applied only to the training data (inside  
cross-validation), never to the test set, otherwise results are over-optimistic  
(data leakage).  

Which is suitable for fraud detection?  
Fraud detection has extreme imbalance (often < 0.5% fraud), very large datasets, and  
a high cost of missing fraud.  
Recommended approach: class weighting (cost-sensitive learning) with a gradient-  
boosting or random-forest model, plus threshold tuning and evaluation by recall /  
PR-AUC. Justification:  
1. Fraud data is huge (millions of transactions); SMOTE would create millions of  
   synthetic points and greatly increase training time, while class weighting adds no  
   cost.  
2. Fraud patterns are often mixed with genuine ones; SMOTE may generate unrealistic  
   synthetic transactions in overlapping areas, adding noise and false alarms.  
3. Class weights let us directly encode business cost: missing a fraud costs much  
   more than a false alarm.  
4. Threshold tuning then balances catching fraud (recall) against customer  
   inconvenience (precision).  
SMOTE remains useful when the dataset is small and the minority class has very few  
examples; it can be compared with class weighting using cross-validation. Combining  
undersampling of the majority class with class weighting is also common to speed up  
training.  

Conclusion: Imbalance can be handled by resampling (undersampling, oversampling,  
SMOTE), cost-sensitive learning (class weights), ensembles and proper metrics; for  
large-scale fraud detection, class weighting with threshold tuning is generally the  
most practical and reliable choice.  

#### Q4. Explain why feature scaling is necessary and identify the algorithms that are sensitive to the scale of features. — 10 Marks

**Ans:**

Feature scaling transforms numerical features to a common scale. Real datasets have  
features with very different ranges, e.g. Age: 18–70, Salary: 10,000–20,00,000.  

Why scaling is necessary:  
1. Distance-based algorithms: distance is dominated by features with large values.  
   Example: Person A (age 25, salary 50,000) and B (age 60, salary 51,000).  
`Euclidean distance = √(35² + 1000²) ≈ 1000.6`  
   The salary difference (1000) hides the large age difference (35), even though age  
   may be more important. After scaling both features contribute fairly.  
2. Faster convergence of gradient descent: with unscaled features the cost surface  
   becomes a long narrow valley, and gradient descent zig-zags slowly. With scaled  
   features the contours are round and it converges quickly.  

```text
        Unscaled (elongated)          Scaled (circular)
         ___________________             ____
        (   zig-zag path    )           ( →● )   direct path
         ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾             ‾‾‾‾
```

3. Regularization fairness: L1/L2 penalties depend on coefficient size, which depends  
   on the scale of features; without scaling some features are penalized unfairly.  
4. Variance-based methods: PCA picks directions of maximum variance; a large-scale  
   feature would dominate the first component simply because of its units.  
5. Numerical stability in neural networks: prevents saturation of activations and  
   exploding gradients.  

Scaling methods:  
 - Standardization: x' = (x − μ)/σ → mean 0, std 1.  
 - Min-max normalization: x' = (x − min)/(max − min) → range [0, 1].  
 - Robust scaling: x' = (x − median)/IQR → robust to outliers.  
 - Max-abs scaling and log transform for skewed data.  
Fit the scaler on training data only and apply the same transform to test data.  

Algorithms sensitive to feature scale:  

| Category                  | Algorithms                                     | Reason                        |
|---------------------------|------------------------------------------------|-------------------------------|
| Distance-based            | kNN, k-means, hierarchical clustering, DBSCAN  | Use Euclidean distance        |
| Margin/kernel-based       | SVM (especially RBF kernel)                    | Distances and dot products    |
| Gradient-descent based    | Linear & logistic regression (with GD), neural | Convergence speed             |
|                           | networks                                       |                               |
| Regularized models        | Ridge, Lasso, Elastic Net                      | Penalty depends on scale      |
| Variance-based            | PCA, LDA                                       | Maximize variance             |

Algorithms NOT sensitive to scale:  
 - Decision trees, Random Forest, Gradient Boosting (XGBoost, LightGBM): split on one  
   feature at a time using thresholds, so the scale does not matter.  
 - Naive Bayes: works with probabilities of each feature separately.  

Conclusion: Feature scaling ensures every feature contributes fairly and speeds up  
optimization; it is essential for distance-, gradient-, margin- and variance-based  
algorithms but unnecessary for tree-based models.  

## Module 9 — Model selection and hyperparameter tuning

### Short-answer questions

#### Q1. Define a hyperparameter. Give two examples. — 2 Marks

**Ans:** A hyperparameter is a configuration setting of a learning algorithm that is set  
before training and is not learned from the data. It controls how the model learns  
and its complexity.  
Examples: learning rate in gradient descent, k in kNN, max\_depth of a decision tree,  
C and γ in SVM, number of trees in a random forest.  

#### Q2. What is grid search? — 2 Marks

**Ans:** Grid search is a hyperparameter tuning method that tries every combination of  
hyperparameter values from a predefined grid, evaluates each using cross-validation,  
and selects the combination with the best score.  
Example: C = {0.1, 1, 10} and kernel = {linear, rbf} → 6 combinations tested  
(GridSearchCV).  

#### Q3. What is random search? — 2 Marks

**Ans:** Random search is a hyperparameter tuning method that samples a fixed number of  
random combinations from specified ranges or distributions of hyperparameters,  
evaluates them with cross-validation and selects the best. It is faster than grid  
search for large search spaces (RandomizedSearchCV).  

#### Q4. Define stacking. — 2 Marks

**Ans:** Stacking (stacked generalization) is an ensemble technique in which several  
different base models (e.g. decision tree, SVM, kNN) are trained, and their  
predictions are used as input features to a second-level model (meta-learner, e.g.  
logistic regression) that makes the final prediction.  

#### Q5. What is data leakage? — 2 Marks

**Ans:** Data leakage occurs when information that would not be available at prediction  
time — such as information from the test set or from the future — is used while  
training the model. It makes the model look very accurate during evaluation, but it  
performs poorly in real use.  

#### Q6. Differentiate between a model parameter and a hyperparameter. — 5 Marks

**Ans:**

| Basis              | Model parameter                          | Hyperparameter                           |
|--------------------|------------------------------------------|------------------------------------------|
| Definition         | Internal variable learned from data      | External setting chosen before training  |
| Set by             | Learning algorithm (during training)     | Data scientist / tuning method           |
| How found          | Optimization, e.g. gradient descent      | Grid search, random search, Bayesian     |
|                    |                                          | optimization, experience                 |
| Part of final model| Yes — used for prediction                | No — controls the training process       |
| Examples           | Weights & bias in linear regression,     | Learning rate, k in kNN, max\_depth,      |
|                    | split thresholds in a tree, support      | regularization strength λ, number of     |
|                    | vectors in SVM, centroids in k-means     | trees, number of clusters k              |

#### Q7. Differentiate between grid search and random search. — 5 Marks

**Ans:**

| Basis                  | Grid search                              | Random search                            |
|------------------------|------------------------------------------|------------------------------------------|
| Search method          | Tries all combinations in the grid       | Tries a fixed number of random           |
|                        |                                          | combinations                             |
| Computation            | Grows exponentially with number of       | Controlled by number of iterations       |
|                        | hyperparameters                          | (n\_iter)                                 |
| Coverage               | Exhaustive within the grid; only fixed   | Explores more distinct values of each    |
|                        | values tested                            | hyperparameter                           |
| Continuous values      | Must be discretized                      | Can sample from distributions            |
| Best for               | Few hyperparameters, small ranges        | Many hyperparameters, large spaces       |
| Guarantee              | Finds best in the grid                   | May miss the exact best, but usually     |
|                        |                                          | finds a good one quickly                 |
| scikit-learn           | GridSearchCV                             | RandomizedSearchCV                       |

#### Q8. Explain data leakage with a suitable example. — 5 Marks

**Ans:**

Data leakage happens when the training process uses information that will not be  
available when the model is used in real life, giving over-optimistic results.  

Types:  
1. Target leakage: a feature contains information about the target that is only known  
   after the outcome.  
   Example: Predicting whether a patient has pneumonia using the feature  
   "took\_antibiotics". Antibiotics are given after diagnosis, so the feature reveals  
   the answer. The model scores 99% in testing but fails for new patients.  
2. Train-test contamination: test data influences training.  
   Example: Scaling (StandardScaler) or SMOTE applied on the full dataset before  
   splitting — the mean and standard deviation include test data.  
3. Temporal leakage: using future data to predict the past in time-series problems  
   (random split instead of time-based split).  
4. Duplicate records appearing in both train and test sets.  

Prevention: split data first, fit pre-processing only on training data (use  
Pipelines), remove features unavailable at prediction time, use time-based splits for  
time series, and be suspicious of unusually high accuracy.  

### Long-answer questions

#### Q1. Explain grid search and random search for hyperparameter tuning. Compare them and justify which is suitable when the search space is large. — 10 Marks

**Ans:**

Hyperparameters (learning rate, depth, C, k, etc.) strongly affect model performance  
and must be tuned. Tuning means searching for the combination that gives the best  
validation performance, usually measured by k-fold cross-validation.  

1. Grid search  
   - Define a grid: a list of candidate values for each hyperparameter.  
   - Train and evaluate the model (with cross-validation) for every combination.  
   - Select the combination with the best average score.  
   Example (SVM): C = {0.1, 1, 10, 100}, γ = {0.001, 0.01, 0.1}  
   → 4 × 3 = 12 combinations; with 5-fold CV → 60 model fits.  

```text
        γ ↑  •  •  •  •
          |  •  •  •  •       every grid point is evaluated
          |  •  •  •  •
          +--------------→ C
```

   + Simple, exhaustive within the grid, reproducible, easy to parallelize.  
   − Number of combinations grows exponentially (curse of dimensionality): 5  
`hyperparameters with 10 values each = 1,00,000 combinations.`  
   − Wastes time on unimportant hyperparameters; tests only fixed values.  

2. Random search  
   - Define a range or probability distribution for each hyperparameter (e.g. C from a  
   log-uniform distribution between 0.01 and 100).  
   - Randomly sample n\_iter combinations (e.g. 50).  
   - Evaluate each with cross-validation; choose the best.  

```text
        γ ↑   •      •
          | •    •       •    random points cover more distinct
          |    •   •  •       values of each hyperparameter
          +--------------→ C
```

   + Budget is controlled (n\_iter), independent of the number of hyperparameters.  
   + Tests many more distinct values of each hyperparameter.  
   + Handles continuous hyperparameters naturally.  
   − Not exhaustive; results vary between runs (set random\_state); may miss the exact  
   optimum.  

Comparison:  

| Basis                  | Grid search                    | Random search                          |
|------------------------|--------------------------------|----------------------------------------|
| Strategy               | All combinations               | Random sample of combinations          |
| Cost                   | Exponential in # of hyperparams| Fixed by n\_iter                        |
| Continuous ranges      | Must be discretized            | Sampled directly                       |
| Efficiency in big space| Poor                           | Good                                   |
| Reproducibility        | Fully                          | With fixed random seed                 |
| Best use               | Small search spaces            | Large search spaces                    |

Which is suitable for a large search space?  
Random search is more suitable:  
1. Computation: grid search becomes infeasible because the number of combinations  
   explodes; random search uses a fixed budget.  
2. Only a few hyperparameters matter: research (Bergstra & Bengio, 2012) showed that  
   usually only one or two hyperparameters strongly affect performance. A grid with 9  
   points tests only 3 distinct values of each, whereas 9 random points test 9  
   distinct values of each — so random search is more likely to find good values of  
   the important ones.  
3. It handles continuous and log-scale ranges naturally.  
4. It can be stopped at any time and still gives a good result.  
A common practical strategy is a coarse random search over a wide space followed by a  
fine grid search around the best region. For very expensive models, Bayesian  
optimization is even more efficient.  

Conclusion: Grid search is exhaustive but expensive; random search samples the space  
efficiently and is the better choice when there are many hyperparameters or wide  
ranges.  

#### Q2. Give an overview of Bayesian optimization and explain how it differs from grid search and random search. — 10 Marks

**Ans:**

Bayesian optimization is a smart, sequential method of hyperparameter tuning that  
uses the results of previous trials to decide which hyperparameters to try next. It  
is designed for expensive objective functions — where each evaluation (training and  
validating a model) takes a long time.  

Main components:  
1. Objective function f(h): the validation score (or loss) of the model trained with  
   hyperparameters h. It is expensive and has no known formula ("black box").  
2. Surrogate model: a cheap probabilistic model that approximates f(h) based on the  
   trials done so far. Common choices: Gaussian Process (GP), Tree-structured Parzen  
   Estimator (TPE), random forest. It gives both a predicted score (mean) and an  
   uncertainty for every point.  
3. Acquisition function: uses the surrogate to decide the next point to evaluate by  
   balancing:  
   - Exploitation: try points where the predicted score is high.  
   - Exploration: try points where uncertainty is high.  
   Examples: Expected Improvement (EI), Probability of Improvement (PI), Upper  
   Confidence Bound (UCB).  

Algorithm:  
1. Evaluate a few random hyperparameter combinations.  
2. Fit the surrogate model to all (h, score) pairs observed so far.  
3. Maximize the acquisition function to choose the next h.  
4. Train the model with h and record its true score.  
5. Update the surrogate and repeat steps 3–5 until the budget is used.  
6. Return the best hyperparameters found.  

```text
   [Initial random trials] → [Fit surrogate model] → [Acquisition function picks next h]
                                   ↑                                  |
                                   |                                  v
                            [Add result] ←──── [Train & evaluate model with h]
```

```text
  score
    |         true function (unknown)
    |       ___                     •  = evaluated points
    |  •   /   \     ?  ← high uncertainty / high expected improvement → try next
    |  \__/  •  \___/‾‾\__•
    +--------------------------------- hyperparameter
```

Tools: Optuna, Hyperopt (TPE), scikit-optimize (BayesSearchCV), Keras Tuner.  

Difference from grid and random search:  

| Basis                  | Grid search          | Random search         | Bayesian optimization            |
|------------------------|----------------------|-----------------------|----------------------------------|
| Uses past results?     | No                   | No                    | Yes — learns from each trial     |
| Selection of next point| Fixed grid order     | Random                | Guided by surrogate + acquisition|
| Trials needed          | Very many            | Many                  | Few                              |
| Parallelization        | Fully parallel       | Fully parallel        | Mostly sequential                |
| Overhead per trial     | None                 | None                  | Fitting surrogate (small)        |
| Best for               | Small, cheap spaces  | Large spaces,         | Expensive models (deep learning, |
|                        |                      | moderate cost         | large boosting models)           |
| Complexity             | Very simple          | Simple                | More complex to implement        |

Advantages: finds good hyperparameters with far fewer evaluations; handles continuous,  
integer and categorical hyperparameters; balances exploration and exploitation.  
Limitations: sequential (less parallel), surrogate becomes costly in very high  
dimensions (GP), more complex, may get stuck if the surrogate is poor.  

Conclusion: Bayesian optimization builds a probabilistic model of the score and uses  
it to pick the most promising hyperparameters next, making it more sample-efficient  
than the "uninformed" grid and random searches.  

#### Q3. Discuss the ensemble techniques bagging, boosting and stacking with neat diagrams. — 10 Marks

**Ans:**

Ensemble learning combines the predictions of multiple models (base learners) to  
produce a model that is more accurate and robust than any single model. The idea is  
"wisdom of the crowd": different models make different errors, which cancel out when  
combined.  

1. Bagging (Bootstrap Aggregating)  
   - Create many bootstrap samples (random sampling with replacement) from the  
   training data.  
   - Train one model (usually a deep decision tree) on each sample in parallel.  
   - Combine predictions: majority vote (classification) or average (regression).  
   - Main effect: reduces variance and overfitting.  
   - Example: Random Forest, Bagged Decision Trees.  

```text
                Training data
          /          |          \
     Sample 1    Sample 2  ...  Sample n      (bootstrap)
        |            |             |
     Model 1     Model 2   ...  Model n       (parallel)
         \           |            /
          [ Voting / Averaging ]
                     |
             Final prediction
```

2. Boosting  
   - Train models sequentially; each new model focuses on the errors of the previous  
   ones (by re-weighting misclassified samples or fitting residuals).  
   - Combine models using a weighted sum.  
   - Main effect: reduces bias (and variance); builds a strong learner from weak  
   learners.  
   - Examples: AdaBoost, Gradient Boosting, XGBoost, LightGBM, CatBoost.  

```text
     Data → Model 1 → errors → Model 2 → errors → Model 3 → ... → Model M
              α1                 α2                 α3              αM
               \__________________|__________________|______________/
                                  |
                       Weighted sum → Final prediction
```

3. Stacking (Stacked generalization)  
   - Train several different types of base models (level-0), e.g. decision tree,  
   SVM, kNN, logistic regression.  
   - Their predictions (usually out-of-fold predictions from cross-validation, to  
   avoid leakage) become the input features of a meta-model (level-1).  
   - The meta-model (often logistic/linear regression) learns how best to combine  
   the base models.  
   - Main effect: exploits the strengths of different algorithms.  

```text
                     Training data
          /          |          |          \
     Decision tree  SVM        kNN      Naive Bayes     (level-0 base models)
          \          |          |          /
           [ Predictions p1, p2, p3, p4 ]               (new features)
                         |
               Meta-model (Logistic Regression)         (level-1)
                         |
                  Final prediction
```

   Blending is a simpler variant using a hold-out set instead of cross-validation.  

Comparison:  

| Basis              | Bagging                  | Boosting                   | Stacking                      |
|--------------------|--------------------------|----------------------------|-------------------------------|
| Training           | Parallel, independent    | Sequential, dependent      | Base models parallel, then    |
|                    |                          |                            | meta-model                    |
| Base models        | Same type (homogeneous)  | Same type, weak learners   | Different types (heterogeneous)|
| Combination        | Equal vote / average     | Weighted sum               | Learned by meta-model         |
| Main goal          | Reduce variance          | Reduce bias                | Improve overall accuracy      |
| Overfitting risk   | Low                      | Higher on noisy data       | Moderate (needs CV)           |
| Example            | Random Forest            | XGBoost, AdaBoost          | Kaggle-winning ensembles      |

Advantages of ensembles: higher accuracy, robustness, reduced overfitting.  
Limitations: more computation and memory, harder to interpret, complex deployment.  

Conclusion: Bagging averages many independent models to reduce variance, boosting  
builds models sequentially to reduce bias, and stacking learns how to combine  
different models; all three usually outperform a single model.  

#### Q4. Discuss the common causes of data leakage and the practices that prevent it during model development. — 10 Marks

**Ans:**

Data leakage occurs when information that would not be available at prediction time  
enters the training process. The model then shows excellent validation results but  
fails in production, because it has learned "cheating" signals.  

Common causes:  
1. Target leakage (leaky features)  
   A feature is created after, or because of, the target.  
   - Example: predicting loan default using "number of collection calls" — calls happen  
   only after the customer has defaulted.  
   - Example: predicting churn using "account\_closed\_date".  

2. Pre-processing on the full dataset (train-test contamination)  
   - Scaling, normalization, imputation (mean), encoding or PCA fitted on all data  
   before splitting — statistics of the test set leak into training.  
   - Feature selection done on the full dataset before cross-validation.  

3. Resampling before splitting  
   - Applying SMOTE or oversampling before the train/test split; synthetic copies of  
   test samples end up in training.  

4. Temporal leakage  
   - Random splitting of time-series data, so the model trains on future data and  
   predicts the past.  
   - Using rolling features (e.g. moving average) that include future values.  

5. Duplicate or related records across splits  
   - The same customer/patient/image (or near-duplicates) appears in both training and  
   test sets; the model memorizes the entity.  

6. Leakage through identifiers  
   - IDs, timestamps or file names that correlate with the target (e.g. all fraud cases  
   have IDs from a certain range).  

7. Hyperparameter tuning on the test set  
   - Repeatedly checking test performance and adjusting the model leaks test  
   information into model choices.  

8. Target encoding without proper folds  
   - Replacing a category with the mean target computed using the row's own target.  

Practices to prevent leakage:  
1. Split first: separate the test set before any exploration or pre-processing, and  
   keep it untouched until final evaluation.  
2. Fit transformations on training data only: compute means, scalers, encoders and  
   imputers on the training set and apply them to validation/test.  
3. Use Pipelines: scikit-learn Pipeline / ColumnTransformer ensure pre-processing is  
   refitted inside each cross-validation fold.

   ```python
   Pipeline([('impute', SimpleImputer()), ('scale', StandardScaler()),
             ('model', LogisticRegression())])
   ```

4. Resample inside CV: apply SMOTE only on training folds (imblearn Pipeline).  
5. Check feature timing: for each feature ask, "Will this value be known at the moment  
   of prediction?" Remove post-event features.  
6. Time-aware validation: use time-based splits (TimeSeriesSplit) — train on past, test  
   on future.  
7. Group-aware splitting: use GroupKFold so the same customer/patient appears in only  
   one split; remove duplicates.  
8. Use a separate validation set (or nested cross-validation) for hyperparameter tuning;  
   use the test set only once.  
9. Inspect feature importance: an unexpectedly dominant feature is a warning sign.  
10. Be suspicious of results that are "too good to be true" (e.g. 99.9% accuracy).  
11. Domain review: involve domain experts to check feature meaning and data  
   collection process.  

   Correct order:  
   Raw data → Split (train | test) → Fit pre-processing on train → Transform both  
   → Train model on train → Evaluate once on test  

Conclusion: Data leakage gives falsely optimistic models; it is prevented by  
splitting data first, fitting all pre-processing within training folds through  
pipelines, using time- and group-aware validation, and removing features not  
available at prediction time.  

## Module 10 — Introduction to reinforcement learning

### Short-answer questions

#### Q1. Define an agent and an environment in reinforcement learning. — 2 Marks

**Ans:**

Agent: the learner or decision-maker that observes the state, takes actions and  
learns from rewards (e.g. a robot, a game-playing program).  
Environment: everything outside the agent with which it interacts; it responds to  
the agent's actions by moving to a new state and giving a reward (e.g. the game  
board, the road for a self-driving car).  

#### Q2. What is a reward? — 2 Marks

**Ans:** A reward is a scalar numerical feedback signal given by the environment to the  
agent after an action, indicating how good or bad that action was in that state.  
The agent's goal is to maximize the total cumulative (discounted) reward over time.  
Example: +1 for winning a game, −1 for losing, 0 otherwise.  

#### Q3. Define a policy. — 2 Marks

**Ans:** A policy (π) is the strategy of the agent — a mapping from states to actions that  
tells the agent what action to take in each state.  
 - Deterministic policy: a = π(s)  
 - Stochastic policy: π(a | s) = probability of taking action a in state s  
The aim of RL is to find the optimal policy that maximizes expected return.  

#### Q4. What is a value function? — 2 Marks

**Ans:** A value function estimates how good it is for the agent to be in a state (or to  
take an action in a state), in terms of the expected cumulative future reward when  
following a policy π.  
 - State-value: V(s) = E[ G\_t | S\_t = s ]  
 - Action-value: Q(s, a) = E[ G\_t | S\_t = s, A\_t = a ]  
where G\_t = R\_(t+1) + γR\_(t+2) + γ²R\_(t+3) + …  

#### Q5. State the Markov property. — 2 Marks

**Ans:** The Markov property states that the future depends only on the present state and  
not on the sequence of past states:  
`P(S_(t+1) | S_t, S_(t−1), …, S_0) = P(S_(t+1) | S_t)`  
The current state contains all information needed to predict the future ("memoryless"  
property).  

#### Q6. Differentiate between exploration and exploitation. — 5 Marks

**Ans:**

| Basis            | Exploration                                | Exploitation                             |
|------------------|--------------------------------------------|------------------------------------------|
| Meaning          | Trying new or less-known actions to gain   | Choosing the best-known action to get    |
|                  | information                                | maximum immediate reward                 |
| Goal             | Improve knowledge of the environment       | Use current knowledge to maximize reward |
| Short-term reward| May be low                                 | High                                     |
| Long-term benefit| May discover better actions                | May miss better options                  |
| Risk             | Wastes time on poor actions                | Stuck in a sub-optimal policy            |
| Example          | Trying a new restaurant                    | Going to your favourite restaurant       |

A good RL agent must balance both — explore enough to learn, exploit enough to gain  
reward — using methods like ε-greedy, softmax, UCB.  

#### Q7. Explain the epsilon-greedy strategy with an example. — 5 Marks

**Ans:**

ε-greedy is a simple method to balance exploration and exploitation.  
 - With probability ε (e.g. 0.1), the agent chooses a random action (exploration).  
 - With probability 1 − ε (e.g. 0.9), it chooses the action with the highest  
   estimated value Q(s, a) (exploitation).  

`a = random action           with probability ε`  
`a = argmax_a Q(s, a)        with probability 1 − ε`  

Decaying ε: start with a high ε (e.g. 1.0) so the agent explores a lot initially, then  
gradually reduce it (e.g. multiply by 0.995 each episode down to 0.01) so it exploits  
more as it learns.  

Example – Choosing between 3 slot machines (multi-armed bandit):  
Current average rewards: Machine A = 5, B = 8, C = 3, ε = 0.1.  
 - 90% of the time the agent plays B (best known).  
 - 10% of the time it plays a random machine.  
If machine C actually has a higher true average (say 10) but was unlucky in early  
trials, the random exploration eventually reveals this and the agent switches to C.  

Advantages: simple, guarantees all actions are tried.  
Limitation: explores uniformly at random, even choosing clearly bad actions.  

#### Q8. Differentiate between reinforcement learning and supervised learning. — 5 Marks

**Ans:**

| Basis              | Supervised learning                    | Reinforcement learning                     |
|--------------------|----------------------------------------|--------------------------------------------|
| Data               | Fixed labelled dataset (input, output) | No dataset; experience from interaction    |
| Feedback           | Correct answer given for each input    | Reward signal only (good/bad), often       |
|                    |                                        | delayed                                    |
| Goal               | Minimize prediction error              | Maximize cumulative reward                 |
| Decisions          | Independent predictions                | Sequential decisions; actions affect       |
|                    |                                        | future states                              |
| Exploration        | Not needed                             | Essential (exploration vs exploitation)    |
| Learning style     | Learn from examples (teacher)          | Learn by trial and error                   |
| Examples           | Spam detection, price prediction       | Game playing, robotics, self-driving cars  |
| Algorithms         | Linear regression, SVM, decision tree  | Q-learning, SARSA, DQN, policy gradients   |

### Long-answer questions

#### Q1. Explain the components of reinforcement learning — agent, environment, state, action, reward, policy and value function — with a neat labelled diagram. — 10 Marks

**Ans:**

Reinforcement learning (RL) is a type of machine learning in which an agent learns to  
make sequential decisions by interacting with an environment, aiming to maximize  
cumulative reward through trial and error.  

Agent–environment interaction loop:  

```text
            +---------------------------------------------+
            |                                             |
            |              +-----------+                  |
            |   state S_t  |           |  action A_t      |
            +------------->|   AGENT   |-------------+    |
            |   reward R_t |  (policy) |             |    |
            |              +-----------+             v    |
            |                                +-------------+
            +--------------------------------| ENVIRONMENT |
                 new state S_(t+1),          +-------------+
                 reward R_(t+1)
```

At each time step t:  
1. The agent observes the current state S\_t.  
2. It selects an action A\_t using its policy.  
3. The environment moves to a new state S\_(t+1) and gives a reward R\_(t+1).  
4. The agent uses this feedback to improve its policy. The loop repeats.  

Components:  
1. Agent: the learner/decision-maker. Example: a robot vacuum cleaner.  
2. Environment: the world the agent interacts with; it defines how states change and  
   what rewards are given. Example: the room with furniture and dirt.  
3. State (S): a description of the current situation of the environment as seen by the  
   agent. Example: robot's position, battery level, nearby dirt.  
4. Action (A): the set of choices available to the agent. Example: move forward, turn  
   left, turn right, return to charger.  
5. Reward (R): a scalar feedback for an action. Example: +10 for cleaning a dirty tile,  
   −1 for each move (to encourage efficiency), −50 for hitting an obstacle.  
   Return (total future reward): G\_t = R\_(t+1) + γR\_(t+2) + γ²R\_(t+3) + …, where  
   discount factor γ (0 ≤ γ ≤ 1) makes immediate rewards more valuable than distant  
   ones.  
6. Policy (π): the agent's behaviour — a mapping from states to actions; may be  
   deterministic (a = π(s)) or stochastic (π(a|s)). The aim is to find the optimal  
   policy π\*.  
7. Value function: expected return from a state (or state-action pair) when following a  
   policy.  
   - V^π(s) = E\_π[G\_t | S\_t = s] — how good a state is.  
   - Q^π(s, a) = E\_π[G\_t | S\_t = s, A\_t = a] — how good an action is in a state.  
   Unlike the reward (immediate), the value measures long-term desirability.  
8. Model (optional): the agent's representation of the environment, predicting the next  
   state and reward. Model-based RL uses it for planning; model-free RL (e.g.  
   Q-learning) learns directly from experience.  

Example – Game of chess:  
Agent = chess program; Environment = chessboard and opponent; State = board position;  
Action = legal move; Reward = +1 win, −1 loss, 0 draw; Policy = strategy for choosing  
moves; Value = probability of winning from a position.  

Applications: game playing (AlphaGo), robotics, self-driving cars, recommendation  
systems, resource management, finance (trading).  

Conclusion: In RL, an agent observes states, takes actions according to its policy,  
receives rewards from the environment and uses value functions to learn the policy  
that maximizes long-term reward.  

#### Q2. Describe a Markov Decision Process and explain each of its elements with a suitable example. — 10 Marks

**Ans:**

A Markov Decision Process (MDP) is the mathematical framework for modelling  
reinforcement-learning problems, where outcomes are partly random and partly under the  
control of a decision-maker. It assumes the Markov property: the next state depends  
only on the current state and action.  

An MDP is defined by the tuple (S, A, P, R, γ):  

1. S — set of states: all possible situations of the environment.  
2. A — set of actions: all choices available to the agent (A(s) in state s).  
3. P — transition probability function:  
`P(s' | s, a) = probability of reaching state s' after taking action a in state s.`  
   Captures uncertainty in the environment.  
4. R — reward function:  
`R(s, a) or R(s, a, s') = immediate reward received for the transition.`  
5. γ — discount factor (0 ≤ γ ≤ 1): how much future rewards are valued compared with  
   immediate ones. γ close to 0 → short-sighted agent; γ close to 1 → far-sighted.  

Goal: find an optimal policy π\*(s) that maximizes the expected discounted return  
`G_t = Σ_(k=0..∞) γ^k R_(t+k+1)`  

Bellman equations (the basis of solving MDPs):  
   V^π(s) = Σ\_a π(a|s) Σ\_s' P(s'|s,a) [ R(s,a,s') + γ V^π(s') ]  
   Optimal: V\*(s) = max\_a Σ\_s' P(s'|s,a) [ R(s,a,s') + γ V\*(s') ]  
   Q\*(s, a) = Σ\_s' P(s'|s,a) [ R(s,a,s') + γ max\_a' Q\*(s', a') ]  
Solved by dynamic programming (value iteration, policy iteration) when P and R are  
known, or by RL methods (Q-learning) when they are unknown.  

Example – Student MDP:  
States S = {Class, Facebook, Pass, Sleep}  
Actions A = {Study, Quit/Browse, Sleep}  
Transitions and rewards:  

| State    | Action | Next state (probability)      | Reward |
|----------|--------|-------------------------------|--------|
| Class    | Study  | Pass (0.8), Class (0.2)       |  −2    |
| Class    | Browse | Facebook (1.0)                |  −1    |
| Facebook | Browse | Facebook (0.9), Class (0.1)   |  −1    |
| Facebook | Study  | Class (1.0)                   |   0    |
| Pass     | Sleep  | Sleep (1.0)                   | +10    |

Discount γ = 0.9.  

```text
      Browse (−1)            Study (−2, p=0.8)        Sleep (+10)
   (Facebook) ←──────── (Class) ──────────────→ (Pass) ──────────→ [Sleep]
      ↻ Browse  ──Study(0)──→     ↻ (p=0.2)                         (terminal)
```

The optimal policy is: in Class → Study; in Facebook → Study (go back to class); in  
Pass → Sleep. Even though studying gives a negative immediate reward (−2), it leads to  
the large +10 reward later, so its value is higher — showing why long-term value, not  
immediate reward, guides decisions.  

Another common example: a grid-world robot where states are cells, actions are  
up/down/left/right, the move succeeds with probability 0.8 and slips sideways with 0.2,  
reaching the goal gives +1 and falling into a pit gives −1.  

Conclusion: An MDP describes a sequential decision problem using states, actions,  
transition probabilities, rewards and a discount factor; solving it means finding the  
policy that maximizes expected discounted reward.  

#### Q3. Explain the concept of Q-learning and describe how the Q-value update rule helps an agent learn an optimal policy. — 10 Marks

**Ans:**

Q-learning is a model-free, off-policy, value-based reinforcement-learning algorithm.  
It learns the action-value function Q(s, a) — the expected cumulative discounted  
reward of taking action a in state s and then acting optimally — without needing a  
model of the environment's transitions or rewards.  

Q-table: For small problems, Q-values are stored in a table with one row per state and  
one column per action, initialized (usually) to zero.  

| State | Up  | Down | Left | Right |
|-------|-----|------|------|-------|
| S1    | 0.2 | 0.5  | 0.0  | 0.8   |
| S2    | 0.6 | 0.1  | 0.3  | 0.4   |

Q-value update rule (based on the Bellman optimality equation):  
   Q(s, a) ← Q(s, a) + α [ r + γ · max\_a' Q(s', a') − Q(s, a) ]  
where  
   α = learning rate (0 < α ≤ 1): how much new information overrides old.  
   γ = discount factor: importance of future rewards.  
   r = reward received after taking action a in state s.  
   s' = next state.  
   r + γ max\_a' Q(s', a') = TD target (estimated return).  
   [TD target − Q(s, a)] = temporal-difference (TD) error.  

Algorithm:  
1. Initialize Q(s, a) = 0 for all states and actions.  
2. For each episode:  
   a) Start in an initial state s.  
   b) Repeat until s is terminal:  
   i)   Choose action a using ε-greedy on Q (explore/exploit).  
   ii)  Take action a; observe reward r and next state s'.  
   iii) Update Q(s, a) using the rule above.  
   iv)  s ← s'.  
3. Reduce ε over time. After training, the policy is π\*(s) = argmax\_a Q(s, a).  

```text
    [Observe s] → [Choose a (ε-greedy)] → [Act, get r and s'] → [Update Q(s,a)]
         ↑                                                             |
         +-------------------------- s ← s' ←--------------------------+
```

How the update rule leads to the optimal policy:  
1. Learning from experience: each update moves Q(s, a) a little towards a better  
   estimate (r + γ max Q(s', a')), correcting it by the TD error.  
2. Bootstrapping: the estimate of one state uses estimates of the next state, so  
   reward information propagates backwards from goal states to earlier states over  
   many episodes.  
3. Off-policy learning: the max over next actions means it learns the value of the  
   optimal (greedy) policy even while the agent explores with ε-greedy.  
4. Convergence: if every state-action pair is visited infinitely often and α decreases  
   suitably, Q-values converge to the optimal Q\*, and the greedy policy  
   argmax\_a Q\*(s, a) is optimal.  

Worked illustration: α = 0.5, γ = 0.9. Agent in state S1 takes "Right", gets r = 10,  
reaches S2 where max Q(S2, ·) = 0.6. Old Q(S1, Right) = 0.8.  
   New Q = 0.8 + 0.5 [10 + 0.9 × 0.6 − 0.8] = 0.8 + 0.5 × 9.74 = 5.67  
The value of "Right" in S1 increases, so the agent will prefer it in future.  

Limitations: Q-table becomes huge for large or continuous state spaces; learning can  
be slow. Solution: Deep Q-Network (DQN), which approximates Q with a neural network  
(used for Atari games), with experience replay and target networks.  

Applications: game playing, robot navigation, traffic signal control, resource  
allocation.  

Conclusion: Q-learning repeatedly updates Q-values using the reward plus the  
discounted best future value; over many episodes these values converge to the optimal  
action values, and choosing the action with the highest Q-value gives the optimal  
policy.  

#### Q4. Discuss the exploration versus exploitation dilemma and the strategies used to balance them. — 10 Marks

**Ans:**

In reinforcement learning, at every step the agent must decide:  
 - Exploitation: choose the action that currently seems best, to obtain high reward  
   now.  
 - Exploration: try other actions to gather information that may lead to better  
   rewards in the future.  

The dilemma: The agent cannot do both at the same time. If it only exploits, it may  
get stuck with a sub-optimal action because it never discovers better ones. If it  
only explores, it wastes time on poor actions and never benefits from what it has  
learned. The challenge is to explore enough to learn the environment while exploiting  
enough to collect high reward.  

Example: Restaurant choice — always going to your favourite restaurant (exploitation)  
means you may never discover a better one; always trying new ones (exploration) means  
many bad meals.  
Classic formal problem: the multi-armed bandit — choosing which of several slot  
machines to play to maximize total winnings.  

   Too much exploitation  ←——— balance ———→  Too much exploration  
   (stuck in local optimum)                  (wasted effort, low reward)  

Strategies to balance them:  

1. Greedy (baseline): always pick the action with the highest estimated value — no  
   exploration; usually sub-optimal.  

2. ε-greedy:  
   - With probability ε choose a random action, otherwise choose the best action.  
   - Simple and widely used (e.g. in Q-learning and DQN).  
   - Weakness: explores all non-best actions equally, even very bad ones.  

3. Decaying ε-greedy:  
   - Start with high ε (lots of exploration), reduce it over time  
`(ε = max(ε_min, ε × decay)).`  
   - Matches intuition: explore early when knowledge is poor, exploit later.  

4. Optimistic initial values:  
   - Initialize all Q-values to a high value. The agent tries every action because  
   each looks promising until experience lowers its estimate.  
   - Encourages systematic early exploration.  

5. Softmax (Boltzmann) exploration:  
   - Choose actions with probability proportional to their estimated value:  
`P(a) = e^(Q(a)/τ) / Σ_b e^(Q(b)/τ)`  
   - Temperature τ: high τ → nearly random (exploration); low τ → nearly greedy.  
   - Better actions are chosen more often, and very bad actions rarely.  

6. Upper Confidence Bound (UCB):  
   - Choose the action maximizing  Q(a) + c √( ln t / N(a) ),  
`where N(a) = number of times a was tried, t = total steps.`  
   - The bonus term is large for rarely tried actions (high uncertainty) — "optimism in  
   the face of uncertainty".  
   - Explores intelligently, with strong theoretical guarantees.  

7. Thompson sampling (Bayesian):  
   - Maintain a probability distribution of each action's reward; sample from each  
   distribution and choose the action with the highest sample.  
   - Naturally balances exploration by uncertainty; very effective in practice (e.g.  
   online advertising, A/B testing).  

8. Advanced methods: entropy regularization in policy-gradient methods, curiosity /  
   intrinsic-motivation rewards, noisy networks in deep RL.  

Comparison:  

| Strategy           | Idea                                | Advantage                   | Limitation                  |
|--------------------|-------------------------------------|-----------------------------|-----------------------------|
| ε-greedy           | Random action with prob. ε          | Simple                      | Uniform random exploration  |
| Decaying ε         | Reduce ε over time                  | Explore early, exploit late | Decay rate must be tuned    |
| Optimistic init.   | High initial Q values               | Systematic early exploration| Only early-stage effect     |
| Softmax            | Prob. ∝ exp(Q/τ)                    | Favors good actions         | τ must be tuned             |
| UCB                | Value + uncertainty bonus           | Smart, theoretical bounds   | Harder in large state spaces|
| Thompson sampling  | Sample from reward distributions    | Very efficient              | Needs probabilistic model   |

Applications where the balance matters: recommendation systems (show known popular  
items vs new items), online advertising, clinical trials, robotics, game AI.  

Conclusion: The exploration–exploitation dilemma is the trade-off between gaining new  
knowledge and using existing knowledge; strategies such as ε-greedy, decaying ε,  
softmax, UCB and Thompson sampling help the agent balance them to maximize long-term  
reward.  

## Module 11 — ML systems and deployment

### Short-answer questions

#### Q1. What is model serialization? — 2 Marks

**Ans:** Model serialization is the process of converting a trained ML model (its  
structure and learned parameters) into a file or byte format so that it can be  
stored, shared and loaded later for prediction without retraining.  
Examples: pickle / joblib (.pkl) for scikit-learn, .h5 / SavedModel for TensorFlow,  
.pt for PyTorch, ONNX (framework-independent format).  

#### Q2. What is model serving? — 2 Marks

**Ans:** Model serving is the process of making a trained model available to applications  
or users so they can send input data and receive predictions, usually through an API  
(REST/gRPC) running on a server.  
Tools: Flask/FastAPI, TensorFlow Serving, TorchServe, AWS SageMaker, KServe.  

#### Q3. Define data drift. — 2 Marks

**Ans:** Data drift (covariate shift) is a change over time in the statistical  
distribution of the input features in production compared with the training data,  
while the relationship between inputs and output may stay the same.  
Example: a loan model trained on applicants aged 25–40 now receives mostly applicants  
aged 50–65.  

#### Q4. Define concept drift. — 2 Marks

**Ans:** Concept drift is a change over time in the relationship between the input  
features and the target variable, i.e. P(Y | X) changes, so the patterns the model  
learned are no longer valid.  
Example: fraudsters change their techniques, so transactions that looked genuine are  
now fraudulent.  

#### Q5. What is explainability in machine learning? — 2 Marks

**Ans:** Explainability (explainable AI, XAI) is the ability to describe in  
human-understandable terms why a model made a particular prediction and which  
features influenced it. It builds trust, helps debugging and meets regulatory needs.  
Tools/methods: feature importance, SHAP, LIME, partial dependence plots.  

#### Q6. Differentiate between batch inference and real-time inference. — 5 Marks

**Ans:**

| Basis              | Batch inference                           | Real-time (online) inference              |
|--------------------|-------------------------------------------|-------------------------------------------|
| Meaning            | Predictions made for a large set of data  | Predictions made instantly for each       |
|                    | at scheduled intervals                    | request as it arrives                     |
| Trigger            | Schedule (hourly/daily/weekly)            | User or system request                    |
| Latency            | Minutes to hours acceptable               | Milliseconds required                     |
| Throughput         | Very high (many records at once)          | One / few records per request             |
| Infrastructure     | Batch jobs (Spark, Airflow, cron)         | Always-on API servers, load balancing     |
| Cost               | Cheaper, uses resources periodically      | Higher, servers always running            |
| Feature freshness  | Uses data up to last run                  | Uses the latest data                      |
| Examples           | Monthly churn scores, nightly product     | Fraud check during payment, chatbot,      |
|                    | recommendations, sales forecasts          | search ranking, ride-price estimation     |

#### Q7. Differentiate between data drift and concept drift with examples. — 5 Marks

**Ans:**

| Basis                | Data drift                                | Concept drift                              |
|----------------------|-------------------------------------------|--------------------------------------------|
| What changes         | Distribution of inputs P(X)               | Relationship between input and output      |
|                      |                                           | P(Y \| X)                                   |
| Target relationship  | Same                                      | Changes                                    |
| Detection            | Compare feature distributions (KS test,   | Monitor model performance (accuracy, error)|
|                      | PSI, KL divergence) — no labels needed    | — needs true labels                        |
| Example              | An e-commerce model trained on desktop    | During COVID-19, buying behaviour changed: |
|                      | users now gets mostly mobile users; a     | the same customer features no longer       |
|                      | house-price model sees larger houses      | predicted the same purchases; spam words   |
|                      |                                           | change over time                           |
| Remedy               | Retrain with new data, reweight samples   | Retrain/redesign model, use recent data,   |
|                      |                                           | online learning                            |

Both reduce model performance in production and require monitoring.  

#### Q8. Explain how bias can enter a machine learning model with a suitable example. — 5 Marks

**Ans:**

Bias in ML means the model produces systematically unfair or skewed results for  
certain groups. It can enter at several stages:  
1. Historical bias: the training data reflects past discrimination.  
   Example: An AI hiring tool trained on 10 years of resumes from a male-dominated  
   industry learned to rank resumes mentioning "women's" (e.g. "women's chess club")  
   lower.  
2. Sampling / representation bias: some groups are under-represented.  
   Example: Face recognition trained mostly on light-skinned faces has much higher  
   error rates for dark-skinned faces.  
3. Measurement bias: features or labels are measured differently across groups, or a  
   proxy is used. Example: using "past healthcare spending" as a proxy for "health  
   need" under-estimates the need of groups who had less access to healthcare.  
4. Label bias: human annotators' prejudices in labels.  
5. Proxy features: removing "gender" is not enough if "zip code" or "name" correlates  
   with it.  
6. Feedback loops: biased predictions influence future data (e.g. predictive  
   policing sending more patrols to the same areas).  
Mitigation: diverse and representative data, fairness metrics, bias audits, removing  
proxies, re-weighting, and human review.  

### Long-answer questions

#### Q1. Describe how a trained model is serialized and served in production, with a neat labelled diagram of a serving architecture. — 10 Marks

**Ans:**

After training and evaluation, a model must be saved and made available to  
applications. This involves serialization (saving) and serving (exposing predictions).  

1. Model serialization  
   - Save the trained model, along with the pre-processing steps (scaler, encoder),  
   ideally as one pipeline, so that the same transformations are applied during  
   prediction.  
   - Formats:  
   - pickle / joblib (.pkl, .joblib) — scikit-learn models.  
   - SavedModel / .h5 — TensorFlow/Keras.  
   - .pt / TorchScript — PyTorch.  
   - ONNX — framework-independent, optimized inference.  
   - PMML — XML-based standard.  
   - Example:

     ```python
     import joblib
     joblib.dump(pipeline, "churn_model.joblib")      # save
     model = joblib.load("churn_model.joblib")        # load
     ```

   - Version the model (v1, v2…) and store it with metadata (training data version,  
   metrics, hyperparameters) in a model registry (e.g. MLflow).  
   - Security note: only load pickle files from trusted sources, since unpickling can  
   execute code.  

2. Model serving  
   - The serialized model is loaded into a serving application that receives input,  
   applies pre-processing, runs the model and returns predictions.  
   - Approaches:  
   a) REST/gRPC API using Flask or FastAPI.  
   b) Dedicated serving systems: TensorFlow Serving, TorchServe, NVIDIA Triton.  
   c) Cloud platforms: AWS SageMaker, Google Vertex AI, Azure ML.  
   d) Batch scoring jobs, or embedded models on mobile/edge devices (TF Lite).  
   - Packaging: the API and model are packaged into a Docker container and deployed on  
   Kubernetes for scaling.  

Example FastAPI endpoint:

```python
@app.post("/predict")
def predict(data: Customer):
    X = pd.DataFrame([data.dict()])
    return {"churn_probability": float(model.predict_proba(X)[0, 1])}
```

Serving architecture diagram:  

```text
 +-----------+   +--------------+   +-----------------+   +----------------------+
 | Training  |-->| Serialized   |-->| Model registry  |-->| CI/CD: build Docker  |
 | pipeline  |   | model (.pkl, |   | (MLflow, S3)    |   | image with model+API |
 +-----------+   | ONNX)        |   | versions, meta  |   +----------+-----------+
                 +--------------+   +-----------------+              |
                                                                      v
 +--------+   HTTPS request   +-------------+     +--------------------------------+
 | Client |------------------>| API gateway |---->|  Load balancer                 |
 | (web / |<------------------| / Auth      |     +---+------------+-----------+---+
 |  app)  |   prediction JSON +-------------+         |            |           |
 +--------+                                    +------v---+ +------v---+ +-----v----+
                                               | Model    | | Model    | | Model    |
                                               | server 1 | | server 2 | | server 3 |
                                               | (FastAPI | | (Docker  | | replicas |
                                               |  +model) | |  pod)    | |  on K8s) |
                                               +----+-----+ +----+-----+ +----+-----+
                                                    |            |            |
                              +---------------------+-----+------+------------+
                              |                           |
                     +--------v--------+        +---------v-----------+
                     | Feature store / |        | Logging & monitoring|
                     | database        |        | (latency, errors,   |
                     +-----------------+        |  drift: Prometheus, |
                                                |  Grafana)           |
                                                +---------------------+
```

Request flow:  
1. A client sends input data (JSON) to the prediction endpoint.  
2. The API gateway authenticates the request; the load balancer routes it to one  
   model server.  
3. The server validates input, fetches extra features if needed, applies  
   pre-processing and runs the model.  
4. The prediction is returned and the input/output are logged.  
5. The monitoring system tracks latency, errors, prediction distribution and drift;  
   alerts trigger retraining.  

Deployment strategies: blue-green deployment, canary release (send 5% of traffic to  
the new model), shadow deployment (new model runs in parallel without affecting  
users), A/B testing.  

Good practices: keep training and serving pre-processing identical, version models,  
validate inputs, enable autoscaling, set up rollback, and monitor continuously.  

Conclusion: A model is serialized with its pre-processing into a versioned artifact,  
then served through a containerized API behind a load balancer, with logging and  
monitoring to keep predictions reliable in production.  

#### Q2. Compare batch and real-time inference and justify which is suitable for a fraud-detection system and for a monthly sales report. — 10 Marks

**Ans:**

Inference is the use of a trained model to make predictions on new data. It can be  
done in two main ways.  

1. Batch inference (offline)  
   - Predictions are computed for a large set of records at once on a schedule (e.g.  
   every night) and stored in a database or file for later use.  
   - Workflow:  
   Data warehouse → Scheduled job (Airflow/cron/Spark) → Load model → Predict all  
   records → Store results in DB/report → Dashboards/applications read results  
   - Features: high throughput, latency not critical, cheaper, easier to manage and  
   debug, can use complex models and large feature sets.  
   - Limitation: predictions can be stale; cannot react to events happening now.  

2. Real-time inference (online)  
   - Predictions are computed immediately when a request arrives, usually through an  
   API, and returned within milliseconds.  
   - Workflow:  
   Event / user request → API → Fetch latest features → Model → Prediction  
   (in < 100 ms) → Action taken immediately  
   - Features: low latency, uses the freshest data, supports instant decisions.  
   - Limitations: needs always-on, scalable infrastructure, higher cost, strict  
   latency limits restrict model complexity, harder to monitor.  
   - Variant: streaming inference (Kafka, Flink) processes continuous event streams.  

```text
        Batch:      [Data collected all day] ──(2 AM job)──▶ [Predictions for all] ──▶ [Stored]
        Real-time:  [Request] ──▶ [Model API] ──▶ [Prediction in ms] ──▶ [Immediate action]
```

Comparison:  

| Basis                 | Batch inference                       | Real-time inference                     |
|-----------------------|---------------------------------------|-----------------------------------------|
| Timing                | Scheduled                             | On demand, instant                      |
| Latency               | Minutes–hours                         | Milliseconds                            |
| Data volume per run   | Large                                 | Single record / small                   |
| Data freshness        | As of last run                        | Latest                                  |
| Infrastructure        | Batch jobs, data warehouse            | API servers, autoscaling, low-latency   |
|                       |                                       | feature store                           |
| Cost                  | Lower                                 | Higher                                  |
| Model complexity      | Can be heavy                          | Must be fast                            |
| Failure impact        | Job can be re-run                     | Directly affects users                  |
| Examples              | Reports, nightly recommendations,     | Fraud checks, search ranking, chatbots, |
|                       | credit-risk portfolio scoring         | ride pricing                            |

Fraud-detection system → Real-time inference  
Justification:  
1. A fraudulent card transaction must be detected before it is approved; the decision  
   is needed in the few hundred milliseconds of the payment process.  
2. Batch scoring the next morning would be too late — the money is already lost.  
3. The latest data (current location, amount, device, number of transactions in the  
   last minute) is essential and changes every second.  
4. The prediction leads to an immediate action: approve, block, or ask for OTP.  
(A batch process can still be used alongside it to re-score accounts and retrain  
the model.)  

Monthly sales report → Batch inference  
Justification:  
1. The report is needed only once a month; nobody needs the forecast in milliseconds.  
2. It involves predicting sales for all products/stores at once — a large-volume job  
   that batch processing handles efficiently.  
3. Running a scheduled job is cheaper than maintaining always-on servers.  
4. Complex models with many historical features can be used because latency does not  
   matter.  
5. Results can be validated before publishing to management dashboards.  

Conclusion: Real-time inference is chosen when decisions must be instant and based on  
the latest data, such as fraud detection; batch inference is chosen for periodic,  
large-volume predictions where latency does not matter, such as a monthly sales  
report.  

#### Q3. Explain how model performance and drift are monitored in production, and describe the actions taken when drift is detected. — 10 Marks

**Ans:**

A model's performance often degrades after deployment because real-world data changes  
over time. Monitoring tracks the model's health so problems are found early.  

What can go wrong:  
 - Data drift: input distribution P(X) changes (e.g. new customer segment).  
 - Concept drift: relationship P(Y | X) changes (e.g. fraud patterns change).  
   Types: sudden (COVID-19), gradual, seasonal/recurring.  
 - Data quality issues: missing values, wrong units, schema changes, broken pipelines.  
 - Training–serving skew: pre-processing in production differs from training.  

What is monitored:  
1. Operational (system) metrics: latency, throughput, error rate, CPU/memory usage,  
   uptime.  
2. Data quality: missing values, out-of-range values, schema/type checks, new  
   categories.  
3. Input feature drift — compare production feature distributions with training  
   (reference) data:  
   - Population Stability Index (PSI): PSI < 0.1 no change, 0.1–0.25 moderate,  
   > 0.25 significant drift.  
   - Kolmogorov–Smirnov (KS) test for numerical features.  
   - Chi-square test for categorical features.  
   - KL divergence / Jensen–Shannon distance, Wasserstein distance.  
4. Prediction (output) drift: change in the distribution of predicted values or  
   classes (e.g. fraud rate predicted jumps from 1% to 6%), useful when labels arrive  
   late.  
5. Model performance metrics (when ground-truth labels become available): accuracy,  
   precision, recall, F1, AUC, RMSE — compared with the baseline from validation.  
   Concept drift is detected mainly here.  
6. Fairness and business KPIs: performance across groups, conversion rate, revenue,  
   number of complaints.  

Monitoring architecture:  

```text
   Production requests → Model API → Prediction logs (inputs, outputs, timestamp)
        ↓                                         ↓
   Ground-truth labels (later) ─────→ Monitoring jobs (compare with reference data)
                                                  ↓
                            Dashboards (Grafana) + Alerts (email/Slack when
                            PSI > 0.25 or accuracy drops > 5%)
                                                  ↓
                                   Retraining pipeline / human review
```

Tools: Evidently AI, WhyLabs, Prometheus + Grafana, AWS SageMaker Model Monitor,  
Azure ML, Arize, MLflow.  

Actions taken when drift is detected:  
1. Investigate the cause (root-cause analysis):  
   - Is it a data pipeline bug (e.g. a feature now in rupees instead of thousands)?  
   → Fix the pipeline; no retraining needed.  
   - Is it genuine change in the real world? → proceed to model updates.  
   - Identify which features drifted and how much.  
2. Retrain the model on recent data (or a combination of old and new data, possibly  
   giving more weight to recent samples).  
   - Scheduled retraining (e.g. weekly) or trigger-based retraining (when drift  
   crosses a threshold).  
3. Re-engineer features or redesign the model if the concept has changed  
   significantly (new features, new algorithm).  
4. Validate the new model on recent hold-out data and compare it with the current  
   model (champion–challenger).  
5. Deploy safely using canary or shadow deployment, A/B testing, with rollback  
   capability.  
6. Temporary mitigation: fall back to a previous stable model or rule-based system,  
   adjust decision thresholds, or route uncertain cases to human review.  
7. Online / incremental learning for fast-changing environments (models update  
   continuously).  
8. Update the reference dataset and documentation after retraining, and continue  
   monitoring.  

Conclusion: Production models are monitored for system health, data quality, feature  
and prediction drift and actual performance; when drift is detected, the cause is  
investigated, and the model is fixed, retrained or redesigned, validated and  
redeployed safely.  

#### Q4. Discuss the ethical considerations in machine learning — bias, fairness and explainability — with suitable examples. — 10 Marks

**Ans:**

ML systems increasingly make decisions that affect people's lives — hiring, loans,  
healthcare, policing. Ethical ML ensures these systems are fair, transparent and  
accountable and do not cause harm.  

1. Bias  
   Bias is systematic error that leads to unfair outcomes for certain individuals or  
   groups.  
   Sources:  
   - Historical bias: data reflects past discrimination.  
   - Representation (sampling) bias: some groups are under-represented.  
   - Measurement bias: inaccurate or proxy features/labels.  
   - Algorithmic bias: model design or objective amplifies differences.  
   - Feedback loops: biased predictions create biased future data.  
   Examples:  
   - A recruiting tool trained on past resumes (mostly from men) learned to penalize  
   resumes containing the word "women's".  
   - Commercial face-analysis systems showed much higher error rates for darker-  
   skinned women than for lighter-skinned men because of unbalanced training data.  
   - A healthcare algorithm used past medical spending as a proxy for need and  
   under-estimated the needs of patients from groups with less access to care.  

2. Fairness  
   Fairness means the model's decisions do not unjustly discriminate based on  
   sensitive attributes such as gender, race, caste, religion, age or disability.  
   Common fairness definitions (metrics):  
   - Demographic parity: positive outcome rate is equal across groups  
   (e.g. equal loan approval rates).  
   - Equal opportunity: equal true-positive rate across groups (qualified people are  
   approved equally).  
   - Equalized odds: equal true-positive and false-positive rates across groups.  
   - Individual fairness: similar individuals get similar outcomes.  
   These definitions can conflict, so the appropriate one depends on context.  
   Example: The COMPAS recidivism tool used in US courts was found to have a higher  
   false-positive rate for Black defendants than for white defendants, even though its  
   overall accuracy was similar for both groups.  
   Techniques to improve fairness:  
   - Pre-processing: collect representative data, re-sample or re-weight, remove  
   proxies of sensitive attributes.  
   - In-processing: add fairness constraints or penalties to the training objective.  
   - Post-processing: adjust thresholds per group to equalize error rates.  
   - Regular bias audits with tools like IBM AI Fairness 360 and Fairlearn.  

3. Explainability (and transparency)  
   Explainability is the ability to understand and communicate why a model made a  
   prediction.  
   Why it matters:  
   - Trust: users and doctors need to know why a diagnosis was suggested.  
   - Accountability and legal rights: a rejected loan applicant has a right to know  
   the reasons (e.g. GDPR "right to explanation", credit regulations).  
   - Debugging: reveals reliance on spurious features (e.g. a pneumonia model that  
   learned to detect the hospital's X-ray machine marker instead of the disease).  
   - Detecting bias.  
   Methods:  
   - Inherently interpretable models: linear/logistic regression, decision trees.  
   - Global explanations: feature importance, partial dependence plots.  
   - Local explanations: LIME (local surrogate model), SHAP (Shapley values showing  
   each feature's contribution to one prediction), counterfactual explanations  
   ("loan would be approved if income were ₹5,000 higher").  
   Trade-off: complex models (deep learning, large ensembles) are often more accurate  
   but less interpretable.  

Other ethical considerations:  
 - Privacy: protecting personal data (consent, anonymization, differential privacy,  
   federated learning; laws like GDPR and India's DPDP Act 2023).  
 - Accountability: clear responsibility for model decisions; human-in-the-loop for  
   high-stakes decisions.  
 - Safety and robustness: resistance to adversarial attacks and failures.  
 - Transparency: documentation such as model cards and datasheets for datasets.  
 - Social impact: job displacement, misuse (deepfakes, surveillance).  

Summary:  

| Issue           | Concern                                 | Example                          | Remedy                           |
|-----------------|-----------------------------------------|----------------------------------|----------------------------------|
| Bias            | Skewed data or design harms groups      | Hiring tool penalizing women     | Representative data, audits      |
| Fairness        | Unequal outcomes/error rates            | Recidivism scores                | Fairness metrics & constraints   |
| Explainability  | Black-box decisions, no justification   | Unexplained loan rejection       | SHAP, LIME, interpretable models |

Conclusion: Ethical ML requires detecting and reducing bias, measuring and enforcing  
fairness, and making decisions explainable, supported by privacy protection,  
accountability and continuous auditing, so that ML systems are trustworthy and  
beneficial to all.  

## Module 12 — Applied problems and case studies

### Short-answer questions

#### Q1. What is a recommendation system? — 2 Marks

**Ans:** A recommendation system is an ML system that predicts a user's preferences and  
suggests relevant items (products, movies, songs, news) the user is likely to like,  
based on past behaviour, item features and the behaviour of similar users.  
Examples: Amazon "customers also bought", Netflix movie suggestions, YouTube  
recommendations. Types: collaborative filtering, content-based, hybrid.  

#### Q2. What is churn prediction? — 2 Marks

**Ans:** Churn prediction is the use of ML to identify customers who are likely to stop  
using a company's product or service (cancel a subscription, switch to a competitor)  
in a given future period. It is usually a binary classification problem  
(churn / not churn) and helps businesses take retention actions such as offers or  
discounts.  

#### Q3. What is credit scoring? — 2 Marks

**Ans:** Credit scoring is the process of estimating the creditworthiness of a borrower —  
the likelihood that they will repay a loan or default — using their financial and  
personal data (income, repayment history, existing debts). ML models such as logistic  
regression and gradient boosting produce a score or default probability used by banks  
to approve/reject loans and set interest rates. Example: CIBIL score in India.  

#### Q4. Differentiate between collaborative filtering and content-based filtering. — 5 Marks

**Ans:**

| Basis               | Collaborative filtering                   | Content-based filtering                  |
|---------------------|-------------------------------------------|------------------------------------------|
| Basis               | Behaviour of similar users / items        | Features of items and user's own profile |
|                     | (ratings, clicks, purchases)              |                                          |
| Idea                | "Users who liked what you liked also      | "You liked this item, so here are similar|
|                     | liked…"                                   | items"                                   |
| Data needed         | User–item interaction matrix              | Item attributes (genre, keywords, brand) |
| Item knowledge      | Not required                              | Required                                 |
| Cold start          | Problem for new users and new items       | Handles new items; new users still hard  |
| Diversity           | Can recommend surprising items            | Recommends items similar to past ones    |
|                     | (serendipity)                             | (over-specialization)                    |
| Sparsity            | Suffers when ratings are sparse           | Not affected                             |
| Methods             | User-based / item-based kNN, matrix       | TF-IDF, cosine similarity on item        |
|                     | factorization (SVD)                       | features                                 |
| Example             | Amazon "customers who bought this also    | Netflix suggesting another sci-fi movie  |
|                     | bought"                                   | after you watched one                    |

Hybrid systems combine both to overcome their limitations.  

#### Q5. Explain which evaluation metrics are suitable for a spam-detection system and why. — 5 Marks

**Ans:**

Spam detection is a binary classification problem that is usually imbalanced, and its  
two kinds of errors have different costs:  
 - False positive (FP): a genuine e-mail is sent to the spam folder — very costly (the  
   user may miss an important job offer or bill).  
 - False negative (FN): a spam e-mail reaches the inbox — annoying, but less harmful.  

Suitable metrics:  
1. Precision = TP / (TP + FP): the most important metric, because it measures how many  
   e-mails marked as spam are really spam; high precision keeps genuine mail out of the  
   spam folder.  
2. Recall = TP / (TP + FN): measures how much spam is caught; should also be  
   reasonably high.  
3. F1 score (or F-beta with β < 1 to give more weight to precision): balances precision  
   and recall in one number.  
4. ROC-AUC / PR-AUC: threshold-independent measures of how well the model separates  
   spam from ham; PR-AUC is more informative under imbalance.  
5. Confusion matrix and false positive rate: to see exactly how many genuine e-mails  
   are lost.  
Accuracy alone is not suitable: if only 10% of mails are spam, a model calling every  
mail "not spam" gets 90% accuracy while catching nothing.  
In practice, the threshold is set to keep precision very high (e.g. > 99%) while  
maximizing recall.  

### Long-answer questions

#### Q1. Design an end-to-end machine learning solution for spam detection, covering data collection, feature extraction, model choice and evaluation. — 10 Marks

**Ans:**

Problem: Automatically classify incoming e-mails (or SMS) as Spam or Ham (not spam).  
Type: binary text classification, typically imbalanced.  

Pipeline:  

```text
 [E-mail data] → [Pre-processing] → [Feature extraction] → [Model training]
      → [Evaluation & tuning] → [Deployment as filter] → [Monitoring & feedback]
            ↑__________________________ user "Report spam" feedback ______|
```

1. Data collection  
   - Sources: labelled e-mails from the organization's mail server, users' "Mark as  
   spam / Not spam" actions, public datasets (Enron spam, SpamAssassin, SMS Spam  
   Collection).  
   - Collect: subject, body, sender address, domain, links, attachments, headers  
   (IP, routing), time.  
   - Ensure privacy (anonymize personal information) and label quality.  
   - Check class distribution (e.g. 20% spam, 80% ham).  

2. Data pre-processing  
   - Remove HTML tags, decode text, lowercase.  
   - Replace URLs, numbers, e-mail addresses and currency with tokens (&lt;URL>, &lt;NUM>).  
   - Tokenization, stop-word removal, stemming/lemmatization ("winning" → "win").  
   - Remove duplicates; split data into train/validation/test (stratified, and  
   time-based if possible to mimic future e-mails).  

3. Feature extraction  
   a) Text features:  
   - Bag of Words (word counts).  
   - TF-IDF (Term Frequency – Inverse Document Frequency): gives higher weight to  
   words frequent in an e-mail but rare overall ("lottery", "winner").  
   - n-grams (e.g. "click here", "free money").  
   - Word embeddings (Word2Vec, GloVe) or transformer embeddings (BERT) for  
   semantic meaning.  
   b) Metadata / handcrafted features:  
   - Number of links, ratio of capital letters, number of "!" and "$" symbols.  
   - Sender reputation, domain age, mismatch between display name and address.  
   - Presence of attachments (e.g. .exe), SPF/DKIM authentication results.  
   - Time of sending, e-mail length.  

4. Model choice  
   - Baseline: Multinomial Naive Bayes — fast, works very well with word counts,  
   classic spam filter.  
   - Logistic regression / Linear SVM with TF-IDF — strong, fast, interpretable.  
   - Random Forest / XGBoost — combine text and metadata features.  
   - Deep learning (LSTM, BERT fine-tuning) — best accuracy for complex, evolving spam  
   but higher cost.  
   - Choice: Start with Naive Bayes as baseline, then a logistic regression / linear  
   SVM on TF-IDF + metadata; consider fine-tuned BERT if more accuracy is needed and  
   resources allow.  
   - Handle imbalance with class weights; tune hyperparameters (C, n-gram range,  
   vocabulary size) with stratified k-fold cross-validation using a Pipeline.  

5. Evaluation  
   - Key metric: Precision (avoid marking genuine e-mails as spam), plus Recall,  
   F1 / F-beta, PR-AUC, ROC-AUC and the false positive rate.  
   - Confusion matrix to examine errors.  
   - Choose a decision threshold that keeps precision very high (e.g. 99%+).  
   - Error analysis: inspect misclassified e-mails to improve features.  
   - Final evaluation on an untouched test set.  

6. Deployment  
   - Serialize the full pipeline (pre-processing + vectorizer + model).  
   - Integrate as a real-time service in the mail server: every incoming e-mail is  
   scored before delivery → Inbox / Spam folder / quarantine.  
   - Combine with rule-based filters (blacklists, authentication checks).  
   - Low latency required (milliseconds per e-mail).  

7. Monitoring and maintenance  
   - Spammers constantly change tactics (concept drift): new words, image-based spam,  
   misspellings ("fr3e").  
   - Monitor spam rate, user "Not spam" reports (false positives) and "Report spam"  
   (false negatives).  
   - Use user feedback as new labels and retrain regularly (e.g. weekly).  
   - Protect against adversarial attacks.  

Conclusion: An end-to-end spam detection system collects labelled e-mails, cleans the  
text, extracts TF-IDF and metadata features, trains models like Naive Bayes or  
logistic regression, evaluates mainly with precision and recall, deploys the model in  
real time and keeps improving it through user feedback.  

#### Q2. Explain the working of a recommendation system and discuss the challenges involved in building one. — 10 Marks

**Ans:**

A recommendation system predicts which items a user is likely to prefer and presents  
a personalized ranked list. It increases user engagement and sales (e.g. a large part  
of what people watch on Netflix comes from recommendations).  

Input data:  
 - Explicit feedback: ratings (1–5 stars), likes, reviews.  
 - Implicit feedback: clicks, views, watch time, purchases, add-to-cart, search history.  
 - User attributes: age, location; item attributes: genre, brand, price, description.  

User–item matrix (ratings; ? = unknown, to be predicted):  

| Movie A | Movie B | Movie C | Movie D |

```text
   User 1  |    5    |    4    |    ?    |    1    |
   User 2  |    4    |    ?    |    4    |    1    |
   User 3  |    1    |    1    |    ?    |    5    |
```

Working — main approaches:  

1. Content-based filtering  
   - Represent each item by its features (genre, actors, keywords using TF-IDF).  
   - Build a user profile from the features of items the user liked.  
   - Recommend items most similar to the profile (cosine similarity).  
   - Example: you watched sci-fi movies → recommend other sci-fi movies.  

2. Collaborative filtering (CF)  
   a) User-based CF: find users similar to the target user (e.g. by cosine or Pearson  
   similarity of ratings) and recommend items they liked.  
   In the table, User 2 is similar to User 1 (both liked A, disliked D), so Movie C  
   (rated 4 by User 2) is recommended to User 1.  
   b) Item-based CF: find items similar to those the user liked, based on who rated  
   them ("people who bought X also bought Y") — used by Amazon.  
   c) Model-based CF — Matrix factorization (SVD, ALS): decompose the rating matrix  
`R ≈ U × Vᵀ into user and item latent-factor vectors; predicted rating =`  
   dot product of user and item vectors. Popularized by the Netflix Prize.  

3. Hybrid systems  
   - Combine content-based and collaborative methods (e.g. weighted, switching, or a  
   single model using both features) to reduce their individual weaknesses.  

4. Deep learning approaches  
   - Neural collaborative filtering, two-tower models (user tower and item tower  
   embeddings), sequence models for session-based recommendations.  

Typical industrial architecture (two stages):  

```text
   [All items (millions)] → [Candidate generation: CF / embeddings → ~500 items]
       → [Ranking model (e.g. gradient boosting / deep model) using user, item and
          context features → top 10] → [Re-ranking: diversity, business rules]
       → [Shown to user] → [User feedback: clicks/purchases] → back to training data
```

Evaluation:  
 - Offline: RMSE/MAE (rating prediction), Precision@K, Recall@K, MAP, NDCG, hit rate.  
 - Online: A/B tests measuring click-through rate, conversion, watch time, retention.  

Challenges:  
1. Cold-start problem: new users (no history) and new items (no ratings) cannot be  
   handled by CF. Solutions: content-based features, popular items, onboarding  
   questionnaires.  
2. Data sparsity: most users rate very few items, so the user–item matrix is mostly  
   empty, making similarity estimates unreliable.  
3. Scalability: millions of users and items; computing similarities and serving  
   recommendations in real time is expensive (needs approximate nearest neighbour  
   search, distributed computing).  
4. Popularity bias: popular items get recommended more and become even more popular;  
   niche ("long-tail") items are ignored.  
5. Filter bubble / lack of diversity: users keep seeing similar content; need for  
   diversity, novelty and serendipity.  
6. Changing user preferences (temporal dynamics): interests change over time and with  
   context (time of day, device).  
7. Implicit feedback is noisy: a click does not always mean the user liked the item.  
8. Evaluation difficulty: offline metrics do not always match real user satisfaction;  
   online A/B tests are needed.  
9. Privacy: uses personal behavioural data; must comply with data-protection laws.  
10. Manipulation: fake ratings and reviews (shilling attacks).  
11. Feedback loops: the system influences the data it later learns from.  

Applications: e-commerce (Amazon, Flipkart), streaming (Netflix, Spotify, YouTube),  
social media feeds, news, online learning platforms, job portals.  

Conclusion: Recommendation systems use content-based, collaborative or hybrid  
techniques on user–item data to produce personalized rankings; building them involves  
handling cold start, sparsity, scalability, bias, diversity and privacy.  

#### Q3. Describe how a churn-prediction model is built for a telecom company, and justify the choice of algorithm and evaluation metric. — 10 Marks

**Ans:**

Problem: Predict which telecom customers are likely to leave (port out or cancel  
their connection) in the next 30 days, so the retention team can offer them  
incentives. Acquiring a new customer costs much more than retaining an existing one.  
Type: binary classification (Churn = 1, Not churn = 0), imbalanced (typically  
15–25% churners).  

Steps:  

1. Define churn and the prediction window  
   - Churn = customer disconnects or ports out within the next 30 days.  
   - Features use data up to the prediction date only (to avoid leakage).  

2. Data collection  
   - Customer profile: age, location, tenure (months with company).  
   - Account/plan: contract type (prepaid/postpaid, monthly/yearly), plan type, monthly  
   charges, total charges, payment method.  
   - Usage: call minutes, data usage, SMS, recharge frequency, roaming.  
   - Service quality: dropped calls, network complaints.  
   - Customer service: number of complaints, support calls, unresolved tickets.  
   - Billing: late payments, bill shocks.  

3. Data preparation and feature engineering  
   - Handle missing values (e.g. median for charges), remove duplicates.  
   - Encode categorical variables (one-hot for contract type, payment method).  
   - Scale numerical features if using linear models.  
   - Create features: change in usage over last 3 months (drop in data usage is a  
   strong churn sign), average recharge amount, complaints per month, days since last  
   recharge, ratio of charges to usage, number of services subscribed.  
   - Exploratory analysis: e.g. month-to-month contracts and high complaints show  
   high churn.  

4. Splitting and imbalance handling  
   - Time-based or stratified split (train 70%, validation 15%, test 15%).  
   - Handle imbalance with class weights or SMOTE (only on training data).  

5. Model building  
   - Baseline: Logistic regression — interpretable (coefficients show churn drivers).  
   - Decision tree — easy to explain rules.  
   - Random Forest and Gradient Boosting (XGBoost / LightGBM) — usually best accuracy  
   on tabular data.  
   - Tune hyperparameters using cross-validation (random search / Bayesian  
   optimization).  

6. Evaluation  
   - Metrics: Recall, Precision, F1, ROC-AUC, PR-AUC, lift/gain charts.  
   - Choose a threshold based on retention campaign capacity and costs.  

7. Interpretation and deployment  
   - Use feature importance / SHAP to identify why each customer is likely to churn  
   (e.g. "high complaints + contract ending").  
   - Deploy as a batch job (weekly scoring of all customers) → list of high-risk  
   customers sent to the CRM / retention team with reasons.  
   - Monitor performance and retrain periodically (plans and competitor offers change).  

```text
   [Customer data] → [Feature engineering] → [XGBoost model] → [Churn probability +
   SHAP reasons] → [High-risk list to retention team] → [Offers / calls] → [Outcome
   feedback for retraining]
```

Justification of algorithm:  
 - Gradient boosting (XGBoost/LightGBM) is chosen as the main model because:  
   1. Telecom data is tabular with mixed numerical and categorical features, where  
   boosted trees typically give the highest accuracy.  
   2. Captures non-linear relationships and interactions (e.g. short tenure AND high  
   monthly charges → high churn).  
   3. Handles missing values and imbalance (scale\_pos\_weight) and needs little scaling.  
   4. Provides feature importance, and SHAP gives per-customer explanations, which the  
   business needs to design retention offers.  
 - Logistic regression is kept as an interpretable baseline; if its performance is  
   close, its simplicity may be preferred.  

Justification of evaluation metric:  
 - Accuracy is not suitable: with 20% churners, predicting "no churn" for everyone gives  
   80% accuracy but no value.  
 - Recall is the key metric: missing a churner (false negative) means losing a customer  
   and their future revenue, which is costly.  
 - Precision also matters: false positives waste retention budget (discounts given to  
   customers who would have stayed). So F1 score or a cost-based metric is used to  
   balance them.  
 - ROC-AUC / PR-AUC measure overall ranking ability, and lift (e.g. top 10% of scored  
   customers contain 3× more churners than average) shows business value, since the  
   retention team can contact only a limited number of customers.  

Conclusion: A telecom churn model is built by defining churn, collecting usage,  
billing and service data, engineering behavioural features, training gradient  
boosting with imbalance handling, evaluating mainly with recall, F1, PR-AUC and lift,  
and deploying it as a periodic batch scoring system with explanations for the  
retention team.  

#### Q4. Discuss the design of a credit-scoring system, including the handling of imbalanced data, explainability and fairness requirements. — 10 Marks

**Ans:**

Objective: Predict the probability that a loan applicant will default (fail to repay)  
within a certain period (e.g. 12 months), and use it to approve/reject loans, set  
credit limits and interest rates.  
Type: binary classification (Default = 1, Non-default = 0), highly imbalanced and  
highly regulated.  

System design:  

1. Data collection  
   - Applicant details: age, income, employment type and years, education, residence.  
   - Credit history (credit bureau, e.g. CIBIL): past loans, repayment history, number  
   of late payments, credit utilization, number of recent enquiries.  
   - Financials: existing debts, debt-to-income ratio, bank statements, savings.  
   - Loan details: amount, tenure, purpose, collateral.  
   - Alternative data (with consent): utility bill payments, mobile recharge patterns —  
   useful for applicants without credit history.  

2. Data preparation and feature engineering  
   - Clean data, handle missing values, cap outliers.  
   - Create features: debt-to-income ratio, loan-to-value ratio, number of defaults in  
   last 24 months, average credit utilization, income stability.  
   - Weight of Evidence (WoE) binning and Information Value (IV) are traditionally used  
   for selecting and transforming features in scorecards.  
   - Ensure features are available at application time (avoid leakage, e.g. do not use  
   "collection calls").  

3. Handling imbalanced data (defaults are often only 2–10%)  
   - Use stratified sampling and stratified cross-validation.  
   - Class weighting / cost-sensitive learning — default (FN) costs much more than  
   rejecting a good customer (FP): a defaulted loan loses the principal, while a  
   rejected good customer loses only interest income.  
   - Oversampling (SMOTE) or undersampling applied only to training data, if needed.  
   - Choose the decision threshold using expected profit/loss rather than 0.5.  
   - Evaluate with ROC-AUC, Gini coefficient (= 2·AUC − 1), KS statistic, precision,  
   recall, PR-AUC — not accuracy.  
   - Address reject inference: the training data includes only approved applicants, so  
   the model never sees outcomes of rejected ones.  

4. Model choice  
   - Logistic regression scorecard: industry standard; coefficients converted into  
   score points (e.g. 300–900); highly interpretable and accepted by regulators.  
   - Gradient boosting (XGBoost/LightGBM): higher accuracy, captures non-linearities;  
   used with explainability tools and monotonic constraints (e.g. higher income  
   should never increase risk).  
   - Often a champion (scorecard) vs challenger (boosting) comparison is made.  
   - Calibrate probabilities (Platt scaling / isotonic) so a predicted 5% default  
   probability really means about 5%.  

5. Explainability requirements  
   - Regulations require banks to explain credit decisions to customers and regulators  
   (e.g. adverse action notices — reasons for rejection; RBI guidelines; GDPR).  
   - Methods:  
   - Interpretable models (logistic regression scorecards, shallow trees).  
   - SHAP values to show each feature's contribution to an individual decision.  
   - Reason codes: top factors for rejection, e.g. "high credit utilization",  
   "recent missed payments".  
   - Counterfactual explanations: "the loan would be approved if the debt-to-income  
   ratio were below 40%".  
   - Global explanations: feature importance, partial dependence plots.  
   - Model documentation (model cards), validation by an independent model-risk team,  
   and audit trails of every decision.  

6. Fairness requirements  
   - Credit decisions must not discriminate on protected attributes: gender, religion,  
   caste, race, marital status, etc. (fair lending laws).  
   - Do not use protected attributes as features, and check for proxies (pin code,  
   name, certain spending categories) that indirectly encode them.  
   - Measure fairness across groups: approval rate (demographic parity), true-positive  
   rate (equal opportunity), false-positive/negative rates (equalized odds),  
   disparate impact ratio (e.g. approval rate of group A / group B ≥ 0.8).  
   - Mitigation: re-weighting data, fairness-constrained training, threshold  
   adjustment, and removing biased features.  
   - Regular fairness audits and human review for borderline cases; allow applicants  
   to appeal.  

7. Deployment and monitoring  
   - Real-time scoring API for online loan applications; batch scoring for credit-limit  
   reviews.  
   - Monitor population stability (PSI), default rates by score band, AUC/Gini over  
   time, and fairness metrics.  
   - Retrain when economic conditions change (e.g. recession causes concept drift).  
   - Secure data handling and privacy (encryption, consent, data minimization).  

```text
   [Application + bureau data] → [Feature engineering & validation] → [Scoring model
   (LR scorecard / XGBoost)] → [Default probability → credit score] → [Decision rules:
   approve / reject / manual review + interest rate] → [Reason codes to customer]
        ↓
   [Monitoring: PSI, AUC, default rates, fairness metrics] → [Retraining & audits]
```

Conclusion: A credit-scoring system predicts default risk from applicant and credit  
history data; it must handle heavy class imbalance with cost-sensitive learning and  
proper metrics, provide clear explanations for every decision, ensure fairness across  
protected groups, and be continuously monitored and audited.  

#### Q5. Describe the steps of designing an end-to-end machine learning pipeline for a given business problem with a neat labelled diagram. — 10 Marks

**Ans:**

An end-to-end ML pipeline is the complete, repeatable sequence of steps that converts  
a business problem into a deployed, monitored ML solution. Example business problem  
used: "An e-commerce company wants to predict which orders will be returned."  

Diagram:  

```text
 +----------------+   +---------------+   +----------------+   +------------------+
 | 1. Business    |-->| 2. Data       |-->| 3. Data        |-->| 4. EDA & Feature |
 | problem &      |   | collection &  |   | cleaning &     |   | engineering      |
 | ML framing     |   | ingestion     |   | validation     |   |                  |
 +----------------+   +---------------+   +----------------+   +--------+---------+
                                                                         |
 +----------------+   +---------------+   +----------------+   +--------v---------+
 | 8. Deployment  |<--| 7. Model      |<--| 6. Evaluation  |<--| 5. Model         |
 | (API / batch)  |   | registry &    |   | & tuning       |   | training &       |
 |                |   | versioning    |   | (CV, metrics)  |   | selection        |
 +-------+--------+   +---------------+   +----------------+   +------------------+
         |
 +-------v--------+   +--------------------------+
 | 9. Monitoring  |-->| 10. Feedback & retraining|-----> back to step 2 (new data)
 | (drift, KPIs)  |   | (CI/CD/CT automation)    |
 +----------------+   +--------------------------+
```

Steps:  

1. Understand the business problem and frame it as an ML problem  
   - Goal: reduce return costs by flagging high-risk orders (e.g. to verify size or  
   restrict cash-on-delivery).  
   - ML formulation: binary classification (Returned = 1 / Not = 0).  
   - Define success: business KPI (reduction in returns, cost saved) and ML metric  
   (recall, precision, AUC); constraints (prediction at checkout in < 200 ms).  
   - Check if ML is needed and data is available.  

2. Data collection and ingestion  
   - Sources: order database, customer history, product catalogue, payment method,  
   delivery data, past return records.  
   - Build automated data pipelines (ETL) into a data warehouse/lake.  

3. Data cleaning and validation  
   - Handle missing values, duplicates, outliers, inconsistent formats.  
   - Validate schema and ranges (e.g. with Great Expectations).  
   - Split data into train/validation/test (time-based to mimic the future).  

4. Exploratory data analysis (EDA) and feature engineering  
   - Analyse distributions, correlations, return rate by category, payment method.  
   - Create features: customer's past return rate, product return rate, size ordered  
   vs usual size, cash-on-delivery flag, discount percentage, delivery time.  
   - Encode categories, scale numerical features, select features.  
   - Store reusable features in a feature store so training and serving use the same  
   logic.  

5. Model training and selection  
   - Train baseline (logistic regression) and stronger models (random forest, XGBoost).  
   - Handle class imbalance (class weights).  
   - Use a single Pipeline object (pre-processing + model) to avoid leakage.  
   - Track experiments (parameters, metrics) with MLflow.  

6. Evaluation and hyperparameter tuning  
   - k-fold cross-validation; tune with grid/random search or Bayesian optimization.  
   - Evaluate on the held-out test set with business-relevant metrics; perform error  
   analysis, fairness checks and explainability (SHAP).  
   - Compare with the baseline and business requirements before approval.  

7. Model registry and versioning  
   - Save (serialize) the approved model with its version, data version, metrics and  
   documentation (model card) in a model registry.  

8. Deployment  
   - Real-time: package model in a Docker container with a FastAPI/Flask endpoint,  
   deploy on Kubernetes/cloud; integrate with the checkout service.  
   - Or batch: schedule daily scoring jobs.  
   - Use canary/A-B deployment and keep a rollback option.  

9. Monitoring  
   - System metrics: latency, errors, throughput.  
   - Data and prediction drift (PSI, KS test), model performance once actual returns  
   are known, and business KPIs (return rate, cost saved).  
   - Alerts and dashboards (Prometheus, Grafana, Evidently).  

10. Feedback loop and retraining (MLOps)  
   - Collect new labelled outcomes; retrain on schedule or when drift is detected.  
   - Automate with CI/CD/CT (continuous training) pipelines (Airflow, Kubeflow,  
   GitHub Actions), with tests for data, code and model.  

Key design principles:  
 - Reproducibility (version data, code and models).  
 - Automation of repetitive steps.  
 - Avoiding data leakage and training–serving skew.  
 - Scalability, security, privacy and fairness.  
 - Close collaboration with business stakeholders throughout.  

Conclusion: An end-to-end ML pipeline moves from business understanding through data  
collection, preparation, feature engineering, training, evaluation, deployment and  
monitoring, with a feedback loop for retraining, so that the ML solution keeps  
delivering business value reliably over time.  

---

*End of answers*
