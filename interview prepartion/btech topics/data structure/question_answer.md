# Data Structures — Questions & Answers

A consolidated Q&A reference on Time Complexity, Space Complexity, Big O,
Big Omega, and Big Theta notation.

---

## Index of All Data Structure Questions

**From this file**

1. Explain Time Complexity and Space Complexity of an algorithm. Also explain Big O Notation — its types, examples, and its role in algorithm analysis.
2. What are the different types of asymptotic notation used to describe an algorithm's time complexity? Explain Big O, Big Omega, and Big Theta, and state which case (best, worst, or average) each is typically associated with, with an example.

**From `prog,oop and data-structure.md` — Q3: Arrays & Linked Lists**

3. Compare arrays and linked lists. Explain the time complexity of indexed access, search, insertion, and deletion, including the case where you already have a reference to the insertion point.
   - 3.1 Why do we need arrays and linked lists? Connect with real-life examples.
   - 3.2 What is the difference between an array and a linked list, and which one should be used when?
   - 3.3 What is the difference between static and dynamic memory allocation?

**From `prog,oop and data-structure.md` — Q4: Stacks & Queues**

4. Explain stacks and queues. Show how a stack checks balanced parentheses and how a queue supports breadth-first search.
   - 4.1 When and why do we need a stack and a queue? Connect with real-life examples.
   - 4.2 Why is only a queue used for BFS? Why not a stack?

**From `prog,oop and data-structure.md` — Q5: Hashing**

5. Explain hashing. Insert 10, 17, 24, 31 into a hash table of size 7 using `h(k) = k % 7`. Show how linear probing and separate chaining handle the collisions.
   - 5.1 When do we need hashing? Connect with real-life examples.
   - 5.2 How and when is hashing needed for security purposes?

**From `prog,oop and data-structure.md` — Q6: Binary Search Tree**

6. Construct a binary search tree by inserting 50, 30, 70, 20, 40, 60, 80. Give its inorder, preorder, and postorder traversals, then show how to delete 50.
   - 6.1 When is a BST needed? Connect with real-life examples.
   - 6.2 Why do we need to learn BST?

**From this file — Stacks**

7. What is a Stack? Explain the LIFO principle, implement it using both an array and a linked list, and compare the two implementations (time complexity, overflow handling, memory).
8. Convert a given infix expression to postfix using a stack, explaining the role of operator precedence and associativity (e.g., right-associative `^`) with a worked example. Then evaluate that postfix expression using a stack.
   - 8.1 FAQ: Operator precedence and associativity matter for infix — why don't they matter for postfix/prefix?

**From this file — Recursion**

9. What is Recursion? Explain how it works (base case and recursive case), and illustrate it using three classic problems — Factorial, Fibonacci, and Tower of Hanoi — giving the recurrence relation, a trace/recursion tree, and the time and space complexity for each.

**From this file — Queues**

10. What is a Queue? Explain the FIFO principle, implement it using both an array and a linked list, and explain why a simple array-based queue runs into problems with repeated enqueue/dequeue operations.
11. What is a Circular Queue, and how does it solve the problem of wasted space in a simple array-based queue? Implement it and trace through a sequence of enqueue/dequeue operations, including how you detect "full" vs "empty."
12. What is a Deque (double-ended queue)? Explain its operations, how it can be implemented (array/doubly linked list), and how it generalizes both a Stack and a Queue. Give a real-world use case.
13. What is a Priority Queue? How does it differ from a normal queue, and how is it typically implemented (using a heap)? Walk through inserting a few elements with priorities and extracting them in order.
14. Explain how a Queue is used in Breadth-First Search (BFS) and in task/CPU scheduling. Why must a queue (not a stack) be used for BFS, and how does a circular queue help in buffering (e.g., a producer-consumer scenario)?

**From this file — Trees & Heaps**

15. Explain inorder, preorder, postorder, and level-order traversal of a binary tree. Construct a sample binary tree and show the output of each traversal, and explain a real use case for each.
16. Explain how insertion, deletion, and search work in a Binary Search Tree. Walk through inserting a few values to build a BST, then delete a node covering all three deletion cases (leaf, one child, two children with inorder successor/predecessor).
17. What is a balanced binary search tree, and why is it needed over a plain BST (think: skewed tree problem)? Explain the concept of rotations in an AVL tree (LL, RR, LR, RL) with a worked example, and briefly contrast how a Red-Black tree maintains balance differently.
18. What is a Heap? Explain the difference between a min-heap and a max-heap, how the heapify operation works, and how Heap Sort uses a heap to sort an array in O(n log n) time with O(1) extra space.

> **Note:** Full answers for Q3–Q6 above (with code, traces, and tables) are in [`prog,oop and data-structure.md`](<../prog,oop and data-structure/prog,oop and data-structure.md>). Q1, Q2, Q7–Q18 have their full answers below.

---

## Question 1

**What are the different types of asymptotic notation used to describe an algorithm's time complexity? Explain Big O, Big Omega, and Big Theta, and state which case (best, worst, or average) each is typically associated with, with an example.**

### Answer

Asymptotic notation is simply a way of writing down how an algorithm's time (or space) grows as input size (`n`) grows, ignoring machine-specific constants. There are three main types: **Big O**, **Big Omega**, and **Big Theta**. In simple words, they answer *"worst, best, and average — how do I write each one down?"*

#### 1. Big O (O) — Upper Bound → Worst Case

In simple words: Big O tells you the **maximum** time an algorithm will ever take. It's a promise that the algorithm "will not be slower than this."

> **Example:** Linear Search on an array of n elements. In the worst case (element is at the last position, or not present at all), it checks all n elements → **O(n)**.

**Types of Big O** (common growth rates, from fastest to slowest):

| Notation | Growth Type | Example |
|---|---|---|
| O(1) | Constant | Array access `arr[i]` |
| O(log n) | Logarithmic | Binary Search (worst case) |
| O(n) | Linear | Linear Search (worst case) |
| O(n log n) | Linearithmic | Merge Sort (worst case) |
| O(n²) | Quadratic | Bubble Sort (worst case) |
| O(n³) | Cubic | Naive matrix multiplication |
| O(2ⁿ) | Exponential | Recursive Fibonacci (no memo) |
| O(n!) | Factorial | Brute-force permutations (TSP) |

#### 2. Big Omega (Ω) — Lower Bound → Best Case

In simple words: Big Omega tells you the **minimum** time an algorithm will take. It's the fastest the algorithm can possibly finish.

> **Example:** Linear Search on the same array. In the best case (element found at the very first position), it takes just 1 comparison → **Ω(1)**.

**Types of Big Omega** (same growth-rate scale, used as a lower bound):

| Notation | Growth Type | Example |
|---|---|---|
| Ω(1) | Constant | Linear Search, best case (found at index 0, 1 comparison) |
| Ω(log n) | Logarithmic | Binary Search, best case (found at the middle on first check) |
| Ω(n) | Linear | Bubble Sort, best case (already sorted, still scans once with early-exit) |
| Ω(n log n) | Linearithmic | Merge Sort, best case (always divides/merges the same way) |
| Ω(n²) | Quadratic | Selection Sort, best case (still does all comparisons even if sorted) |

#### 3. Big Theta (Θ) — Tight Bound → Average Case

In simple words: Big Theta is used when the best case and worst case grow at the **same rate**, or to describe the average/expected behavior. It gives a precise ("tight") bound, not just an upper or lower limit.

> **Example:** Linear Search on average checks about n/2 elements before finding the target → **Θ(n)**. Another example: Merge Sort always takes O(n log n) time regardless of input arrangement, so its time complexity is written as **Θ(n log n)**.

**Types of Big Theta** (same growth-rate scale, used as a tight bound):

| Notation | Growth Type | Example |
|---|---|---|
| Θ(1) | Constant | Accessing an array element by index, always exactly 1 step |
| Θ(log n) | Logarithmic | Binary Search's steps are always close to log n (best ≈ worst) |
| Θ(n) | Linear | Linear Search's average case (checks ~n/2 elements every time) |
| Θ(n log n) | Linearithmic | Merge Sort — best, worst, and average case are ALL n log n |
| Θ(n²) | Quadratic | Bubble Sort's average case (~n²/2 comparisons on average) |

#### Quick Summary Table

| Notation | Bound Type | Case Represented | Example (Linear Search) |
|---|---|---|---|
| Big O (O) | Upper bound | Worst case | O(n) |
| Big Ω (Omega) | Lower bound | Best case | Ω(1) |
| Big Θ (Theta) | Tight bound | Average case | Θ(n) |

> **Note:** These are mathematical bound types first, and "case" associations second — by convention, interviewers expect O = worst, Ω = best, Θ = average, so always mention both the bound meaning and the case.

---

## Question 2

**Explain Time Complexity and Space Complexity of an algorithm. Also explain Big O Notation — its types, examples, and its role in algorithm analysis.**

### Answer

#### 1. Time Complexity

Time complexity is a measure of the amount of time an algorithm takes to run, expressed as a function of the size of its input (`n`). It does not measure actual seconds (which depend on hardware/compiler) — it measures how the number of operations grows as input size grows.

> **Example:** Searching for an element in an unsorted array of n elements using linear search takes up to n comparisons, so its time complexity is **O(n)**.

#### 2. Space Complexity

Space complexity is a measure of the total amount of memory an algorithm needs to run, as a function of input size (`n`). It includes:

1. **Fixed part** — space for constants, simple variables, program code.
2. **Variable part** — space for dynamic memory, recursion stack, and any input data structures created during execution.

> **Example:** An algorithm that creates a new array of size n to store results has a space complexity of **O(n)**. A recursive factorial function that makes n recursive calls uses **O(n)** stack space.

#### 3. Big O Notation

Big O notation is a mathematical notation used to describe the **upper bound** (worst-case growth rate) of an algorithm's running time or space requirement as the input size n approaches infinity. It ignores constants and lower-order terms, and focuses only on how the algorithm scales for large n.

**Formally:** f(n) = O(g(n)) if there exist constants c > 0 and n₀ such that f(n) ≤ c · g(n) for all n ≥ n₀.

In simple words: Big O tells us *"how slow can this algorithm get, at worst, as the input grows?"*

#### 4. Best Case, Worst Case, and Average Case

| Case | Notation | Meaning | Example |
|---|---|---|---|
| Best Case | Omega (Ω) | Minimum time/space, for the most favorable input | Linear Search finds the element on the first comparison → O(1). Quick Sort's best case is O(n log n) when the pivot splits evenly. |
| Worst Case | Big O (O) | Maximum time/space, for the most unfavorable input — the standard interview measure since it guarantees an upper bound | Linear Search doesn't find the element until the last index (or at all) → O(n). Quick Sort's worst case is O(n²) when the pivot is always smallest/largest. |
| Average Case | Theta (Θ) | Expected time/space, averaged over all possible inputs of size n | Linear Search on average checks ~n/2 elements → O(n). Quick Sort's average case is O(n log n). |

#### 5. Types of Big O Notation (with examples)

| Type | Notation | Description | Example |
|---|---|---|---|
| a | O(1) — Constant | Runtime doesn't change with input size | Array access `arr[5]`; stack push/pop; checking if a number is even |
| b | O(log n) — Logarithmic | Input is reduced by a fraction (often half) each step | Binary Search; finding height of a balanced BST |
| c | O(n) — Linear | Runtime grows proportionally with input size | Linear Search; traversing an array/linked list once; finding max in an unsorted array |
| d | O(n log n) — Linearithmic | Common in efficient sorting algorithms that divide and process | Merge Sort, Quick Sort (average case), Heap Sort |
| e | O(n²) — Quadratic | Runtime grows with square of input size (nested loops) | Bubble Sort, Selection Sort, Insertion Sort (worst case); comparing every pair |
| f | O(n³) — Cubic | Three nested loops over the input | Naive matrix multiplication of two n×n matrices |
| g | O(2ⁿ) — Exponential | Runtime doubles with every additional input element | Recursive Fibonacci without memoization; generating all subsets (power set) |
| h | O(n!) — Factorial | Extremely slow, grows faster than exponential | Brute-force Traveling Salesman Problem; generating all permutations |

**Growth rate order** (best to worst), for quick revision:

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

#### 6. Role / Importance of Big O Notation

- Helps compare algorithms independent of hardware, compiler, or programming language — a theoretical, machine-independent measure.
- Helps predict performance/scalability before running code, especially on large inputs.
- Helps choose the right data structure/algorithm for a problem (e.g., why use a HashMap over an array for lookups).
- Helps identify bottlenecks in code during optimization and interviews.
- Provides a common language for engineers to discuss efficiency ("this is O(n log n), that is O(n²)").

---

## Question 3

**What is a Stack? Explain the LIFO principle, implement it using both an array and a linked list, and compare the two implementations (time complexity, overflow handling, memory).**

### Answer

#### 1. What is a Stack? (LIFO Principle)

A **Stack** is a linear data structure that follows **LIFO — Last In, First Out**. The element inserted last is the one removed first. All insertions and removals happen only at one end, called the **top**.

> **In simple words:** it behaves like a pile of plates — you add a plate on top and also remove from the top; the first plate placed is the last one you can take out.

**Core operations** (all O(1) when implemented correctly):

| Operation | Description |
|---|---|
| `push(x)` | Insert x at the top |
| `pop()` | Remove and return the top element |
| `peek()` / `top()` | Look at the top element without removing it |
| `isEmpty()` | Check whether the stack has no elements |
| `isFull()` | (array version only) Check whether the stack has reached its maximum capacity |

#### 2. Array-based Implementation

Uses a fixed-size array and an integer `top` that points to the index of the current top element (`-1` means empty).

```python
class ArrayStack:
    def __init__(self, capacity):
        self.arr = [None] * capacity
        self.capacity = capacity
        self.top = -1

    def is_empty(self):
        return self.top == -1

    def is_full(self):
        return self.top == self.capacity - 1

    def push(self, x):
        if self.is_full():
            raise OverflowError("Stack Overflow")
        self.top += 1
        self.arr[self.top] = x

    def pop(self):
        if self.is_empty():
            raise IndexError("Stack Underflow")
        x = self.arr[self.top]
        self.top -= 1
        return x

    def peek(self):
        return self.arr[self.top]

s = ArrayStack(3)
s.push(10); s.push(20); s.push(30)
print(s.pop())      # 30
print(s.peek())     # 20
```

#### 3. Linked-List-based Implementation

Uses a `head` pointer as the top of the stack. `push` = insert a new node before `head`; `pop` = remove `head` and move `head` to `head.next`. No fixed capacity.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedStack:
    def __init__(self):
        self.head = None

    def is_empty(self):
        return self.head is None

    def push(self, x):
        new_node = Node(x)
        new_node.next = self.head
        self.head = new_node

    def pop(self):
        if self.is_empty():
            raise IndexError("Stack Underflow")
        x = self.head.data
        self.head = self.head.next
        return x

    def peek(self):
        return self.head.data

s = LinkedStack()
s.push(10); s.push(20); s.push(30)
print(s.pop())      # 30
print(s.peek())     # 20
```

#### 4. Comparison: Array vs Linked List Implementation

| Point | Array-based | Linked-list-based |
|---|---|---|
| push / pop | O(1) | O(1) |
| Memory | Fixed, allocated upfront (may waste unused space) | Allocated node-by-node, exact size used, but each node has pointer overhead |
| Overflow | Possible if capacity is fixed and reached | Practically never (grows until system memory runs out) |
| Resizing | Needs a new bigger array and copy (O(n)) if dynamic array is used | Not needed — just allocate a new node |
| Cache performance | Better (contiguous memory) | Worse (nodes scattered in memory) |
| Best for | Known/limited size, performance-critical | Unknown or frequently changing size |

> **Key line for interview:** "Both give O(1) push/pop. Choose an array-based stack when the maximum size is known and speed/cache locality matters; choose a linked-list-based stack when the size is unpredictable and you want to avoid overflow or resizing cost."

---

## Question 4

**Convert a given infix expression to postfix using a stack, explaining the role of operator precedence and associativity (e.g., right-associative `^`) with a worked example. Then evaluate that postfix expression using a stack.**

### Answer

#### 1. Why Postfix/Prefix instead of Infix?

Infix expressions (`A + B * C`) need precedence rules and brackets to be evaluated correctly by a program, and a compiler would need multiple passes to figure out "what to do first." Postfix (`A B C * +`) and prefix (`+ A * B C`) encode the **order of operations** directly, with no brackets and no precedence lookup needed at evaluation time — so computers evaluate them with a single left-to-right pass using a stack.

#### 2. Operator Precedence & Associativity (needed for conversion)

| Operator | Precedence (high → low) | Associativity |
|---|---|---|
| `^` (power) | Highest | Right to Left |
| `*`, `/` | Middle | Left to Right |
| `+`, `-` | Lowest | Left to Right |

Associativity matters because it decides the order when operators of the **same precedence** appear together.

> **Example:** `2 ^ 3 ^ 2` is evaluated **right to left** → `2 ^ (3 ^ 2) = 2^9 = 512` (NOT `(2^3)^2 = 64`, which would be wrong).

#### 3. Infix to Postfix Conversion Algorithm (using a stack for operators)

Rules, scanning the infix expression left to right:

- **Operand** (letter/number) → add directly to output
- **`(`** → push onto stack
- **`)`** → pop and output until `(` is found; discard the `(`
- **Operator `op`** → while stack top has an operator of **greater** precedence, OR **equal** precedence AND `op` is **left-associative**: pop it to output. Then push `op`.
- **At the end** → pop all remaining operators to output.

**Worked Example:** Convert `A + B * (C - D) / E` to postfix.

| Step | Symbol | Action | Stack | Output |
|---|---|---|---|---|
| 1 | A | operand → output | | A |
| 2 | + | push | + | A |
| 3 | B | operand → output | + | A B |
| 4 | * | push (higher prec. than +) | + * | A B |
| 5 | ( | push | + * ( | A B |
| 6 | C | operand → output | + * ( | A B C |
| 7 | - | push | + * ( - | A B C |
| 8 | D | operand → output | + * ( - | A B C D |
| 9 | ) | pop until `(` → pop `-` | + * | A B C D - |
| 10 | / | pop `*` (equal prec., left-assoc.), then push `/` | + / | A B C D - * |
| 11 | E | operand → output | + / | A B C D - * E |
| 12 | end | pop remaining: `/`, then `+` | | A B C D - * E / + |

**Final Postfix:** `A B C D - * E / +`

#### 4. Evaluating a Postfix Expression using a Stack

Rules, scanning left to right:

- **Operand** → push onto stack
- **Operator** → pop two values (`b` first, then `a`), compute `(a op b)`, push the result back

**Worked Example:** Evaluate postfix `5 3 2 + * 4 -`

| Symbol | Action | Stack (bottom → top) |
|---|---|---|
| 5 | push 5 | `[5]` |
| 3 | push 3 | `[5, 3]` |
| 2 | push 2 | `[5, 3, 2]` |
| + | pop 2, pop 3 → 3+2=5, push | `[5, 5]` |
| * | pop 5, pop 5 → 5*5=25, push | `[25]` |
| 4 | push 4 | `[25, 4]` |
| - | pop 4, pop 25 → 25-4=21, push | `[21]` |

**Result = 21** (matches infix: `5 * (3 + 2) - 4 = 25 - 4 = 21`)

```python
def evaluate_postfix(expr):
    stack = []
    for token in expr.split():
        if token.isdigit():
            stack.append(int(token))
        else:
            b = stack.pop()
            a = stack.pop()
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(a / b)
    return stack.pop()

print(evaluate_postfix("5 3 2 + * 4 -"))   # 21
```

> **Key line for interview:** "Precedence decides WHICH operator goes first; associativity decides the order AMONG operators of the SAME precedence. Postfix removes the need for brackets and precedence checks at evaluation time — a stack does the whole job in one linear pass, both for conversion and for evaluation."

#### 5. FAQ — Why do precedence and associativity matter for infix, but not for postfix/prefix?

**Q: Operator precedence and associativity matter while reading/evaluating an infix expression. Why don't they matter anymore once the expression is in postfix or prefix form?**

**A:**

In **infix**, the operators sit *between* their operands (`A + B * C`), so the order of operations is **ambiguous from position alone** — you cannot tell just by scanning left to right whether `+` or `*` should run first. That's exactly why rules are needed on top of the expression:

- **Precedence** tells you *which operator binds tighter* when two different operators compete for the same operand (`*` before `+` in `A + B * C`).
- **Associativity** tells you the order *among equal-precedence operators* (`2 ^ 3 ^ 2` → right-to-left since `^` is right-associative; `A - B - C` → left-to-right since `-` is left-associative).

Without these two rules, `A + B * C` could wrongly be read as `(A + B) * C`, or `2 ^ 3 ^ 2` could wrongly be read as `(2^3)^2`. So in infix, precedence/associativity are **external rules a reader (or parser) must apply**, because the notation itself doesn't encode order.

In **postfix** (`A B C * +`) and **prefix** (`+ A * B C`), the **position of each operator relative to its operands already fixes the order of evaluation** — there is no ambiguity left to resolve:

- In postfix, an operator always appears **immediately after** the exact two operands/sub-results it applies to. Scanning left to right and applying "operator acts on the two values just before it" always gives the one correct answer — no lookup table needed.
- In prefix, an operator always appears **immediately before** the two operands/sub-results it applies to, so a right-to-left (or recursive) scan resolves it just as unambiguously.

Precedence and associativity were only ever needed to **decide the grouping/order** in the first place. The infix-to-postfix (or infix-to-prefix) conversion step is where that decision actually gets made — using a stack, precedence comparisons, and associativity checks (see §2–3 above). Once that conversion is done, the order is **permanently baked into the structure** of the postfix/prefix string itself. Evaluating it afterward is a dumb, mechanical, single left-to-right pass with a stack ("operand → push; operator → pop two, compute, push result") that needs **zero knowledge of precedence or associativity**, because there is nothing left to disambiguate.

> **One-line interview answer:** "Infix needs precedence and associativity because the same linear sequence of symbols can be grouped in more than one way. Postfix and prefix remove that ambiguity during the conversion step itself — each operator's position already tells you exactly which operands it applies to — so evaluation afterward is just a mechanical stack pass with no precedence or associativity rules involved."

---

## Question 5

**What is Recursion? Explain how it works (base case and recursive case), and illustrate it using three classic problems — Factorial, Fibonacci, and Tower of Hanoi — giving the recurrence relation, a trace/recursion tree, and the time and space complexity for each.**

### Answer

#### 1. What is Recursion?

**Recursion** is a technique where a function calls **itself** to solve a smaller version of the same problem, until it reaches a **base case** that can be answered directly without any further calls.

> **In simple words:** it is like a Russian doll — each doll contains a smaller doll inside, until you reach the smallest one that doesn't open any further (the base case).

Every recursive function needs two parts:

| Part | Role |
|---|---|
| **Base case** | The simplest version of the problem, answered directly, without calling the function again. This stops the recursion. |
| **Recursive case** | Breaks the problem into a smaller version of itself, and calls the function again on that smaller input. |

If the base case is missing or never reached, the function keeps calling itself forever → `RecursionError: maximum recursion depth exceeded` / stack overflow.

**How it works internally:** each call is pushed onto the **call stack** as a new "stack frame" (holding that call's local variables). When the base case is hit, calls start returning and popping off the stack, one by one, combining results on the way back up.

#### 2. Factorial (direct recursion, one recursive call)

**Recurrence:** `n! = n * (n-1)!` with base case `0! = 1`

```python
def factorial(n):
    if n == 0:                      # base case
        return 1
    return n * factorial(n - 1)     # recursive case

print(factorial(4))   # 24
```

**Trace for `factorial(4)`:**

```
factorial(4) = 4 * factorial(3)
             = 4 * (3 * factorial(2))
             = 4 * (3 * (2 * factorial(1)))
             = 4 * (3 * (2 * (1 * factorial(0))))
             = 4 * (3 * (2 * (1 * 1)))
             = 24
```

| Complexity | Value | Why |
|---|---|---|
| Time | O(n) | n calls, each doing O(1) work |
| Space | O(n) | n stack frames on the call stack at the deepest point |

#### 3. Fibonacci (multiple/branching recursion)

**Recurrence:** `F(n) = F(n-1) + F(n-2)` with base cases `F(0)=0`, `F(1)=1`

```python
def fib(n):
    if n <= 1:                       # base case
        return n
    return fib(n - 1) + fib(n - 2)   # recursive case (TWO calls)

print(fib(5))   # 5
```

**Recursion tree for `fib(5)`** (shows branching and *repeated* work):

```
                         fib(5)
                      /          \
                 fib(4)          fib(3)
                /     \           /    \
           fib(3)   fib(2)   fib(2)  fib(1)
           /   \     /   \    /   \
       fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
       /   \
   fib(1) fib(0)
```

Notice `fib(3)`, `fib(2)`, `fib(1)` are computed **multiple times** — this overlapping work is why naive recursive Fibonacci is so slow.

| Complexity | Value | Why |
|---|---|---|
| Time | O(2ⁿ) | Each call branches into 2 more calls, with lots of repeated (overlapping) subproblems |
| Space | O(n) | Call stack depth only goes as deep as n (one branch at a time), even though the *total* number of calls is exponential |

> **Optimization:** storing already-computed results (memoization / DP) brings time down to O(n) — the classic recursion → DP improvement.

#### 4. Tower of Hanoi (recursion that solves a bigger structural problem)

**Problem:** Move n disks from a Source peg to a Destination peg, using an Auxiliary peg, such that:
- Only one disk moves at a time.
- A larger disk can never be placed on top of a smaller disk.

**Recurrence / idea:** to move n disks from Source to Destination:
1. Move the top (n-1) disks from Source to Auxiliary.
2. Move the remaining largest disk directly from Source to Destination.
3. Move the (n-1) disks from Auxiliary to Destination (now using Source as the auxiliary peg).

```python
def hanoi(n, source, destination, auxiliary):
    if n == 0:                                             # base case
        return
    hanoi(n - 1, source, auxiliary, destination)           # step 1
    print(f"Move disk {n} from {source} to {destination}") # step 2
    hanoi(n - 1, auxiliary, destination, source)           # step 3

hanoi(3, 'A', 'C', 'B')
```

**Output / trace for n = 3** (A=Source, C=Destination, B=Auxiliary):

```
Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C
```

→ **Total moves = 7** (matches the formula `2ⁿ - 1 = 2³ - 1 = 7`)

| Complexity | Value | Why |
|---|---|---|
| Time | O(2ⁿ) | Exactly `2ⁿ - 1` moves are required, proven by the recurrence `T(n) = 2·T(n-1) + 1` |
| Space | O(n) | Recursion (call stack) depth is n, since only one chain of nested calls is active at a time per level |

#### 5. Summary Table

| Problem | Recurrence Relation | Base Case(s) | Time | Space (stack) |
|---|---|---|---|---|
| Factorial | n! = n × (n-1)! | 0! = 1 | O(n) | O(n) |
| Fibonacci | F(n) = F(n-1) + F(n-2) | F(0)=0, F(1)=1 | O(2ⁿ) | O(n) |
| Tower of Hanoi | T(n) = 2·T(n-1) + 1 | T(0) = 0 | O(2ⁿ) | O(n) |

> **Key line for interview:** "Every recursive solution needs a base case to stop it and a recursive case that reduces the problem. Factorial is **linear** recursion (one call per level → O(n) time). Fibonacci and Tower of Hanoi are both **exponential** in time (O(2ⁿ)) because each call branches into two more calls or two sub-moves, but all three only use **O(n) space** because the call stack depth never exceeds n."

---

## Question 6

**What is a Queue? Explain the FIFO principle, implement it using both an array and a linked list, and explain why a simple array-based queue runs into problems with repeated enqueue/dequeue operations.**

### Answer

#### 1. What is a Queue? (FIFO Principle)

A **Queue** is a linear data structure that follows **FIFO — First In, First Out**. The element inserted **first** is removed **first**. Insertion happens at one end (**rear**) and removal happens at the other end (**front**).

> **In simple words:** it is like a ticket counter line — the person who joined the line first gets served first; new people join only at the back.

**Core operations:**

| Operation | Description |
|---|---|
| `enqueue(x)` | Insert x at the rear |
| `dequeue()` | Remove and return the element at the front |
| `peek()` / `front()` | Look at the front element without removing it |
| `isEmpty()` | Check whether the queue has no elements |
| `isFull()` | (array version only) Check if capacity is reached |

#### 2. Array-based Implementation (simple, non-circular)

Uses a fixed-size array with two pointers: `front` and `rear`.

```python
class SimpleQueue:
    def __init__(self, capacity):
        self.arr = [None] * capacity
        self.capacity = capacity
        self.front = 0
        self.rear = -1
        self.count = 0

    def is_empty(self):
        return self.count == 0

    def is_full(self):
        return self.count == self.capacity

    def enqueue(self, x):
        if self.is_full():
            raise OverflowError("Queue is full")
        self.rear += 1
        self.arr[self.rear] = x
        self.count += 1

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        x = self.arr[self.front]
        self.front += 1
        self.count -= 1
        return x

q = SimpleQueue(5)
q.enqueue("A"); q.enqueue("B"); q.enqueue("C")
print(q.dequeue())   # A
print(q.dequeue())   # B
```

#### 3. Linked-List-based Implementation

Uses `head` (front) and `tail` (rear) pointers. `enqueue` = add a new node after `tail`; `dequeue` = remove `head`. With a tail pointer, both are O(1) — no need to walk the list.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedQueue:
    def __init__(self):
        self.head = None   # front
        self.tail = None   # rear

    def is_empty(self):
        return self.head is None

    def enqueue(self, x):
        new_node = Node(x)
        if self.tail is None:              # empty queue
            self.head = self.tail = new_node
        else:
            self.tail.next = new_node
            self.tail = new_node

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        x = self.head.data
        self.head = self.head.next
        if self.head is None:               # queue became empty
            self.tail = None
        return x

q = LinkedQueue()
q.enqueue("A"); q.enqueue("B"); q.enqueue("C")
print(q.dequeue())   # A
```

#### 4. Problem with a simple (non-circular) array queue

`front` only moves **forward** and never comes back, even after elements are dequeued. So the slots before `front` become "dead" — empty, but unusable — because `rear` always increases and never reuses them. Eventually `rear` reaches the end of the array and the queue reports "full", even though most of its actual elements have already left.

**Example trace, capacity = 5:**

| Step | front | rear | Array |
|---|---|---|---|
| enqueue A, B, C | 0 | 2 | `[A, B, C, _, _]` |
| dequeue, dequeue | 2 | 2 | `[_, _, C, _, _]` (only 1 real element "C", but 2 slots wasted forever) |
| enqueue D, E | 2 | 4 | `[_, _, C, D, E]` |
| enqueue F | — | — | **ERROR: "Queue is full"** (rear hit index 4, even though only 3 elements actually exist) |

This wasted space is exactly the problem a **circular queue** fixes (see Question 7) — by wrapping `rear` and `front` back to index 0 using the modulo operator once they reach the end of the array.

---

## Question 7

**What is a Circular Queue, and how does it solve the problem of wasted space in a simple array-based queue? Implement it and trace through a sequence of enqueue/dequeue operations, including how you detect "full" vs "empty."**

### Answer

#### 1. What is a Circular Queue?

A **Circular Queue** is an array-based queue where the array is treated as **circular** — after the last index, the next position wraps back to index 0 using the modulo (`%`) operator. This reuses slots freed by dequeue instead of leaving them permanently wasted.

> **In simple words:** imagine a circular parking lot — once you reach the last slot, the next car parks back at slot 1 if it's free, instead of saying "lot full" when earlier slots are actually empty.

#### 2. Key Idea

```
rear  = (rear + 1) % capacity     # on enqueue
front = (front + 1) % capacity    # on dequeue
```

A separate `count` variable tracks how many elements are currently stored:

| Check | Condition |
|---|---|
| `isEmpty()` | `count == 0` |
| `isFull()` | `count == capacity` |

> Using `count` avoids the classic ambiguity of "front == rear" meaning **both** empty and full in some other designs.

#### 3. Implementation

```python
class CircularQueue:
    def __init__(self, capacity):
        self.arr = [None] * capacity
        self.capacity = capacity
        self.front = 0
        self.rear = -1
        self.count = 0

    def is_empty(self):
        return self.count == 0

    def is_full(self):
        return self.count == self.capacity

    def enqueue(self, x):
        if self.is_full():
            raise OverflowError("Queue is full")
        self.rear = (self.rear + 1) % self.capacity
        self.arr[self.rear] = x
        self.count += 1

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        x = self.arr[self.front]
        self.front = (self.front + 1) % self.capacity
        self.count -= 1
        return x
```

#### 4. Trace (capacity = 5, indices 0–4)

| Operation | front | rear | count | Array (index 0..4) |
|---|---|---|---|---|
| start | 0 | -1 | 0 | `[_, _, _, _, _]` |
| enqueue(A) | 0 | 0 | 1 | `[A, _, _, _, _]` |
| enqueue(B) | 0 | 1 | 2 | `[A, B, _, _, _]` |
| enqueue(C) | 0 | 2 | 3 | `[A, B, C, _, _]` |
| dequeue → A | 1 | 2 | 2 | `[_, B, C, _, _]` |
| dequeue → B | 2 | 2 | 1 | `[_, _, C, _, _]` |
| enqueue(D) | 2 | 3 | 2 | `[_, _, C, D, _]` |
| enqueue(E) | 2 | 4 | 3 | `[_, _, C, D, E]` |
| enqueue(F) | 2 | **0** | 4 | `[F, _, C, D, E]` ← **wrapped!** rear went 4 → 0 |
| enqueue(G) | 2 | 1 | 5 | `[F, G, C, D, E]` ← **full** (count == capacity) |
| enqueue(H) | — | — | — | **ERROR: "Queue is full"** |

Notice `rear` wrapped from index 4 back to index 0 (reusing the slot freed earlier by dequeuing A) instead of reporting "full" too early — this is exactly the wasted-space problem from Question 6, solved.

---

## Question 8

**What is a Deque (double-ended queue)? Explain its operations, how it can be implemented (array/doubly linked list), and how it generalizes both a Stack and a Queue. Give a real-world use case.**

### Answer

#### 1. What is a Deque?

A **Deque** (Double-Ended Queue, pronounced "deck") is a linear data structure that allows insertion **and** removal from **both** ends — front and rear — unlike a normal queue (insert only at rear, remove only at front) or a stack (insert/remove only at one end).

> **In simple words:** it is like a line at a buffet where people can join OR leave from EITHER end of the line, not just one.

**Core operations** (all O(1)):

| Operation | Description |
|---|---|
| `insertFront(x)` | Add x at the front |
| `insertRear(x)` | Add x at the rear |
| `deleteFront()` | Remove and return the front element |
| `deleteRear()` | Remove and return the rear element |
| `getFront()` / `getRear()` | Peek at either end without removing |

#### 2. Implementation — Doubly Linked List (the natural fit)

Each node has both `prev` and `next` pointers, so inserting/removing at either end is O(1).

```python
class DNode:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

class Deque:
    def __init__(self):
        self.head = None   # front
        self.tail = None   # rear

    def insert_front(self, x):
        node = DNode(x)
        if self.head is None:
            self.head = self.tail = node
        else:
            node.next = self.head
            self.head.prev = node
            self.head = node

    def insert_rear(self, x):
        node = DNode(x)
        if self.tail is None:
            self.head = self.tail = node
        else:
            node.prev = self.tail
            self.tail.next = node
            self.tail = node

    def delete_front(self):
        x = self.head.data
        self.head = self.head.next
        if self.head: self.head.prev = None
        else: self.tail = None
        return x

    def delete_rear(self):
        x = self.tail.data
        self.tail = self.tail.prev
        if self.tail: self.tail.next = None
        else: self.head = None
        return x

d = Deque()
d.insert_rear(2); d.insert_rear(3)   # [2, 3]
d.insert_front(1)                    # [1, 2, 3]
print(d.delete_rear())               # 3  -> [1, 2]
print(d.delete_front())              # 1  -> [2]
```

> A **circular array** (two pointers, modulo wrap-around on both ends) is also a valid implementation, extending Question 7's circular queue to allow movement in either direction.

#### 3. How a Deque generalizes both a Stack and a Queue

| Using only... | Behaves like |
|---|---|
| `insertFront` + `deleteFront` (one end only) | **Stack** (LIFO) |
| `insertRear` + `deleteFront` (opposite ends) | **Queue** (FIFO) |

So a Deque is a superset: Stack and Queue are just "restricted" ways of using a Deque.

#### 4. Real-world use case

**Browser history** with both Back and Forward buttons: visiting a new page does `insertRear`; pressing Back does `deleteRear` and remembers it for Forward; this two-directional movement naturally needs operations at both ends.

Another classic example: the **Sliding Window Maximum** problem, where a deque stores candidate indices and elements are added/removed from both ends as the window slides, giving an O(n) overall solution.

---

## Question 9

**What is a Priority Queue? How does it differ from a normal queue, and how is it typically implemented (using a heap)? Walk through inserting a few elements with priorities and extracting them in order.**

### Answer

#### 1. What is a Priority Queue?

A **Priority Queue** is a data structure where every element has a **priority**, and the element with the highest priority (or lowest, in a min-priority-queue) is removed first — regardless of the order it was inserted in.

> **In simple words:** it is like a hospital emergency room — a patient with a critical injury is treated before someone who arrived earlier but only has a minor issue. Arrival order does NOT decide the order of service; urgency does.

#### 2. Difference from a normal Queue

| Point | Normal Queue (FIFO) | Priority Queue |
|---|---|---|
| Removal order | Whoever arrived **first** | Whoever has the **highest** (or lowest) priority |
| Arrival order | Decides everything | Irrelevant — only priority matters |
| Real-life example | Ticket counter line | Hospital emergency room, OS process scheduling |

#### 3. Typical Implementation — a Heap

A naive implementation (unsorted list: O(n) to find the min/max each time, or a sorted list: O(n) to insert) is too slow. A **binary heap** (min-heap or max-heap) gives:

| Operation | Time |
|---|---|
| Insert | O(log n) |
| Extract min/max | O(log n) |
| Peek min/max | O(1) |

This is why Python's `heapq`, Java's `PriorityQueue`, and C++'s `priority_queue` are all heap-based.

```python
import heapq

pq = []
heapq.heappush(pq, (5, "Task A"))   # (priority, item) — lower number =
heapq.heappush(pq, (1, "Task B"))   # higher priority (min-heap)
heapq.heappush(pq, (3, "Task C"))

while pq:
    priority, task = heapq.heappop(pq)
    print(priority, task)
# Output (extracted in priority order, NOT insertion order):
# 1 Task B
# 3 Task C
# 5 Task A
```

#### 4. Walk-through: insert (5, A), (1, B), (3, C) into a min-heap

| Step | Action | Heap state |
|---|---|---|
| Insert (5, A) | — | `[(5,A)]` |
| Insert (1, B) | (1,B) < parent (5,A) → bubbles up | `[(1,B), (5,A)]` |
| Insert (3, C) | placed as child of (1,B); 3 > 1, no bubble-up | `[(1,B), (5,A), (3,C)]` |
| Extract | pop (1,B) [root], move last (3,C) to root, sift down | `[(3,C), (5,A)]` |
| Extract | pop (3,C), move (5,A) to root | `[(5,A)]` |
| Extract | pop (5,A) | heap empty |

**Extraction order:** B (priority 1), C (priority 3), A (priority 5) — exactly sorted by priority, **not** by the order B, A, C were inserted (which was A, B, C).

---

## Question 10

**Explain how a Queue is used in Breadth-First Search (BFS) and in task/CPU scheduling. Why must a queue (not a stack) be used for BFS, and how does a circular queue help in buffering (e.g., a producer-consumer scenario)?**

### Answer

#### 1. Queue in BFS (Breadth-First Search)

BFS visits a graph/tree **level by level** — all nodes 1 step away first, then all nodes 2 steps away, and so on. A queue's FIFO order gives exactly this: the node discovered **earliest** (i.e., the nearest one) is also processed **earliest**.

> **In simple words:** it is like ripples spreading in water — the nearest ripple is seen before the next, outer one.

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    q = deque([start])
    order = []
    while q:
        node = q.popleft()        # dequeue -> FIFO
        order.append(node)
        for nb in graph[node]:
            if nb not in visited:
                visited.add(nb)
                q.append(nb)       # enqueue
    return order
```

**Why a queue and not a stack?** A queue returns nodes in the **same order they were discovered** (nearest first). A stack (LIFO) would instead return the most recently discovered node, which dives deep down one path before finishing nearby nodes — that is no longer BFS, it becomes DFS, and it loses the "shortest path in an unweighted graph" guarantee that BFS provides.

#### 2. Queue in Task / CPU Scheduling

In **Round Robin** CPU scheduling, processes are kept in a queue in the order they arrive. Each process gets a fixed time slice; if it isn't finished, it is put back at the **rear** of the queue (so it's basically a circular queue of process IDs) to wait its turn again. This way, no process waits forever (fairness) and all processes get a turn in order.

> **Real-life parallel:** a printer queue — each document gets a few pages printed in turn, cycling through, rather than printing one huge document fully before starting the next.

#### 3. Circular Queue for Buffering (Producer–Consumer)

A fixed-size circular buffer is used when one part of a system (**producer**) generates data faster or at different times than another part (**consumer**) processes it — e.g., keyboard input buffer, audio/video streaming buffer, or an OS I/O buffer.

- Producer calls `enqueue()` to add new data at the rear.
- Consumer calls `dequeue()` to remove data from the front.
- Because it's **circular**, once the buffer reaches its last index, new data wraps around to reuse space already consumed — no shifting, no wasted memory (exactly like Question 7's circular queue).
- If the buffer becomes **full** (producer faster than consumer), the producer must wait; if it becomes **empty** (consumer faster), the consumer must wait. This is the basis of bounded producer-consumer queues in real operating systems and streaming systems.

> **Key line for interview:** "A queue's FIFO order is what gives BFS its 'nearest-first' shortest-path property and gives CPU scheduling its fairness. A circular queue adds efficient, constant-space buffering by reusing freed slots — essential wherever a producer and consumer work at different speeds."

---

## Question 15

**Explain inorder, preorder, postorder, and level-order traversal of a binary tree. Construct a sample binary tree and show the output of each traversal, and explain a real use case for each.**

### Answer

#### Sample Binary Tree used for all four traversals

```
          1
        /   \
       2       3
      / \     / \
     4   5   6   7
```

#### 1. Inorder Traversal (Left, Node, Right)

Visit the left subtree, then the node, then the right subtree.

**Output:** `4 2 5 1 6 3 7`

```python
def inorder(node, out):
    if node:
        inorder(node.left, out)
        out.append(node.val)
        inorder(node.right, out)
```

> **Use case:** For a Binary **Search** Tree specifically, inorder gives elements in **sorted** order — e.g., printing all student roll numbers in order, or getting a sorted list without a separate sort step.

#### 2. Preorder Traversal (Node, Left, Right)

Visit the node first, then left subtree, then right subtree.

**Output:** `1 2 4 5 3 6 7`

```python
def preorder(node, out):
    if node:
        out.append(node.val)
        preorder(node.left, out)
        preorder(node.right, out)
```

> **Use case:** Used to **copy/clone** a tree (create the root first, then attach children) or to **serialize** a tree to a file/string, since the root always appears before its children — rebuilding from this order is straightforward.

#### 3. Postorder Traversal (Left, Right, Node)

Visit left subtree, then right subtree, then the node itself.

**Output:** `4 5 2 6 7 3 1`

```python
def postorder(node, out):
    if node:
        postorder(node.left, out)
        postorder(node.right, out)
        out.append(node.val)
```

> **Use case:** Used to **delete** a tree safely (children are freed before their parent, so you never lose a reference to a node you still need to delete) and to evaluate an **expression tree** (operands before the operator that uses them).

#### 4. Level-order Traversal (Breadth-First, level by level)

Visit all nodes level by level, left to right, using a **queue**.

**Output:** `1 2 3 4 5 6 7`

```python
from collections import deque

def level_order(root):
    if not root:
        return []
    q = deque([root])
    out = []
    while q:
        node = q.popleft()
        out.append(node.val)
        if node.left:  q.append(node.left)
        if node.right: q.append(node.right)
    return out
```

> **Use case:** Used to print a tree level by level (like an org chart), to find the **shortest path / minimum depth** in a tree, and for serializing a tree in a way that preserves its exact shape (e.g., LeetCode-style tree serialization).

#### Summary Table

| Traversal | Order | Typical Use Case |
|---|---|---|
| Inorder | Left, Node, Right | Sorted output from a BST |
| Preorder | Node, Left, Right | Copy/clone a tree, serialization |
| Postorder | Left, Right, Node | Delete a tree, expression evaluation |
| Level-order | Level by level (BFS) | Print level by level, shortest path / min depth |

> **Key line for interview:** "Inorder, preorder, and postorder are all **depth-first** (use recursion or a stack); level-order is **breadth-first** (uses a queue). Which one to pick depends on when you need the root relative to its children — before both children (preorder), after both (postorder), or in between (inorder) — and level-order is the only one that naturally understands 'depth' or 'level' of a node."

---

## Question 16

**Explain how insertion, deletion, and search work in a Binary Search Tree. Walk through inserting a few values to build a BST, then delete a node covering all three deletion cases (leaf, one child, two children with inorder successor/predecessor).**

### Answer

#### 1. BST Property (recap)

For every node: all values in its **left** subtree are **smaller**, and all values in its **right** subtree are **larger**. This property is what makes search fast — at every node, you can eliminate one whole subtree.

#### 2. Insertion — O(h), h = height of tree (O(log n) if balanced)

Compare the new value with the current node: go left if smaller, go right if larger, until you find an empty spot, then place it there.

```python
def insert(root, key):
    if root is None:
        return Node(key)
    if key < root.key:
        root.left = insert(root.left, key)
    else:
        root.right = insert(root.right, key)
    return root
```

Build a BST by inserting: `50, 30, 70, 20, 40, 60`

```
          50
        /    \
      30      70
     /  \    /
   20   40  60
```

#### 3. Search — O(h)

Compare the target with the current node: equal → found; smaller → go left; larger → go right. If you hit an empty spot, it's not there.

```python
def search(root, key):
    if root is None or root.key == key:
        return root
    if key < root.key:
        return search(root.left, key)
    return search(root.right, key)

search(root, 60)  # compares: 50 -> 70 -> 60 -> FOUND (3 steps, not 6)
```

#### 4. Deletion — the 3 cases (O(h))

To delete a node X:

| Case | Situation | How to handle |
|---|---|---|
| **1 — Leaf** | X has no children | Simply remove it; set the parent's pointer to `None`. Example: delete 20 → parent (30) just drops the left link. |
| **2 — One child** | X has exactly one child | Replace X with its single child (skip X, link parent directly to X's child). Example: delete 70 (only has left child 60) → 60 takes 70's place directly under 50. |
| **3 — Two children** | X has both children | Cannot just remove X. Replace X's value with its **inorder successor** (smallest value in its right subtree) — or its **inorder predecessor** (largest in left subtree) — then delete that successor/predecessor, which becomes a Case 1 or Case 2 deletion. |

**Example (Case 3):** delete 50 (root, has two children 30 and 70). Inorder successor of 50 = smallest in right subtree = 60. Copy 60 into the root, then delete the old 60 (now a leaf):

```
          60
        /    \
      30      70
     /  \
   20   40
```

```python
def delete(root, key):
    if root is None:
        return root
    if key < root.key:
        root.left = delete(root.left, key)
    elif key > root.key:
        root.right = delete(root.right, key)
    else:                               # found the node to delete
        if root.left is None:           # Case 1 (no child) or
            return root.right           #   Case 2 (only right child)
        if root.right is None:          # Case 2 (only left child)
            return root.left
        # Case 3: two children -> find inorder successor
        succ = root.right
        while succ.left:
            succ = succ.left
        root.key = succ.key             # copy successor's value
        root.right = delete(root.right, succ.key)  # delete successor
    return root
```

#### 5. Complexity Summary

| Operation | Average (balanced) | Worst case (skewed, like a list) |
|---|---|---|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

> **Key line for interview:** "Insertion and search just walk down comparing values. Deletion is the tricky one because of the two-children case — you can't remove the node outright, so you borrow its inorder successor (or predecessor) to keep the BST property intact, then delete that borrowed node instead, which is always a simpler Case 1 or Case 2 deletion."

---

## Question 17

**What is a balanced binary search tree, and why is it needed over a plain BST (think: skewed tree problem)? Explain the concept of rotations in an AVL tree (LL, RR, LR, RL) with a worked example, and briefly contrast how a Red-Black tree maintains balance differently.**

### Answer

#### 1. Why do we need a "balanced" BST? (the skewed tree problem)

A plain BST's O(log n) search/insert/delete only holds true if the tree stays roughly "bushy." If values are inserted in **sorted order**, every new node becomes the right (or left) child of the previous one, and the tree degenerates into something that behaves like a **linked list** — height becomes n instead of log n.

**Example:** inserting 10, 20, 30, 40, 50 in order into a plain BST:

```
10
  \
   20
     \
      30
        \
         40
           \
            50          height = 5, search(50) takes 5 steps
```

A **balanced BST** automatically re-arranges itself (via rotations) after every insert/delete so its height stays close to log n, guaranteeing O(log n) operations no matter what order values arrive in.

#### 2. AVL Tree — balance using height and rotations

An AVL tree keeps, for every node, the **balance factor** = `height(left subtree) - height(right subtree)` within `{-1, 0, +1}`. If an insertion or deletion pushes any node's balance factor to -2 or +2, a **rotation** is performed to restore balance.

There are 4 rotation cases (named by the "shape" of the imbalance):

**LL (Left-Left)** — imbalance caused by inserting into the left subtree of the left child → fix with a single **right rotation**.

```
Before (imbalanced):       After (RIGHT rotation at 30):
      30                             20
     /                              /  \
   20                             10    30
  /
10
```

**RR (Right-Right)** — mirror image of LL → fix with a single **left rotation**.

```
Before:                    After (LEFT rotation at 10):
10                                   20
  \                                 /  \
   20                             10    30
     \
      30
```

**LR (Left-Right)** — imbalance caused by inserting into the right subtree of the left child → fix with a **left rotation** on the child, then a **right rotation** on the node (a "double rotation").

```
Before:              After left-rotate(10):   After right-rotate(30):
   30                       30                        20
  /                        /                         /  \
10                       20                        10    30
  \                      /
   20                  10
```

**RL (Right-Left)** — mirror image of LR → right rotation on the child, then left rotation on the node.

**Worked Example** — insert 10, 20, 30 into an empty AVL tree:

| Step | Action |
|---|---|
| Insert 10 | `[10]` |
| Insert 20 | 10 has right child 20, balance factor OK (-1) |
| Insert 30 | 10 → 20 → 30 (all right children) → balance factor of 10 becomes -2 → **RR case** → single left rotation at 10 |

**Result:**

```
     20
    /  \
  10    30         (balanced again, height = 2)
```

#### 3. Red-Black Tree — balance using colors, not strict height

A Red-Black tree is also a self-balancing BST, but instead of tracking exact heights, each node is colored **red** or **black** and the tree maintains these rules:

1. The root is always black.
2. No two red nodes can be adjacent (a red node's children must be black).
3. Every path from a node to its descendant null leaves has the same number of black nodes ("black-height").

These rules guarantee the longest path is never more than **twice** the shortest path — a looser guarantee than AVL's strict balance factor, but it means **fewer rotations** are needed on average after an insert/delete (Red-Black trees often just **recolor** nodes instead of rotating). This is why Red-Black trees are used in Java's `TreeMap`, C++'s `std::map`, and the Linux kernel scheduler — they favor faster insert/delete over AVL's slightly faster lookups.

#### 4. AVL vs Red-Black — quick comparison

| Point | AVL Tree | Red-Black Tree |
|---|---|---|
| Balance rule | Strict: balance factor in {-1, 0, +1} | Looser: colors + black-height rule |
| Lookup speed | Slightly faster (tree is more tightly balanced) | Slightly slower (tree can be a bit taller) |
| Insert/Delete speed | More rotations needed | Fewer rotations (often just recoloring) |
| Used in | Databases needing fast reads (some DB indexes) | Java `TreeMap`, C++ `map`, Linux kernel scheduler |

> **Key line for interview:** "A plain BST can degrade to O(n) if data arrives sorted — that's the skewed tree problem. AVL trees fix this with strict height-balance and up to 4 rotation cases (LL, RR, LR, RL). Red-Black trees fix the same problem more cheaply using color rules instead of exact heights, trading a slightly taller tree for fewer rotations on insert/delete."

---

## Question 18

**What is a Heap? Explain the difference between a min-heap and a max-heap, how the heapify operation works, and how Heap Sort uses a heap to sort an array in O(n log n) time with O(1) extra space.**

### Answer

#### 1. What is a Heap?

A **Heap** is a complete binary tree (every level is fully filled except possibly the last, which fills left to right) that satisfies the **heap property**, usually stored directly in an **array** (no pointers needed) using the rule:

```
For a node at index i:
  left child  = 2*i + 1
  right child = 2*i + 2
  parent      = (i - 1) // 2
```

#### 2. Min-Heap vs Max-Heap

| Type | Heap Property | Root is... |
|---|---|---|
| Min-Heap | Every parent ≤ both its children | the **smallest** element |
| Max-Heap | Every parent ≥ both its children | the **largest** element |

**Example Max-Heap** stored as array `[90, 70, 80, 20, 60, 50]`:

```
          90
        /    \
      70      80
     /  \    /
   20   60  50
```

(Every parent is ≥ its children: 90≥70,80; 70≥20,60; 80≥50.)

#### 3. Heapify — the core operation

"Heapify" fixes the heap property at a **single** subtree rooted at index `i`, assuming its children are already valid heaps. It compares node `i` with its children; if a child violates the heap property, swap and recursively heapify downward ("sift down").

```python
def max_heapify(arr, n, i):
    largest = i
    left, right = 2*i + 1, 2*i + 2
    if left < n and arr[left] > arr[largest]:
        largest = left
    if right < n and arr[right] > arr[largest]:
        largest = right
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        max_heapify(arr, n, largest)   # fix the subtree we disturbed
```

To **build** a heap from an unsorted array, call heapify on every non-leaf node, starting from the **last non-leaf node up to the root** (bottom-up) → this builds the whole heap in **O(n)** total, not O(n log n), due to how the work shrinks at each level.

```python
def build_max_heap(arr):
    n = len(arr)
    for i in range(n // 2 - 1, -1, -1):
        max_heapify(arr, n, i)
```

#### 4. Heap Sort — using the heap to sort

**Idea:** build a max-heap, then repeatedly swap the root (the current largest element) with the **last** element of the heap, shrink the heap by one, and re-heapify the root. This places the largest, then next-largest, etc., at the end of the array, one at a time.

```python
def heap_sort(arr):
    n = len(arr)
    build_max_heap(arr)
    for end in range(n - 1, 0, -1):
        arr[0], arr[end] = arr[end], arr[0]   # move max to the end
        max_heapify(arr, end, 0)               # re-heapify shrunk heap
    return arr

print(heap_sort([9, 4, 7, 1, 8]))   # [1, 4, 7, 8, 9]
```

**Trace** (array `[9, 4, 7, 1, 8]`):

| Step | Action | Array |
|---|---|---|
| Build max-heap | already a valid max-heap here | `[9, 4, 7, 1, 8]` |
| Swap root↔end, heapify[0..3] | | `[8, 4, 7, 1, 9]` |
| Swap root↔end, heapify[0..2] | | `[1, 4, 7, 8, 9]` |
| Swap root↔end, heapify[0..1] | | `[1, 4, 7, 8, 9]` |
| Swap root↔end | | `[1, 4, 7, 8, 9]` |

**Final sorted array:** `[1, 4, 7, 8, 9]`

#### 5. Complexity

| Operation | Time | Space |
|---|---|---|
| Build heap | O(n) | O(1) extra (done in-place on the input array) |
| Heapify (one call) | O(log n) | O(1) (or O(log n) if recursive, due to call stack) |
| Heap Sort (total) | O(n log n) | O(1) extra — in-place, unlike Merge Sort which needs O(n) extra |

> **Key line for interview:** "A heap is just a complete binary tree stored as an array, using index math instead of pointers. Heapify restores the heap property in O(log n) by sifting a node down; building a whole heap bottom-up is O(n) overall. Heap Sort repeatedly extracts the max (swap root to the end, shrink, re-heapify) to sort in-place in O(n log n) time with only O(1) extra space — the key advantage over Merge Sort, which needs O(n) extra space for the same time complexity."
