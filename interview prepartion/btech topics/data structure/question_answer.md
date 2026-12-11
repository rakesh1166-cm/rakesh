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

> **Note:** Full answers for Q3–Q6 above (with code, traces, and tables) are in [`prog,oop and data-structure.md`](<../prog,oop and data-structure/prog,oop and data-structure.md>). Q1, Q2, Q7, Q8, and Q9 have their full answers below.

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
