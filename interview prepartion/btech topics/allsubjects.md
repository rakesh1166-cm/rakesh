# B.TECH CSE - SUBJECT-WISE INTERVIEW QUESTIONS

Subjects:
1. Programming, OOP & Data Structures ........ Q1  - Q6
2. Algorithms & Complexity ................... Q7  - Q11
3. Operating Systems ......................... Q12 - Q16
4. DBMS, SQL & Transactions .................. Q17 - Q22
5. Computer Networks & Security .............. Q23 - Q27
6. Theory of Computation, Compilers & COA .... Q28 - Q32
7. Software Engineering & System Design ...... Q33 - Q37
8. Mathematics, AI, ML & Data Science ........ Q38 - Q47
9. Allied Topics, Teaching & Research ........ Q48 - Q50
10. Data Science .............................. Q51 - Q65
11. Machine Learning .......................... Q66 - Q81
12. Deep Learning ............................. Q82 - Q97

Additional topics (separate folders under "btech topics", each with its own
- **Q1.** . numbering and its own questions/mcq/revisions files - not part of the

continuous Q1-Q97 numbering above):
13. Cloud Computing ........................... own Q1 - Q20 folder: "cloud computing/cloude-computing questions.txt"
14. Distributed Computing ..................... own Q1 - Q20 folder: "distributed system/distributed-computing questions.txt"
15. Quantum Computing ......................... own Q1 - Q26 folder: "quantum computing/quantum-computing questions.txt"
16. Software Testing & Site Reliability Eng. (SRE) own Q1 - Q24 (two sections) folder: "software testing and reliability -SRE/software testing questions.txt"
17. Agentic AI .................................. own Q1 - Q20 folder: "agentic ai/agentic-ai questions.txt"
18. Data Engineering .............................. own Q1 - Q20 folder: "data engineering/data-engineering questions.txt"
19. Software Architecture and System Design ....... own Q1 - Q20 folder: "software architecture and system design/software-architecture-and-system-design questions.txt"

## SUBJECT 1: PROGRAMMING, OOP AND DATA STRUCTURES

- **Q1.** Explain encapsulation, abstraction, inheritance, and polymorphism using a bank account or payment system. Show a short code example of runtime polymorphism.

- **Q2.** Differentiate compile-time errors, runtime exceptions, and logical errors. Give a code example of each and explain how you would diagnose it.

- **Q3.** Compare arrays and linked lists. Explain the time complexity of indexed access, search, insertion, and deletion, including the case where you already have a reference to the insertion point.

- **Q4.** Explain stacks and queues. Show how a stack checks balanced parentheses and how a queue supports breadth-first search.

- **Q5.** Explain hashing. Insert 10, 17, 24, 31 into a hash table of size 7 using h(k) = k % 7. Show how linear probing and separate chaining handle the collisions.

- **Q6.** Construct a binary search tree by inserting 50, 30, 70, 20, 40, 60, 80. Give its inorder, preorder, and postorder traversals, then show how to delete 50.

---------- Subject 1: frequently asked follow-up questions ----------

Answered in "prog,oop and data-structure.txt":

Q1 - FAQ 1.1  Polymorphism means the same method performs differently on different objects. On what basis does it behave differently, and why do we need it to behave differently?

Q1 - FAQ 1.2  What are method overloading and method overriding? How does each one behave differently? Give real-life examples.

Q1 - FAQ 1.3  What are the advantages of encapsulation, abstraction, inheritance, and polymorphism? Connect each with a real-life example.

Q1 - FAQ 1.4  What is the difference between a class and an object? What is a constructor?

Q1 - FAQ 1.5  What is the difference between an abstract class and an interface?

Q1 - FAQ 1.6  Why does Python not support method overloading directly? How do you achieve it?

Q2 - FAQ 2.1  What is exception handling? Explain try, except, else, and finally with an example.

Q3 - FAQ 3.1  Why do we need arrays and linked lists? Connect with real-life examples.

Q3 - FAQ 3.2  What is the difference between an array and a linked list, and which one should be used when?

Q3 - FAQ 3.3  What is the difference between static and dynamic memory allocation?

Q4 - FAQ 4.1  When and why do we need a stack and a queue? Connect with real-life examples.

Q4 - FAQ 4.2  Why is only a queue used for BFS? Why not a stack?

Q5 - FAQ 5.1  When do we need hashing? Connect with real-life examples.

Q5 - FAQ 5.2  How and when is hashing needed for security purposes?

Q6 - FAQ 6.1  When is a BST needed? Connect with real-life examples.

Q6 - FAQ 6.2  Why do we need to learn BST?

## SUBJECT 2: ALGORITHMS AND COMPLEXITY

- **Q7.** Explain Big-O, Big-Omega, and Big-Theta. Derive the complexity of a nested loop in which the inner loop doubles its counter on every iteration.

- **Q8.** Trace merge sort on [8, 3, 5, 1, 4]. Write its recurrence and derive its time and auxiliary space complexity.

- **Q9.** Compare quicksort and merge sort with respect to worst-case time, memory, and stability. State which you would choose for sorting a file larger than RAM and explain why.

- **Q10.** Compare BFS and DFS using a graph. Explain which finds a shortest path in an unweighted graph and how DFS can detect a cycle in a directed graph.

- **Q11.** Explain Dijkstra's algorithm. Trace it from A using edges A->B=4, A->C=1, C->B=2, B->D=1, and C->D=5. Explain why negative edge weights can invalidate the method.

---------- Subject 2: frequently asked follow-up questions ----------

Answered in "algorith complexity.txt":

Q7 - FAQ 7.1  Why do we need to learn Big-O and Big-Omega? Why are they important from a programming perspective?

Q7 - FAQ 7.2  What is the difference between Big-O, Big-Omega, and Big-Theta? (tabular)

Q7 - FAQ 7.3  What are the common time complexities, and how fast do they grow?

Q7 - FAQ 7.4  In Python we use lists, dictionaries, sets, list comprehensions, for loops, and many more. What is the time complexity of each common operation?

Q7 - FAQ 7.5  Which Python code should we USE and which should we AVOID while coding, from a time-complexity point of view? (tabular)

Q7 - FAQ 7.6  In one table: which Python data structure / data type should we use to improve performance, and what is its time complexity?

More frequently asked questions (not yet answered):

**FAQ 2.1** -- What is an algorithm? What are the characteristics of a good algorithm?

**FAQ 2.3** -- Explain best, average, and worst case using linear search.

**FAQ 2.4** -- Compare divide and conquer, greedy, and dynamic programming with one example each.

**FAQ 2.5** -- Why is binary search O(log n)? What is its precondition?

**FAQ 2.6** -- What is a stable sort, and why does stability matter?

**FAQ 2.7** -- Compare recursion and iteration. What causes a stack overflow?

**FAQ 2.8** -- When would you use Bellman-Ford instead of Dijkstra?

**FAQ 2.9** -- Explain P, NP, and NP-complete in simple words.

## SUBJECT 3: OPERATING SYSTEMS

- **Q12.** Explain processes and threads. Draw a process-state diagram showing ready, running, and waiting states, with the events that cause each transition.

- **Q13.** Explain the four necessary conditions for deadlock using two transactions that acquire locks in opposite order. Compare prevention, avoidance, and detection.

- **Q14.** Compare FCFS, SJF, and Round Robin. For processes P1=5, P2=3, and P3=1 with arrival time 0, draw the Gantt charts and calculate average waiting time. Use quantum 2 for Round Robin and initially queue processes in P1, P2, P3 order.

- **Q15.** Explain paging, virtual memory, page faults, and thrashing. What happens from the moment a program accesses a page that is absent from RAM?

- **Q16.** Solve the producer-consumer problem with a bounded buffer using semaphores. Explain the roles of empty, full, and mutex.

---------- Subject 3: frequently asked follow-up questions ----------

Answered in "operating systems.txt":

Q12 - FAQ 12.1  From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?

Q12 - FAQ 12.2  What are the considerations and precautions while handling processes and threads?

Q12 - FAQ 12.3  While coding, how do process state transitions actually happen?

Q12 - FAQ 12.4  How do training an ML model and image processing keep the CPU busy all the time? (Why are they CPU-bound?)

Q13 - FAQ 13.1  To prevent deadlock, must we break all 4 conditions, or is breaking just one condition enough?

Q15 - FAQ 15.1  While coding, how does our program affect paging and virtual memory?

Q15 - FAQ 15.2  In what scenarios do we need virtual memory?

Q15 - FAQ 15.3  When does thrashing happen? Connect with real life and with programming / coding cases.

Q15 - FAQ 15.4  In virtual memory, how does the OS decide which program (data) is not needed and should be moved to disk? For example, on a server running many products/services, how does it decide what to transfer?

More frequently asked questions (not yet answered):

**FAQ 3.1** -- What is an operating system? List its main functions.

**FAQ 3.2** -- What is the difference between a program, a process, and a thread?

**FAQ 3.3** -- What is context switching, and why is it costly?

**FAQ 3.4** -- What is the difference between a mutex and a semaphore?

**FAQ 3.5** -- What is a race condition and a critical section?

**FAQ 3.6** -- What is the difference between starvation and deadlock? How does aging help?

**FAQ 3.7** -- Explain internal and external fragmentation. Compare paging and segmentation.

**FAQ 3.8** -- Compare FIFO, LRU, and Optimal page replacement. What is Belady's anomaly? (LRU / FIFO / Optimal partly covered in Q15 - FAQ 15.4 above)

**FAQ 3.9** -- Explain the Banker's algorithm with a simple example.

**FAQ 3.10** -- What is deadlock (simple definition)? What does Peterson's solution say, and how do its turn and flag variables guarantee mutual exclusion between two processes?

**FAQ 3.11** -- What is paging? Walk through, step by step, how the OS handles a page fault from the moment a program accesses a missing page.

**FAQ 3.12** -- Compare disk scheduling algorithms - FCFS, SSTF, SCAN, C-SCAN, and LOOK - with a worked seek-time example on a sample request queue.

**FAQ 3.13** -- What are the different types of operating systems - batch, multiprogramming, time-sharing, multitasking, distributed, real-time, and embedded?

**FAQ 3.14** -- What is a system call? Explain its types (process control, file management, device management, information maintenance, and communication) with examples.

**FAQ 3.15** -- Compare monolithic and microkernel architectures. What is the difference between user mode and kernel mode?

**FAQ 3.16** -- Compare shared memory and message passing as inter-process communication (IPC) methods.

**FAQ 3.17** -- What is a binary semaphore versus a counting semaphore? Explain the wait() and signal() operations.

**FAQ 3.18** -- Explain the Dining Philosophers problem and the Readers-Writers problem.

**FAQ 3.19** -- Compare preemptive and non-preemptive scheduling. What is the convoy effect in FCFS?

**FAQ 3.20** -- Explain Priority Scheduling, Multilevel Queue scheduling, and Multilevel Feedback Queue scheduling.

**FAQ 3.21** -- Differentiate long-term, short-term, and medium-term schedulers. What does a dispatcher do?

**FAQ 3.22** -- Explain memory allocation strategies - first fit, best fit, and worst fit - and how each relates to internal and external fragmentation.

**FAQ 3.23** -- What is a TLB (Translation Lookaside Buffer)? How does it speed up address translation, and what is the TLB hit/miss ratio?

**FAQ 3.24** -- Explain file allocation methods - contiguous, linked, and indexed allocation.

**FAQ 3.25** -- Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one solves.

**FAQ 3.26** -- Explain deadlock detection using a resource-allocation graph / wait-for graph, and the strategies used for deadlock recovery.

## SUBJECT 4: DBMS, SQL AND TRANSACTIONS

- **Q17.** Draw an ER diagram for a college course-registration system with students, courses, and enrollments. Identify cardinalities and map the relationships to relational tables.

- **Q18.** Explain 1NF, 2NF, and 3NF using an enrollment table that initially stores student, course, and instructor details together. State the functional dependencies you assume and show the decomposition.

- **Q19.** Given Booking(id, customer_id, city, amount, status), write SQL to show each city's confirmed booking count and total confirmed revenue. Include only cities with at least five confirmed bookings. Explain WHERE versus HAVING.

- **Q20.** Explain ACID using a seat-booking transaction. Show how rollback and concurrency control help when two customers attempt to book the same seat.

- **Q21.** Explain dirty reads, non-repeatable reads, and phantom reads using transaction timelines. Discuss how isolation levels address them.

- **Q22.** Explain how a B-tree index can speed up a database lookup. For a composite index on (city, booking_date), discuss which queries can benefit and what the index costs on writes.

---------- Subject 4: frequently asked follow-up questions ----------

Answered in "dbms, sql and transactions.txt":

Q18 - FAQ 18.1  Explain 1NF, 2NF, and 3NF with simple real-life scenarios that are easy to understand.

Q18 - FAQ 18.2  When do we actually need normalization, and when do we NOT normalize? How do I quickly check which normal form is broken?

Q18 - FAQ 18.3  Give real-life examples of OLTP and OLAP. Why is OLAP needed in today's era?

More frequently asked questions (not yet answered):

**FAQ 4.1** -- Why do we need a DBMS instead of a file system?

**FAQ 4.2** -- Explain super key, candidate key, primary key, and foreign key.

**FAQ 4.3** -- What is the difference between DELETE, TRUNCATE, and DROP?

**FAQ 4.4** -- Explain inner, left, right, and full outer joins with an example.

**FAQ 4.5** -- What is BCNF? Why do we sometimes denormalize?

**FAQ 4.6** -- Compare SQL and NoSQL databases. When would you use each?

**FAQ 4.7** -- What are views, stored procedures, and triggers?

**FAQ 4.8** -- Compare clustered and non-clustered indexes. When can an index slow things down?

**FAQ 4.9** -- What is two-phase locking (2PL)?

## SUBJECT 5: COMPUTER NETWORKS AND SECURITY

- **Q23.** Explain how DNS, IP, TCP, TLS, and HTTP work together when a browser opens an HTTPS URL. Draw a sequence diagram for a fresh connection.

- **Q24.** Compare TCP and UDP. Explain the TCP three-way handshake and choose a transport for file transfer and live voice traffic, with reasons.

- **Q25.** Divide 192.168.10.0/24 into four equal subnets. Give the subnet mask, network address, usable host range, and broadcast address for each.

- **Q26.** Explain SQL injection in the context of a login form. Show how a parameterized query handles user input safely and explain why string concatenation is risky.

- **Q27.** Differentiate encryption, hashing, and digital signatures. Give one use case for each and explain why passwords should be stored with a salted password-hashing algorithm.

---------- Subject 5: frequently asked follow-up questions ----------

Answered in "computer networks and security.txt":

Q24 - FAQ 24.1  Why do we need TCP in practical situations? When I deploy a product on a server, what is the role of TCP? Connect with a real-life example.

Q24 - FAQ 24.2  When is TCP NOT used? In those cases, what is used instead, and why is TCP not suitable for that particular thing?

Q26 - FAQ 26.1  SQL injection is not only through a login password. In what other ways can it be injected (curl, URL, headers, etc.)? Why does it happen?

Q27 - FAQ 27.1  What is the difference between encryption and a digital signature, and how do they work differently? (tabular)

More frequently asked questions (not yet answered):

**FAQ 5.1** -- Explain the OSI and TCP/IP models. What does each layer do?

**FAQ 5.2** -- What is the difference between HTTP and HTTPS? Name common HTTP methods and status codes.

**FAQ 5.3** -- Compare IPv4 and IPv6. What are public and private IP addresses, and what is NAT?

**FAQ 5.4** -- What is the difference between a hub, a switch, and a router?

**FAQ 5.5** -- What is the difference between a MAC address and an IP address? What do ARP and DHCP do?

**FAQ 5.6** -- Compare symmetric and asymmetric encryption.

**FAQ 5.7** -- Explain XSS and CSRF attacks and how to prevent them.

**FAQ 5.8** -- What is the difference between a firewall, an IDS, and an IPS?

## SUBJECT 6: THEORY OF COMPUTATION, COMPILERS AND COMPUTER ARCHITECTURE

- **Q28.** Construct a DFA over {0,1} that accepts strings ending in 01. Give the transition table and trace 1101 and 1010.

- **Q29.** Compare regular and context-free languages. Write a context-free grammar for balanced parentheses and explain why recognizing arbitrarily nested parentheses requires more than a finite number of states.

- **Q30.** Explain the phases of a compiler using x = a + b * c. Show the token sequence, a syntax tree, and one possible three-address-code representation.

- **Q31.** Explain instruction pipelining. Describe structural, data, and control hazards, and illustrate how forwarding can resolve a data hazard.

- **Q32.** Explain cache memory, temporal locality, and spatial locality. Compare sequential array traversal with pointer-based linked-list traversal from a cache perspective.

---------- Subject 6: frequently asked follow-up questions ----------

**FAQ 6.1** -- What is the difference between a DFA and an NFA? Are they equally powerful?

**FAQ 6.2** -- Explain the Chomsky hierarchy.

**FAQ 6.3** -- What is a Turing machine? What is the halting problem?

**FAQ 6.4** -- What is the difference between a compiler and an interpreter? Why is Python called interpreted?

**FAQ 6.5** -- What are a token, a lexeme, and a pattern in lexical analysis?

**FAQ 6.6** -- Compare top-down and bottom-up parsing (LL vs LR).

**FAQ 6.7** -- Compare RISC and CISC architectures.

**FAQ 6.8** -- Compare the Von Neumann and Harvard architectures.

**FAQ 6.9** -- Explain direct, fully associative, and set-associative cache mapping. What is hit ratio?

## SUBJECT 7: SOFTWARE ENGINEERING AND SYSTEM DESIGN

- **Q33.** Compare Waterfall and Agile. Which would you choose when a client's requirements change frequently? Explain how you would handle feedback, testing, and releases.

- **Q34.** Differentiate unit, integration, system, and acceptance testing. Write one example of each for a user-registration feature.

- **Q35.** Compare a monolithic application and microservices. For a small team building a new booking platform, choose an initial architecture and explain when you would reconsider it.

- **Q36.** Explain REST and HTTP idempotency. Design a booking endpoint that prevents duplicate bookings when a client retries a POST after a timeout.

- **Q37.** Design a CSV-to-database ETL pipeline. Explain validation, rejected-row handling, transaction boundaries, logging, and how reruns avoid duplicate records.

---------- Subject 7: frequently asked follow-up questions ----------

**FAQ 7.1** -- Explain the phases of the SDLC.

**FAQ 7.2** -- Explain Scrum: roles, sprint, daily stand-up, and retrospective.

**FAQ 7.3** -- What is the difference between verification and validation?

**FAQ 7.4** -- Compare black-box and white-box testing.

**FAQ 7.5** -- What are coupling and cohesion? Which is good - high or low?

**FAQ 7.6** -- Explain the SOLID principles with simple examples.

**FAQ 7.7** -- Why do we need version control? Compare git merge and git rebase.

**FAQ 7.8** -- What is CI/CD?

**FAQ 7.9** -- Compare horizontal and vertical scaling. What do a load balancer and a cache do?

## SUBJECT 8: MATHEMATICS, AI, ML AND DATA SCIENCE

- **Q38.** Explain conditional probability and Bayes' theorem. If 2% of transactions are fraudulent, a detector flags 90% of frauds, and it falsely flags 5% of genuine transactions, calculate the probability that a flagged transaction is fraudulent.

- **Q39.** Explain BFS, uniform-cost search, and A* using route planning. What does it mean for an A* heuristic to be admissible?

- **Q40.** Compare supervised, unsupervised, and reinforcement learning. Give one application of each and identify what information the model learns from.

- **Q41.** Explain overfitting and underfitting using training and validation results. Describe how regularization, cross-validation, and early stopping can help.

- **Q42.** Given TP=40, FP=10, FN=20, and TN=130, calculate accuracy, precision, recall, and F1-score. Explain which metric you would emphasize for fraud screening and why.

- **Q43.** Compare linear regression, logistic regression, and decision trees. For predicting whether a student will complete an online course, choose a starting model and explain your choice.

- **Q44.** Explain K-means clustering using customer segmentation. Describe centroid assignment and updates, and explain how feature scaling and the choice of K affect results.

- **Q45.** Explain forward propagation, loss calculation, and backpropagation in a neural network. Describe what happens if the learning rate is too high or too low.

- **Q46.** Compare CNNs and Transformers. Explain convolution and self-attention at a high level, and give an application where each is a sensible choice.

- **Q47.** Explain data leakage. A team scales the entire dataset before splitting it into training and test sets. Describe what goes wrong and how to correct the pipeline.

---------- Subject 8: frequently asked follow-up questions ----------

Answered in "maths, ai, ml and data science.txt":

Q43 - FAQ 43.1  What are the various parameters that decide which ML model is perfect for a given dataset?

Q43 - FAQ 43.2  For a single task we try multiple models on the same dataset. How do we verify which one is actually best? What are the frequently used ways to check accuracy/performance?

Q43 - FAQ 43.3  One table: for each ML algorithm (decision tree, SVM, PCA, KNN, Naive Bayes, linear/logistic regression, bagging, boosting, and others) - when should we use which model?

More frequently asked questions (not yet answered):

**FAQ 8.1** -- What is the difference between AI, ML, and deep learning?

**FAQ 8.2** -- What is the difference between independent and mutually exclusive events?

**FAQ 8.3** -- Compare informed and uninformed search. What is a heuristic?

**FAQ 8.4** -- Why do we split data into training, validation, and test sets?

**FAQ 8.5** -- What is a confusion matrix?

**FAQ 8.6** -- Explain the precision-recall trade-off. When do you prefer precision (spam filter) and when recall (cancer screening)?

**FAQ 8.7** -- Explain gradient descent in simple words.

**FAQ 8.8** -- What is the difference between an epoch, a batch, and an iteration?

## SUBJECT 9: ALLIED TOPICS, TEACHING AND RESEARCH

- **Q48.** [IoT] Draw a simple IoT classroom-monitoring system with sensors, a gateway, and a dashboard. Explain how it handles connectivity loss, duplicate messages, and device authentication.

- **Q49.** [Teaching Practice] How would you teach recursion to first-year students in 10 minutes? Include a learning objective, a call-stack trace, one common mistake, and a short assessment question.

- **Q50.** [Research Practice] Design an experiment to compare two ML models on the same dataset. Explain the baseline, data split, metric selection, reproducibility, and how you would decide whether one model is meaningfully better.

---------- Subject 9: frequently asked follow-up questions ----------

**FAQ 9.1** -- Why do you want to become an assistant professor?

**FAQ 9.2** -- How would you handle a class with students of mixed ability?

**FAQ 9.3** -- What is outcome-based education (OBE)? Explain COs, POs, and Bloom's taxonomy.

**FAQ 9.4** -- How do you make a lecture interactive (active learning, ICT tools)?

**FAQ 9.5** -- How would you handle a student who is disinterested or indisciplined in class?

**FAQ 9.6** -- What is your research area, and what are your plans for publications and funded projects?

**FAQ 9.7** -- How would you guide final-year B.Tech projects?

**FAQ 9.8** -- What are NAAC and NBA accreditation, and how can a faculty member contribute?

**FAQ 9.9** -- What is plagiarism, and how do you avoid it in research?

**FAQ 9.10** -- Compare MQTT and HTTP for IoT communication.

## SUBJECT 10: DATA SCIENCE

- **Q51.** What is data science? Explain the data science life cycle (problem definition, data collection, cleaning, EDA, modelling, evaluation, deployment) using a real example such as student result analysis.

- **Q52.** Differentiate structured, semi-structured, and unstructured data with examples. How is each one stored and processed?

- **Q53.** Explain mean, median, mode, variance, and standard deviation. For a skewed dataset such as employee salaries, which measure of central tendency would you report and why?

- **Q54.** Explain the normal distribution, skewness, and kurtosis. State the 68-95-99.7 rule and the Central Limit Theorem, and explain why the CLT matters in practice.

- **Q55.** Explain hypothesis testing: null and alternative hypotheses, p-value, significance level, and Type I and Type II errors. When would you use a t-test, a chi-square test, and ANOVA?

- **Q56.** Differentiate correlation and causation with an example. Compare Pearson and Spearman correlation and say when each is appropriate.

- **Q57.** How do you handle missing values? Explain MCAR, MAR, and MNAR, and compare deletion, mean/median/mode imputation, and model-based (KNN) imputation.

- **Q58.** How do you detect and treat outliers? Explain the IQR method, the z-score method, and box plots. When should an outlier be kept rather than removed?

- **Q59.** Explain feature engineering. Compare label encoding, one-hot encoding, and target encoding, and compare min-max normalization with standardization. Which algorithms need feature scaling and which do not?

- **Q60.** What is exploratory data analysis (EDA)? Given a new dataset, list the steps you would follow and the plots you would use (histogram, box plot, scatter plot, correlation heatmap, pair plot).

- **Q61.** Explain the curse of dimensionality. Describe the steps of PCA (standardize, covariance matrix, eigenvectors, eigenvalues, projection) and explain how you choose the number of components using explained variance.

- **Q62.** How do you handle an imbalanced dataset? Compare random undersampling, oversampling, SMOTE, and class weights, and explain why accuracy is misleading on such data.

- **Q63.** Using pandas, write code to load a sales CSV, remove duplicates, fill missing values, and find the average sales per region. Explain loc vs iloc, and merge vs join vs concat.

- **Q64.** Explain the 5 V's of big data. Compare Hadoop MapReduce and Apache Spark, and explain the word-count example in MapReduce.

- **Q65.** Teaching practice: Design a two-hour data science lab session for third-year students on EDA. State the dataset, the tasks, the expected outcomes, and how you would evaluate students.

---------- Subject 10: frequently asked follow-up questions ----------

**FAQ 10.1** -- What is the difference between data science, data analytics, and machine learning?

**FAQ 10.2** -- What is the difference between a population and a sample? Name common sampling methods.

**FAQ 10.3** -- What is a confidence interval?

**FAQ 10.4** -- What is the difference between covariance and correlation?

**FAQ 10.5** -- When do you use normalization and when standardization?

**FAQ 10.6** -- What is feature selection? Compare filter, wrapper, and embedded methods.

**FAQ 10.7** -- What is the difference between a bar chart and a histogram?

**FAQ 10.8** -- Compare a data warehouse and a data lake. What is the difference between ETL and ELT?

**FAQ 10.9** -- What are NumPy, pandas, matplotlib, seaborn, and scikit-learn used for?

## SUBJECT 11: MACHINE LEARNING

- **Q66.** Define machine learning using Tom Mitchell's definition (task T, performance measure P, experience E). Identify T, P, and E for a spam filter and for a checkers-playing program.

- **Q67.** Explain the Find-S and Candidate-Elimination algorithms using the EnjoySport dataset. What are the version space, the general boundary, and the specific boundary?

- **Q68.** Explain the bias-variance trade-off with a diagram of error versus model complexity. Give an example of a high-bias model and a high-variance model.

- **Q69.** Explain gradient descent. Derive the update rule for linear regression with the MSE cost function, and compare batch, stochastic, and mini-batch gradient descent.

- **Q70.** State the assumptions of linear regression. Explain R-squared and adjusted R-squared, and explain why adjusted R-squared is preferred when you add more features.

- **Q71.** Explain logistic regression: the sigmoid function, the decision boundary, and log loss. Why is MSE not used as the cost function for logistic regression?

- **Q72.** Explain how a decision tree is built using entropy, information gain, and the Gini index. Compute the root node for the PlayTennis dataset. How do pre-pruning and post-pruning prevent overfitting? Compare ID3, C4.5, and CART.

- **Q73.** Explain the Naive Bayes classifier and its independence assumption. Classify a new sample from a small weather dataset and explain why Laplace smoothing is needed.

- **Q74.** Explain the Support Vector Machine: hyperplane, margin, and support vectors. What are the kernel trick and the soft-margin parameter C? Name common kernels and say when you would use each.

- **Q75.** Explain the K-Nearest Neighbours algorithm. How do you choose K? Compare Euclidean, Manhattan, and Minkowski distance. Why is KNN called a lazy learner, and what is its prediction cost?

- **Q76.** Compare bagging, boosting, and stacking. Explain how Random Forest, AdaBoost, and Gradient Boosting (XGBoost) work, and say which one reduces variance and which one reduces bias.

- **Q77.** Explain the ROC curve and AUC. How do you choose a classification threshold, and when would you prefer a precision-recall curve instead?

- **Q78.** Explain k-fold and stratified k-fold cross-validation. Compare grid search and random search for hyperparameter tuning.

- **Q79.** Compare K-means, hierarchical clustering, and DBSCAN. Explain how to read a dendrogram and how the silhouette score and the elbow method evaluate clustering.

- **Q80.** Compare L1 (Lasso) and L2 (Ridge) regularization. Explain geometrically why L1 produces sparse weights, and say when you would use Elastic Net.

- **Q81.** Explain association rule mining with the Apriori algorithm. Define support, confidence, and lift, and generate rules from a small market- basket dataset.

---------- Subject 11: frequently asked follow-up questions ----------

Answered in "machine learning.txt":

Q68 - FAQ 68.1  When do we need to think about bias and variance? Connect with real-life examples.

Q78 - FAQ 78.1  List out ALL the different ways to check accuracy / evaluate an ML model - after the evaluation phase, hyperparameter tuning, cross-validation, ROC-AUC, MSE, Type I/Type II, and so many others.

Q78 - FAQ 78.2  Of all these metrics, which one is used for which MODEL? Give one table connecting each algorithm to the metric that actually evaluates it.

More frequently asked questions (not yet answered):

**FAQ 11.1** -- What is the difference between classification and regression?

**FAQ 11.2** -- What is the difference between a parameter and a hyperparameter?

**FAQ 11.3** -- Compare parametric and non-parametric models.

**FAQ 11.4** -- Compare generative and discriminative models.

**FAQ 11.5** -- Why does a random forest overfit less than a single decision tree?

**FAQ 11.6** -- What is multicollinearity, and how do you detect it?

**FAQ 11.7** -- Explain entropy in simple words.

**FAQ 11.8** -- What is the difference between lazy and eager learners?

**FAQ 11.9** -- How do you choose an algorithm for a new ML problem?

## SUBJECT 12: DEEP LEARNING

- **Q82.** Explain the perceptron and its learning rule. Why can a single perceptron not solve XOR, and how does a multilayer perceptron solve it?

- **Q83.** Compare the sigmoid, tanh, ReLU, Leaky ReLU, and softmax activation functions. Why is ReLU preferred in hidden layers, and what is the dying ReLU problem?

- **Q84.** Compare MSE, binary cross-entropy, and categorical cross-entropy. Which loss and output activation would you use for regression, binary classification, and multi-class classification?

- **Q85.** Compare the SGD, Momentum, RMSProp, and Adam optimizers. What problem does each one solve, and why is Adam a common default?

- **Q86.** Explain vanishing and exploding gradients. How do ReLU, Xavier/He initialization, batch normalization, residual connections, and gradient clipping help?

- **Q87.** Explain dropout and batch normalization. How does each behave differently during training and during testing?

- **Q88.** Explain the layers of a CNN: convolution, padding, stride, pooling, and fully connected layers. For a 32x32x3 input with ten 5x5 filters, stride 1, and no padding, compute the output size and the number of parameters. (Formula: output = (N - F + 2P) / S + 1.)

- **Q89.** Compare the LeNet, AlexNet, VGG, GoogLeNet (Inception), and ResNet architectures. Explain how skip connections in ResNet allow very deep networks to train.

- **Q90.** Explain transfer learning and fine-tuning. For a small medical-image dataset, which layers of a pretrained model would you freeze and which would you retrain? How does data augmentation help?

- **Q91.** Explain RNNs and backpropagation through time. Why do RNNs struggle with long sequences? Explain the forget, input, and output gates of an LSTM, and compare LSTM with GRU.

- **Q92.** Explain the encoder-decoder (seq2seq) model and the attention mechanism. Describe the Transformer architecture: self-attention, multi-head attention, and positional encoding. Compare BERT and GPT.

- **Q93.** Explain autoencoders. Compare undercomplete, denoising, and variational autoencoders, and give applications such as anomaly detection and dimensionality reduction.

- **Q94.** Explain Generative Adversarial Networks: the generator, the discriminator, and the minimax loss. What is mode collapse, and where are GANs used?

- **Q95.** How do you diagnose a deep learning model from its training and validation loss curves? Explain the effect of learning rate, batch size, number of epochs, and learning-rate schedules.

- **Q96.** Compare TensorFlow/Keras and PyTorch. Write a small model in either one that classifies MNIST digits, and explain each layer you use.

- **Q97.** Teaching practice: How would you explain backpropagation to undergraduate students using a two-layer network with numeric values? Include one worked weight update and one assessment question.

---------- Subject 12: frequently asked follow-up questions ----------

**FAQ 12.1** -- What is the difference between machine learning and deep learning? When do you use deep learning?

**FAQ 12.2** -- Why do we need non-linear activation functions? What happens without them?

**FAQ 12.3** -- Why use a CNN for images instead of a fully connected network?

**FAQ 12.4** -- Why do we use padding? Compare max pooling and average pooling.

**FAQ 12.5** -- Why are GPUs used for deep learning?

**FAQ 12.6** -- What is an embedding? Explain word2vec in simple words.

**FAQ 12.7** -- What is the difference between fine-tuning and feature extraction?

**FAQ 12.8** -- What is a large language model (LLM)? How is a model like ChatGPT trained (pre-training, fine-tuning, RLHF)?

## SUBJECT 13: CLOUD COMPUTING

(Own Q1-Q20 numbering, separate from the Q1-Q97 numbering above.)

- **Q1.** What is cloud computing? Explain its essential characteristics (as per NIST) with real-life examples.

- **Q2.** Explain the three cloud service models - IaaS, PaaS, and SaaS - with examples. Who manages what in each model?

- **Q3.** Explain the cloud deployment models - public, private, hybrid, and community cloud - with when to use each.

- **Q4.** Explain virtualization and hypervisors (Type 1 vs Type 2). How does a virtual machine differ from a container?

- **Q5.** Compare Docker and Kubernetes. What problem does each one solve?

- **Q6.** Explain horizontal vs vertical scaling, and elasticity vs scalability.

- **Q7.** Explain load balancing - what it does, common algorithms, and where it sits in a cloud architecture.

- **Q8.** Explain auto-scaling, high availability, and fault tolerance with real-life examples. How do they work together?

- **Q9.** Explain the CAP theorem. How does it relate to the choice of cloud databases?

- **Q10.** Explain serverless computing / Function as a Service (FaaS). What are its pros, cons, and the "cold start" problem?

- **Q11.** Explain cloud storage types - object, block, and file storage - with examples.

- **Q12.** Explain a CDN (Content Delivery Network) and how it reduces latency.

- **Q13.** Explain cloud security basics - the shared responsibility model, IAM, and encryption at rest vs in transit.

- **Q14.** Explain multi-tenancy and cloud-native design (12-factor apps, microservices).

- **Q15.** Explain SLA, availability percentages, RTO/RPO, and disaster recovery strategies.

- **Q16.** Explain cloud cost models - CapEx vs OpEx, on-demand vs reserved vs spot instances.

- **Q17.** Explain cloud migration strategies (the "6 R's") and hybrid/multi-cloud.

- **Q18.** Explain basic cloud networking - VPC, subnets, and security groups.

- **Q19.** Explain CI/CD and DevOps in the context of cloud deployments.

- **Q20.** Explain monitoring and observability (logs, metrics, and traces) for cloud systems.

---------- Subject 13: frequently asked follow-up questions ----------

Answered in "cloude-computing questions.txt":

**FAQ C.1** -- As a developer, when do we actually choose VM vs container vs serverless for deploying something? Give a decision table.

**FAQ C.2** -- What is the difference between Availability Zones and Regions? Why does this matter for designing a highly available system?

**FAQ C.3** -- While coding an application for the cloud, what precautions should a developer actually take (so it scales and survives failures)?

**FAQ C.4** -- Compare the major AWS, Azure, and Google Cloud (GCP) services for the same core needs - a quick cross-reference table.

More frequently asked questions (not yet answered):

**FAQ C.5** -- Trace the evolution of cloud computing from distributed computing, cluster computing, and grid computing to utility computing - what problem did each stage solve?

**FAQ C.6** -- Draw and explain the layered architecture of cloud computing (front-end, back-end, and the network that connects them).

**FAQ C.7** -- Explain the different types of virtualization - full virtualization, para-virtualization, hardware-assisted virtualization, and OS-level virtualization (containers).

**FAQ C.8** -- What is XaaS (Everything as a Service)? Name offerings beyond IaaS/PaaS/SaaS, such as DaaS, STaaS, and Security as a Service.

**FAQ C.9** -- Explain static versus dynamic resource provisioning in cloud computing.

**FAQ C.10** -- What are the major security, privacy, and vendor lock-in challenges in cloud computing, and how are they mitigated?

**FAQ C.11** -- Explain Service Level Agreements (SLAs) in detail - the typical SLA parameters and the penalty clauses a cloud provider agrees to.

**FAQ C.12** -- Explain live VM migration. Why is it needed, and what makes it technically challenging?

**FAQ C.13** -- Explain cloud economics - the total cost of ownership (TCO) comparison between on-premise infrastructure and the cloud.

## SUBJECT 14: DISTRIBUTED COMPUTING

(Own Q1-Q20 numbering, separate from the Q1-Q97 numbering above.)

- **Q1.** What is a distributed system? Explain its main goals - transparency, scalability, and fault tolerance - with real-life examples.

- **Q2.** Differentiate distributed computing and parallel computing.

- **Q3.** Compare client-server and peer-to-peer (P2P) architectures.

- **Q4.** Explain Remote Procedure Call (RPC) and middleware. How is RPC different from a normal function call?

- **Q5.** Explain consistency models - strong consistency vs eventual consistency

- and how the CAP theorem frames this trade-off for distributed systems.

- **Q6.** Explain distributed consensus. Describe Paxos and Raft at a concept level, including how leader election works.

- **Q7.** Explain distributed transactions. Describe Two-Phase Commit (2PC) and Three-Phase Commit (3PC), and why distributed transactions are hard.

- **Q8.** Explain logical clocks - Lamport timestamps and vector clocks. Why aren't physical clocks enough to order events in a distributed system?

- **Q9.** Explain gossip protocols. How do nodes in a large cluster share state without a central coordinator?

- **Q10.** Explain consistent hashing and distributed hash tables (DHTs). Why is consistent hashing preferred over plain modulo hashing for scaling a distributed cache or database?

- **Q11.** Explain data replication strategies - leader-follower (single-leader), multi-leader, and leaderless (quorum-based, Dynamo-style).

- **Q12.** Explain data partitioning (sharding) strategies in a distributed database.

- **Q13.** Explain message queues and pub-sub messaging. Compare at-most-once, at-least-once, and exactly-once delivery.

- **Q14.** Explain distributed caching and cache invalidation strategies.

- **Q15.** Explain failure detection (heartbeats, timeouts) and the split-brain problem.

- **Q16.** Explain Byzantine fault tolerance (BFT) and how it differs from simple fail-stop (crash) fault tolerance.

- **Q17.** Explain distributed locking (e.g. via Zookeeper/etcd/Redis). Why is naive locking dangerous in a distributed setting?

- **Q18.** Explain the MapReduce programming model with a word-count example.

- **Q19.** Explain idempotency and retries in distributed request handling. Why are retries dangerous without idempotency?

- **Q20.** Explain service discovery and distributed tracing as coordination problems in a microservices-based distributed system.

---------- Subject 14: frequently asked follow-up questions ----------

Answered in "distributed-computing questions.txt":

**FAQ D.1** -- As a developer, when do we actually need strict 2PC/strong consistency versus when is eventual consistency (sagas) good enough? Give a decision table.

**FAQ D.2** -- Walk through a small worked numeric example of quorum reads/writes in a Dynamo-style N/W/R system. How do N, W, and R interact?

**FAQ D.3** -- What precautions should a developer actually take when writing code that will run across multiple nodes in a distributed system?

## SUBJECT 15: QUANTUM COMPUTING

(Own Q1-Q26 numbering, separate from the Q1-Q97 numbering above.)

- **Q1.** What is the basic execution chain of a quantum computer compared with a classical computer, and how do compilers, machine code, qubits, and control pulses differ between the two systems?

- **Q2.** What is quantum computing? Why is it needed, what advantage does it bring over classical computing, and how does it work at a high level?

- **Q3.** What is a qubit? How is it different from a classical bit? Explain superposition.

- **Q4.** Explain quantum entanglement. Why is it stronger than ordinary (classical) correlation?

- **Q5.** Explain measurement and the collapse of the wavefunction. Why can't you simply "read" a qubit's superposition without disturbing it?

- **Q6.** What is the no-cloning theorem? Why does it matter for quantum computing and quantum cryptography?

- **Q7.** Explain the common quantum gates - Pauli-X, Hadamard, and CNOT. Trace a small example through each.

- **Q8.** Explain a quantum circuit. How does it differ from a classical logic circuit?

- **Q9.** What is the Bloch sphere? Why is it used to visualize a single qubit?

- **Q10.** What is quantum parallelism? Why does it NOT simply mean "trying every possible answer at once for free"?

- **Q11.** Explain decoherence. Why are qubits so fragile, and what is the "NISQ era"?

- **Q12.** Explain quantum error correction at a conceptual level. Why does it need many physical qubits per "logical" qubit?

- **Q13.** Explain Grover's algorithm at a conceptual level. What speedup does it give, and for what kind of problem?

- **Q14.** Explain Shor's algorithm at a conceptual level. Why does it threaten RSA encryption?

- **Q15.** Briefly explain the Quantum Fourier Transform (QFT) and why it matters.

- **Q16.** Compare quantum annealing with gate-based (universal) quantum computing. When is each used?

- **Q17.** Compare the main physical implementations of qubits - superconducting, trapped-ion, and photonic.

- **Q18.** Explain Quantum Key Distribution (QKD) and the BB84 protocol.

- **Q19.** What is post-quantum cryptography? Why is classical encryption like RSA/ECC considered at risk, and what is being done about it?

- **Q20.** What are quantum computing's realistic current applications and limitations? What is it NOT good at?

- **Q21.** How does increasing the number of usable qubits improve the computational capability of a quantum computer, and what roles do qubit fidelity, coherence time, connectivity, and quantum error correction play in achieving practical quantum advantage?

- **Q22.** How can artificial intelligence improve the performance of quantum computers through quantum circuit optimization, error mitigation, error-correction decoding, parameter tuning, and analysis of measurement results?

- **Q23.** How does the combination of AI and quantum computing enable more efficient exploration of large solution spaces for complex optimization, machine-learning, and simulation problems?

- **Q24.** What is the relationship between physical qubit count and logical qubit count, and how does quantum error correction convert many noisy physical qubits into fewer reliable logical qubits?

- **Q25.** How can AI-assisted quantum algorithms improve pattern recognition and decision-making compared with classical machine-learning methods, and under what conditions can a quantum advantage be demonstrated?

- **Q26.** Explain how a CPU decodes instructions to operate on classical bits, and how a quantum controller implements mapped gates using physical control signals.

---------- Subject 15: frequently asked follow-up questions ----------

Answered in "quantum-computing questions.txt":

**FAQ Q.16** -- What exactly are the "extra layers" in a quantum program's execution chain, beyond what a classical Python program needs? Walk through a concrete example using circuit.cx(0, 1).

**FAQ Q.15** -- What is the difference between an ordinary CPU and the "quantum controller" shown in a quantum computer's architecture - given both are classical electronics, where does each actually sit, and why can't a normal CPU do the controller's job directly?

**FAQ Q.11** -- What are the real-world applications of quantum computing today

- give a tabular, industry-by-industry view.

**FAQ Q.5** -- Difference between superposition, entanglement, and interference, in respect of quantum computing - give a simple comparison with real-life examples for each, so they don't blend together.

**FAQ Q.6** -- What is the difference between a classical computer and a quantum computer? Connect with a real-life example and explain how each one actually benefits us (not just "quantum is better").

**FAQ Q.7** -- How is a quantum computer able to hold ALL possible outcomes at once using qubits, and why does this scale so powerfully - for example, why do 3 qubits give 8 possible patterns and 10 qubits give 1,024?

**FAQ Q.8** -- Compare quantum computer hardware design with classical computer hardware design, part by part, so it's clear WHY the hardware itself is what makes quantum computing more powerful (not just clever software).

**FAQ Q.9** -- For classical computers we use programming languages like Java and Python - what language(s) and framework(s) are actually used to program a quantum computer?

**FAQ Q.10** -- Give a simple quantum computing programming example - write an actual program.

**FAQ Q.12** -- [Network Partitioning] WAP: Three devices A, B, and C are connected as A - B - C. Write a Python program using Qiskit to split the devices into two groups so that the maximum number of links connect devices in DIFFERENT groups. Print the best group assignment and the number of links that cross between the groups.

**FAQ Q.13** -- [Sensor Classification] WAP: A machine reports a sensor reading of 0.20. Its reference readings are 0.10 for Normal and 1.50 for Warning. Write a Python program using Qiskit to encode each reading as a one-qubit state. Compare the machine's reading with both reference states, print both similarity scores, and predict the label with the higher score.

**FAQ Q.14** -- [Credit-Risk Modeling] WAP: Suppose a downturn has a 20% chance of occurring. The probability of a borrower defaulting is 5% in normal conditions and 25% in a downturn. Write a Python program using Qiskit that encodes these scenarios into two qubits and computes the overall default probability.

**FAQ Q.1** -- Why can't we just use quantum computers to speed up every algorithm? What's the real catch?

**FAQ Q.2** -- Walk through, step by step, what actually happens to the qubits in a simple Hadamard + CNOT circuit (the Bell state).

**FAQ Q.3** -- Why is quantum computing relevant to someone in software/security right now, even though large fault-tolerant quantum computers don't exist yet?

**FAQ Q.4** -- Quantum computing hype vs. real current capability - give a quick "myth vs. reality" reference table.

## SUBJECT 16: SOFTWARE TESTING AND SITE RELIABILITY ENGINEERING (SRE)

(Own Q1-Q24 numbering, separate from the Q1-Q97 numbering above - two
sections: Software Testing (Q1-Q12) and SRE (Q13-Q24).)

---- Section A: Software Testing ----

- **Q1.** What is software testing, and why does it matter? Explain verification vs validation.

- **Q2.** Explain the levels of testing - unit, integration, system, and acceptance testing - with an example of each.

- **Q3.** Explain the testing pyramid. Why does it have more unit tests than end-to-end tests?

- **Q4.** Compare black-box, white-box, and grey-box testing.

- **Q5.** Explain equivalence partitioning and boundary value analysis. Work through an example for an age-validation field that accepts 18-60.

- **Q6.** Differentiate smoke testing, sanity testing, and regression testing.

- **Q7.** Explain Test-Driven Development (TDD) - the red-green-refactor cycle - with a small code example.

- **Q8.** Explain mocking, stubbing, and fakes in unit testing, with a short code example.

- **Q9.** Explain code coverage (statement, branch, path coverage). What are its limitations - why doesn't 100% coverage mean no bugs?

- **Q10.** Explain the defect (bug) life cycle.

- **Q11.** How does test automation fit into a CI/CD pipeline?

- **Q12.** Compare non-functional testing types: performance/load testing, stress testing, and security testing.

---- Section B: Site Reliability Engineering (SRE) ----

- **Q13.** What is SRE (Google's definition)? How is it different from traditional Ops and from DevOps?

- **Q14.** Explain SLI, SLO, and SLA - the exact relationship between the three, with a concrete numeric example.

- **Q15.** Explain error budgets - what they are and how they balance reliability against feature velocity, with a worked numeric example.

- **Q16.** Explain the four golden signals of monitoring.

- **Q17.** What is "toil" in SRE, and why do SRE teams try to minimize it?

- **Q18.** Explain on-call practices and incident management basics - severity levels and escalation.

- **Q19.** What is a blameless postmortem, and why does "blameless" matter for incident culture?

- **Q20.** Explain capacity planning and load testing from an SRE perspective.

- **Q21.** Explain chaos engineering - deliberately injecting failure to test resilience - with a real example.

- **Q22.** What is a runbook/playbook, and why does SRE rely on them for incident response?

- **Q23.** Explain canary releases and progressive rollouts from a reliability risk-reduction angle.

- **Q24.** Explain the reliability vs velocity trade-off, and how error budgets resolve it in practice.

---------- Subject 16: frequently asked follow-up questions ----------

Answered in "software testing questions.txt":

**FAQ T.1** -- In a real sprint planning meeting, how does an error budget actually decide whether the team ships new features or focuses on reliability work?

**FAQ T.2** -- Walk through the full defect life cycle for a bug found by an automated regression test running in CI - from detection to closure.

**FAQ T.3** -- What combined testing + SRE checklist would you put in place for a brand-new microservice before its FIRST production release?

**FAQ T.4** -- Compare testing's "quality gate before release" mindset with SRE's "error budget after release" mindset. How do they complement each other rather than compete?

## SUBJECT 17: AGENTIC AI

(Own Q1-Q20 numbering, separate from the Q1-Q97 numbering above. Ordered
most important to least important - mixing typical B.Tech semester-exam
questions, interview questions, and descriptive assistant-professor-exam
style questions.)

- **Q1.** What is an AI agent? Differentiate an agent from a traditional program and from a simple chatbot. Explain the perceive-reason-act loop with a real-life example.

- **Q2.** Explain the ReAct (Reasoning + Acting) pattern. How does interleaving reasoning traces with actions reduce hallucination compared to a plain prompt-and-answer LLM call?

- **Q3.** Explain tool/function calling in LLM-based agents. Why are structured outputs (JSON schemas) used for tool invocation, and what should happen when a tool call fails or returns malformed data?

- **Q4.** Compare reactive, deliberative, and hybrid agent architectures. Give one real-world example of each, and explain autonomy, proactiveness, and goal-directed behavior.

- **Q5.** Explain short-term (context window) memory versus long-term memory in an agent. How do vector databases and embeddings provide long-term, semantic memory?

- **Q6.** Explain task decomposition and planning strategies such as plan-and-execute and tree-of-thoughts. How does an agent recover when a sub-task fails (replanning)?

- **Q7.** Explain Retrieval-Augmented Generation (RAG). Walk through chunking, embedding, similarity/hybrid search, and answer generation for a document-QA agent.

- **Q8.** Compare single-agent and multi-agent architectures. Explain the orchestrator/manager pattern and give an example of role-based agents (planner, coder, reviewer).

- **Q9.** Compare major agent frameworks - LangChain/LangGraph, AutoGPT-style autonomous loops, CrewAI, and AutoGen. What problem does the Model Context Protocol (MCP) solve?

- **Q10.** How do you evaluate an agent's performance? Discuss task success rate, latency, and cost, and explain how hallucination and errors are handled inside an agentic loop.

- **Q11.** What are guardrails in agentic AI? Explain human-in-the-loop designs and approval workflows with a real example, such as an agent that can delete files or move money.

- **Q12.** Explain prompt injection and jailbreak attacks on an agent that uses external tools. How do sandboxing and least-privilege tool access mitigate the risk?

- **Q13.** Compare deterministic workflows and autonomous agent loops for orchestrating multi-step agent tasks. When would you choose one over the other?

- **Q14.** Explain self-reflection and self-correction loops in an LLM agent. How is this different from a single-pass prompt?

- **Q15.** [Interview] You are asked to design a customer-support agent that must look up order data (a tool), consult FAQs (RAG), and escalate to a human for refunds over Rs.5000. Describe your architecture end to end.

- **Q16.** [Interview] Describe a coding agent (an autonomous software-engineering agent) end-to-end, from receiving a task to opening a pull request. What can go wrong at each step, and how would you contain the damage?

- **Q17.** Compare episodic memory and semantic memory in an agentic system, and explain memory summarization / context compression when a conversation grows too long for the context window.

- **Q18.** [Assistant Professor - Descriptive] Critically discuss the alignment and controllability challenges of autonomous multi-agent systems. What emergent behaviors can arise in such systems, and why are they hard to predict or test for in advance?

- **Q19.** [Assistant Professor - Descriptive] Discuss the economic, workforce, and regulatory implications of widespread agentic AI adoption. What role should academia and curriculum design play in preparing students for this shift?

- **Q20.** [Teaching Practice] How would you teach the ReAct pattern to final-year students in a 15-minute class segment? Include a learning objective, a worked trace on one example query, and one assessment question.

## SUBJECT 18: DATA ENGINEERING

(Own Q1-Q20 numbering, separate from the Q1-Q97 numbering above. Ordered
most important to least important.)

- **Q1.** Differentiate the roles of a data engineer, a data scientist, and a data analyst. Explain the data engineering lifecycle - generation, storage, ingestion, transformation, and serving.

- **Q2.** Compare OLTP and OLAP systems, and compare ETL and ELT architecture patterns. When would you choose ELT over ETL?

- **Q3.** Compare batch processing and stream processing. Give one real-world use case where only streaming works.

- **Q4.** Compare data warehouses, data lakes, and data lakehouses. When would you choose each?

- **Q5.** Explain row-oriented versus columnar storage. Why are Parquet/ORC preferred over CSV for analytical workloads?

- **Q6.** Explain star schema versus snowflake schema. Design a star schema (fact and dimension tables) for an e-commerce sales analytics system.

- **Q7.** Explain Slowly Changing Dimensions (SCD). Compare SCD Type 1, Type 2, and Type 3 with a worked example, such as a customer who changes city.

- **Q8.** Explain Change Data Capture (CDC). How does it differ from a nightly batch extract, and what problem does it solve for keeping a warehouse in sync with a source database?

- **Q9.** Explain Apache Kafka's role in data ingestion. Compare it with a traditional message queue, and explain partitions and consumer groups.

- **Q10.** Compare Apache Spark and Hadoop MapReduce for distributed data transformation. Why is Spark generally faster?

- **Q11.** What does dbt (data build tool) do in a modern ELT stack? Explain how SQL-based transformation models fit between ingestion and serving.

- **Q12.** Explain DAGs in workflow orchestration. Compare Apache Airflow, Prefect, and Dagster, and explain retries and backfilling.

- **Q13.** Explain stream-processing concepts: event time versus processing time, windowing, and watermarks. Why are late-arriving events a problem?

- **Q14.** Explain exactly-once versus at-least-once processing semantics in a streaming pipeline. How do idempotent writes help achieve effective exactly-once delivery?

- **Q15.** Explain data quality dimensions (accuracy, completeness, consistency, timeliness) and how a tool like Great Expectations or dbt tests enforces them in a pipeline.

- **Q16.** Explain data lineage and data cataloging. Why do they matter for debugging a broken dashboard and for regulatory compliance such as GDPR?

- **Q17.** Compare Snowflake, BigQuery, and Redshift as cloud data warehouses at a conceptual level - storage/compute separation and pricing model.

- **Q18.** Explain partitioning and sharding strategies for a large table. How do they improve query performance and pipeline parallelism?

- **Q19.** Explain pipeline fault tolerance and idempotency. Design a daily ETL job so that re-running it after a failure does not create duplicate rows.

- **Q20.** [Interview] Design an end-to-end data pipeline that ingests clickstream events from Kafka, deduplicates and aggregates them hourly, and serves the result to a dashboard with a freshness SLA of 15 minutes.

## SUBJECT 19: SOFTWARE ARCHITECTURE AND SYSTEM DESIGN

(Own Q1-Q20 numbering, separate from the Q1-Q97 numbering above. Ordered
most important to least important.)

- **Q1.** What is software architecture, and how is it different from detailed/low-level design? Explain the architectural "ilities" - scalability, availability, reliability, maintainability, and security.

- **Q2.** Compare monolithic, layered (n-tier), microservices, and event-driven architectural styles. For a small team building a new product, which would you start with and why?

- **Q3.** Explain vertical versus horizontal scaling. Explain common caching strategies - cache-aside, write-through, and write-back - and where a CDN fits.

- **Q4.** Explain database scaling techniques - replication, sharding, and partitioning. How does the CAP theorem constrain your choices?

- **Q5.** Explain the SOLID principles with simple examples. Why do DRY, KISS, and YAGNI matter in architectural decisions, not just in code?

- **Q6.** Compare REST, GraphQL, and gRPC for API design. When would you choose each, and how do you version a public REST API?

- **Q7.** Explain consensus algorithms (Paxos/Raft) and distributed transactions (Two-Phase Commit versus the Saga pattern) at a concept level. Why are distributed transactions avoided where possible?

- **Q8.** Explain rate-limiting algorithms - token bucket, leaky bucket, and sliding window. Which would you use to throttle login attempts per IP?

- **Q9.** [System Design] Design a URL shortener. Cover the ID-generation scheme, the data model, read/write scaling, and cache placement.

- **Q10.** [System Design] Design a rate limiter as a reusable service. How would multiple app servers share rate-limit state consistently?

- **Q11.** [System Design] Design a news-feed / social-media timeline. Compare the fan-out-on-write and fan-out-on-read approaches.

- **Q12.** Explain circuit breakers, bulkheads, and timeouts. Walk through the closed -> open -> half-open states of a circuit breaker with a cooldown and a probe request.

- **Q13.** Explain idempotency keys and the transactional outbox pattern. Why do payment or booking APIs need both to avoid double-charging or double-booking?

- **Q14.** Explain optimistic locking (a version/timestamp column) versus pessimistic locking (SELECT ... FOR UPDATE). When would you choose each for a seat-booking system?

- **Q15.** Explain cursor-based (keyset) pagination versus offset pagination. Why does offset pagination degrade on large tables, and how does keyset pagination fix it?

- **Q16.** Explain retry strategies with exponential backoff and jitter, and dead-letter queues. Why is naive immediate retrying dangerous for a failing downstream service?

- **Q17.** Explain back-of-the-envelope capacity estimation. For a service expecting 10 million daily active users each making 5 requests a day, estimate the QPS and the daily storage growth at 1 KB per request.

- **Q18.** Explain authentication versus authorization (OAuth2, JWT, SSO). How would you design secure, stateless authentication across a set of microservices?

- **Q19.** Explain the three pillars of observability - logs, metrics, and traces. How does distributed tracing propagate trace context across microservice calls?

- **Q20.** [Assistant Professor - Descriptive] Discuss the trade-offs a software architect must balance (cost, performance, consistency, time-to-market) when choosing between a monolith and microservices, and how you would teach this trade-off to final-year students.

## END OF QUESTIONS
