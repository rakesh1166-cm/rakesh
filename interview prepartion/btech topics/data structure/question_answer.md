# Data Structures — Questions & Answers

A consolidated Q&A reference on Time Complexity, Space Complexity, Big O,
Big Omega, and Big Theta notation.

---

## Index of All Data Structure Questions

**From this file**

1. Explain Time Complexity and Space Complexity of an algorithm. Also explain Big O Notation — its types, examples, and its role in algorithm analysis.
2. What are the different types of asymptotic notation used to describe an algorithm's time complexity? Explain Big O, Big Omega, and Big Theta, and state which case (best, worst, or average) each is typically associated with, with an example.
2.1. Given five real Laravel performance scenarios (N+1 queries, `in_array()` vs hash lookup, per-row vs batch insert, load-all vs SQL `LIMIT`, small vs large JSON payload), find the performance bottleneck in each, explain why the time differs in Big-O terms, and show how to measure it in code.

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
8. Convert a given infix expression to postfix (and to prefix) using a stack, explaining the role of operator precedence and associativity (e.g., right-associative `^`) with a worked example. Then evaluate both the postfix and the prefix expression using a stack.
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

**From this file — Graph Traversals: BFS & DFS**

19. What is BFS (Breadth-First Search)? Explain how it works using a queue, and trace it on an example graph.
20. What is DFS (Depth-First Search)? Explain how it works using recursion/a stack, and trace it on the same example graph.
21. What are the differences between BFS and DFS, and when would you use one over the other?

**From this file — Shortest Path: Dijkstra & Bellman-Ford**

22. Explain Dijkstra's algorithm for finding the shortest path from a source to all other nodes. Walk through a worked example with a small weighted graph.
23. Explain the Bellman-Ford algorithm for finding shortest paths, including how it handles negative edge weights. Walk through a worked example.
24. What is the difference between Dijkstra's and Bellman-Ford's algorithms? When would you need to use Bellman-Ford instead of Dijkstra?

**From this file — Minimum Spanning Tree: Prim's & Kruskal's**

25. What is a Minimum Spanning Tree (MST)? Explain Prim's algorithm and walk through a worked example.
26. Explain Kruskal's algorithm for finding a Minimum Spanning Tree, including how it avoids cycles using Union-Find. Walk through a worked example.
27. What is the difference between Prim's and Kruskal's algorithms, and when would you prefer one over the other?

**From this file — Sorting Algorithms**

28. Explain Bubble Sort, Selection Sort, and Insertion Sort. Trace each one step by step on the same example array, and compare their time and space complexity.
29. Explain Merge Sort and Quick Sort. Trace each one step by step on an example array, and compare their time/space complexity and stability.
30. Explain Counting Sort, Radix Sort, and Bucket Sort. Trace each one step by step on an example array, and explain when a non-comparison sort is preferred over a comparison-based sort.

**From this file — Backtracking**

31. What is Backtracking? Explain the general approach and illustrate it with the N-Queens problem, including a worked example.
32. How does backtracking generate all Subsets and all Permutations of a set, and how is it used to solve a Sudoku puzzle? Explain with examples.

**From this file — Advanced & Applied Topics**

33. How do you choose the right data structure for a given problem? Walk through the decision-making process with examples of common scenarios.
34. How do core data structures (arrays, linked lists, stacks, queues, trees, heaps, hash tables, graphs) map to real-world systems like databases, operating systems, and caches? Give concrete examples.

**From this file — Hashing**

35. What is a hash function, and how does a hash table use it to give O(1) average-case insert/search/delete? What makes a hash function "good"?
   - 35.1 What is a collision, and how do chaining and open addressing (linear probing, quadratic probing, double hashing) each handle it? Compare them.
   - 35.2 What is load factor, and why and how does a hash table rehash when it grows too large?
   - 35.3 Where is hashing actually used in real systems — sets, maps, caching, frequency counting?

> **Note:** Full answers for Q3–Q6 above (with code, traces, and tables) are in [`prog,oop and data-structure.md`](<../prog,oop and data-structure/prog,oop and data-structure.md>). Q1, Q2, Q7–Q34 have their full answers below.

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

**Plain one-line reference** (`Type O(notation) - what drives the growth - example`):

```text
Constant O(1) - One direct operation - Array access by index
Logarithmic O(log n) - Keep only half the elements after each check - Binary search
Linear O(n) - Check each element once - Linear search
Linearithmic O(n log n) - Process all n elements at each of log n levels - Merge sort
Quadratic O(n²) - Compare every pair of elements - Bubble sort
Cubic O(n³) - Do n steps for each of n² result cells - Standard matrix multiplication
Exponential O(2ⁿ) - Make two choices for each element - Explore all subsets using include or skip
Factorial O(n!) - Choose from n options, then n − 1, then n − 2, and so on - Try every permutation
```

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

## Question 2.1

**Given five real Laravel performance scenarios — eager loading vs N+1 queries, `in_array()` scan vs hash lookup, one-row-at-a-time insert vs batch insert, loading all rows vs a SQL `LIMIT`, and encoding a small vs large JSON tags array — find the performance bottleneck in each, explain why the time differs (in Big-O terms), and show how you'd measure it in code.**

### Answer

#### Measure, don't guess

Before touching code, it helps to estimate where the time is likely going: a loop firing one database query per iteration ("N+1 queries"), an O(n × m) nested scan instead of a hash lookup, a one-row-per-INSERT import, loading far more rows into PHP than you'll ever display, or encoding/storing a payload bigger than it needs to be. The actual millisecond numbers always depend on the machine, dataset, and database — so the right habit is to **measure**, not assume:

```php
function measure(string $label, callable $operation): void
{
    $start = hrtime(true);
    $operation();
    $elapsedMs = (hrtime(true) - $start) / 1_000_000;

    printf("%s: %.2f ms\n", $label, $elapsedMs);
}
```

Run each version several times, compare the **median** elapsed time (the first run is often slower due to caching), and record a second metric alongside the time — SQL query count for database-heavy code, or peak PHP memory for code that loads/builds large arrays. That second number is what actually *explains* the result.

#### 1. Load organizer names for 100 listings — N+1 queries vs eager loading

**Bottleneck:** Querying the relationship **inside the loop** sends one extra SQL query per row — for 100 listings, up to 101 round trips instead of 2.

```php
measure('Query inside loop', function () {
    $listings = Listing::query()->orderBy('id')->limit(100)->get();

    foreach ($listings as $listing) {
        $name = $listing->organizer()->first()?->name;   // 1 query PER listing
    }
});

measure('Eager loading', function () {
    $listings = Listing::query()
        ->with('organizer')                               // 2 queries TOTAL
        ->orderBy('id')
        ->limit(100)
        ->get();

    foreach ($listings as $listing) {
        $name = $listing->organizer?->name;               // already loaded, no query
    }
});
```

**Why the time changes:** Both loops do the same O(n) PHP work for n listings — the difference is entirely in database round trips. At ~2 ms per round trip, 101 queries ≈ 202 ms versus ~4 ms for 2 queries. This is the classic **N+1 query problem**; `->with('organizer')` (eager loading) is the fix.

#### 2. Match 1,000 listing IDs against 1,000 published IDs — linear scan vs hash lookup

**Bottleneck:** `in_array()` inside a loop re-scans the whole second array on every check — O(n × m) comparisons instead of O(n + m).

```php
// $listingIds and $publishedIds are both arrays of 1,000 integer IDs.

measure('Scan for each ID', function () use ($listingIds, $publishedIds) {
    $count = 0;
    foreach ($listingIds as $id) {
        if (in_array($id, $publishedIds, true)) {   // re-scans up to 1,000 IDs, EVERY time
            $count++;
        }
    }
});

measure('Build a lookup once', function () use ($listingIds, $publishedIds) {
    $published = array_fill_keys($publishedIds, true);   // O(m) one-time setup
    $count = 0;
    foreach ($listingIds as $id) {
        if (isset($published[$id])) {                     // O(1) hash lookup
            $count++;
        }
    }
});
```

**Why the time changes:** In the worst case (no matches at all), the first version performs up to 1,000 × 1,000 = 1,000,000 comparisons. The second does 1,000 insertions + 1,000 lookups — O(n + m) expected time, at the cost of O(m) extra memory for the lookup array. A classic "trade memory for time."

#### 3. Import 5,000 listings — one INSERT per row vs batch insert

**Bottleneck:** Sending one `INSERT` per row pays the database round-trip cost 5,000 times, even though the rows written are identical either way.

```php
// $rows contains 5,000 valid listings ready for a query-builder insert.
// Run each measurement separately, resetting the DB to the same state first.

measure('One insert per row', function () use ($rows) {
    foreach ($rows as $row) {
        DB::table('listings')->insert($row);        // 5,000 round trips
    }
});

measure('Insert in batches of 500', function () use ($rows) {
    foreach (array_chunk($rows, 500) as $batch) {
        DB::table('listings')->insert($batch);       // 10 round trips
    }
});
```

**Why the time changes:** Both versions write the same 5,000 rows and update the same indexes — that write cost is fixed. What changes is the round-trip overhead: at ~2 ms per round trip, 5,000 statements ≈ 10 seconds of pure overhead versus 10 statements ≈ 20 ms. Batching doesn't reduce the data written — it reduces how many times you pay the network/round-trip cost.

#### 4. Show 20 listings on a dashboard — load-everything-then-slice vs SQL `LIMIT`

**Bottleneck:** Slicing in PHP (`->get()->take(20)`) still makes the database return — and PHP hydrate into model objects — **every matching row**, even though only 20 are ever used.

```php
measure('Load everything, then take 20', function () {
    $listings = Listing::query()->orderBy('id')->get()->take(20);   // hydrates ALL matching rows
});

measure('Ask SQL for 20', function () {
    $listings = Listing::query()->orderBy('id')->limit(20)->get();  // hydrates at most 20 rows
});
```

**Why the time changes:** Both send one SQL query, so the query count is identical — but if the table has 50,000 matching rows, the first version builds 50,000 PHP model objects before discarding all but 20; the second builds at most 20. Compare **peak memory**, not just elapsed time — and measure each version in a separate PHP process so one run's memory doesn't linger and skew the other.

#### 5. Save a listing with 20 vs 2,000 JSON tags — small payload vs large payload

**Bottleneck:** Both saves still run exactly **one** `INSERT`, so the query count never changes — the bottleneck here is the size of the data being encoded, sent, and stored, not the number of queries.

```php
// Listing casts `tags` to `array`. $attributes holds the other valid fields.

$smallTags = array_map(fn ($i) => "tag-$i", range(1, 20));
$largeTags = array_map(fn ($i) => "tag-$i", range(1, 2000));

measure('Save with 20 tags', function () use ($attributes, $smallTags) {
    Listing::create(array_replace($attributes, ['tags' => $smallTags]));
});

measure('Save with 2,000 tags', function () use ($attributes, $largeTags) {
    Listing::create(array_replace($attributes, ['tags' => $largeTags]));
});
```

**Why the time changes:** `json_encode()` takes O(B) time for B bytes of JSON — with ~100× more tags (similar tag length), there's roughly 100× more bytes to encode, send, and store. The *full* save time usually grows by a smaller factor than 100×, because it also includes a fixed cost (the query round trip) that doesn't scale with payload size — so measure `json_encode()` time separately from the full save time to see which part is actually growing.

#### Summary

| # | Bottleneck pattern | Bad complexity | Fixed version | What to measure |
|---|---|---|---|---|
| 1 | N+1 queries in a loop | O(n) queries | O(1) queries (eager load) | SQL query count |
| 2 | `in_array()` in a loop | O(n × m) | O(n + m) via hash lookup | elapsed time + memory |
| 3 | One INSERT per row | O(n) round trips | O(n / batch size) round trips | elapsed time + query count |
| 4 | Load-all-then-slice | O(N) rows hydrated | O(limit) rows hydrated | peak memory |
| 5 | Encoding a large JSON payload | O(B) encode time | reduce B, or measure separately | `json_encode()` time vs full save time |

Interview one-liner: "Don't guess where Laravel code is slow — measure
it. Most 'mystery' slowness is one of five patterns: N+1 queries, a
linear scan that should be a hash lookup, one-row-at-a-time writes that
should be batched, loading far more rows than you'll display, or
encoding/sending a payload bigger than it needs to be. Wrap the
operation in an `hrtime()`-based timer, compare medians, and always
record a second number — query count or peak memory — alongside the
time, since that second number is what actually explains the result."

---

## Question 3

**What is a Stack? Explain the LIFO principle, implement it using both an array and a linked list, and compare the two implementations (time complexity, overflow handling, memory).**

### Answer

#### 1. What is a Stack? (LIFO Principle)

A **Stack** is a linear data structure that follows **LIFO — Last In, First Out**. The element inserted last is the one removed first. All insertions and removals happen only at one end, called the **top**.

> **In simple words:** it behaves like a pile of plates — you add a plate on top and also remove from the top; the first plate placed is the last one you can take out.

**Core operations** (all O(1) when implemented correctly). For an array-based
stack of capacity `n`, indexed `0` to `n-1`, with `top` starting at `-1`:

| Operation | Description | Condition (numerical check) |
|---|---|---|
| `push(x)` | Insert x at the top | Allowed only if `top < n - 1` (else Stack Overflow); after push → `top = top + 1` |
| `pop()` | Remove and return the top element | Allowed only if `top > -1` (else Stack Underflow); after pop → `top = top - 1` |
| `peek()` / `top()` | Look at the top element without removing it | Valid only if `top != -1`; returns `arr[top]`, `top` unchanged |
| `isEmpty()` | Check whether the stack has no elements | True when `top == -1` |
| `isFull()` | (array version only) Check whether the stack has reached its maximum capacity | True when `top == n - 1` |

> **Numerical shortcut:** at any point, the stack currently holds
> `top + 1` elements (e.g., `top = 2` → 3 elements), and has
> `n - 1 - top` free slots remaining (e.g., `n = 5, top = 2` → 2 slots free).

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

**Convert a given infix expression to postfix (and to prefix) using a stack, explaining the role of operator precedence and associativity (e.g., right-associative `^`) with a worked example. Then evaluate both the postfix and the prefix expression using a stack.**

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

#### 4. Infix to Prefix Conversion Algorithm (using a stack for operators)

Prefix conversion reuses the postfix algorithm, with a neat trick: reverse the problem, solve it as a postfix-style pass, then reverse the answer back.

Steps:

1. **Reverse** the infix expression token by token, and **swap every `(` with `)`** (and vice versa).
2. Run the **same scan as infix→postfix** on this reversed-and-swapped expression, with **one twist**: when the current operator has **equal** precedence to the stack top, do **NOT** pop (only pop on **strictly greater** precedence). This flips the effective associativity, which is needed because reversing the token order also reverses the left-to-right reading direction.
3. **Reverse** the resulting output string — that reversed string is the final prefix expression.

**Worked Example:** Convert `A + B * ( C - D ) / E` to prefix (same expression as the postfix example above).

**Step 1 — reverse + swap brackets:**
`A + B * ( C - D ) / E` → reversed & swapped → `E / ( D - C ) * B + A`

**Step 2 — scan left to right (equal precedence does NOT pop):**

| Step | Symbol | Action | Stack | Output |
|---|---|---|---|---|
| 1 | E | operand → output | | E |
| 2 | / | push | / | E |
| 3 | ( | push | / ( | E |
| 4 | D | operand → output | / ( | E D |
| 5 | - | stack top is `(`, not an operator → push | / ( - | E D |
| 6 | C | operand → output | / ( - | E D C |
| 7 | ) | pop until `(` → pop `-` | / | E D C - |
| 8 | * | top `/` has EQUAL precedence → do **not** pop, push `*` | / * | E D C - |
| 9 | B | operand → output | / * | E D C - B |
| 10 | + | pop `*` (greater prec.), pop `/` (greater prec.), push `+` | + | E D C - B * / |
| 11 | A | operand → output | + | E D C - B * / A |
| 12 | end | pop remaining `+` | | E D C - B * / A + |

**Step 3 — reverse the output:** `E D C - B * / A +` → reversed → **`+ A / * B - C D E`**

**Final Prefix:** `+ A / * B - C D E`

```python
def infix_to_prefix(expr):
    tokens = expr.split()
    prec = {'+': 1, '-': 1, '*': 2, '/': 2, '^': 3}

    reversed_swapped = []
    for tok in reversed(tokens):
        if tok == '(':
            reversed_swapped.append(')')
        elif tok == ')':
            reversed_swapped.append('(')
        else:
            reversed_swapped.append(tok)

    stack, output = [], []
    for tok in reversed_swapped:
        if tok not in prec and tok not in '()':
            output.append(tok)                              # operand
        elif tok == '(':
            stack.append(tok)
        elif tok == ')':
            while stack[-1] != '(':
                output.append(stack.pop())
            stack.pop()
        else:                                                 # operator
            while stack and stack[-1] != '(' and prec[stack[-1]] > prec[tok]:
                output.append(stack.pop())                     # strictly greater only
            stack.append(tok)
    while stack:
        output.append(stack.pop())

    return ' '.join(reversed(output))

print(infix_to_prefix("A + B * ( C - D ) / E"))   # + A / * B - C D E
```

> **Key difference from postfix:** the conversion direction reverses (right to left instead of left to right in spirit), and ties in precedence are resolved the *opposite* way (don't pop on equal precedence), because reversing the scan direction also reverses which operand "comes first" for left-associative operators.

#### 5. Evaluating a Postfix Expression using a Stack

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

#### 6. Evaluating a Prefix Expression using a Stack

Rules, scanning **right to left** (the mirror image of postfix evaluation):

- **Operand** → push onto stack
- **Operator** → pop two values (`a` first, then `b`), compute `(a op b)`, push the result back

**Worked Example:** Evaluate prefix `- * 5 + 3 2 4` (same expression as the postfix example: `5 * (3 + 2) - 4`)

| Symbol (processed right→left) | Action | Stack (bottom → top) |
|---|---|---|
| 4 | push 4 | `[4]` |
| 2 | push 2 | `[4, 2]` |
| 3 | push 3 | `[4, 3, 2]` |
| + | pop 3, pop 2 → 3+2=5, push | `[4, 5]` |
| 5 | push 5 | `[4, 5, 5]` |
| * | pop 5, pop 5 → 5*5=25, push | `[4, 25]` |
| - | pop 25, pop 4 → 25-4=21, push | `[21]` |

**Result = 21** (matches postfix evaluation above — same expression, same answer)

```python
def evaluate_prefix(expr):
    stack = []
    for token in reversed(expr.split()):
        if token.isdigit():
            stack.append(int(token))
        else:
            a = stack.pop()
            b = stack.pop()
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(a / b)
    return stack.pop()

print(evaluate_prefix("- * 5 + 3 2 4"))   # 21
```

> **Key line for interview:** "Precedence decides WHICH operator goes first; associativity decides the order AMONG operators of the SAME precedence. Both postfix and prefix remove the need for brackets and precedence checks at evaluation time — postfix evaluates left-to-right, prefix evaluates right-to-left, each with a single linear stack pass, for both conversion and evaluation."

#### 7. FAQ — Why do precedence and associativity matter for infix, but not for postfix/prefix?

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

#### How Many Total Calls (Nodes) Does `fib(n)` Make?

Every box in the recursion tree above is one function call. Counting them by hand works for small `n`, but there's a closed-form shortcut.

**Deriving it:** Let `Calls(n)` = total number of calls made by `fib(n)`, counting itself.
- Base cases: `Calls(0) = 1`, `Calls(1) = 1` (a single call, no children).
- Recursive case (`n ≥ 2`): `Calls(n) = 1 + Calls(n-1) + Calls(n-2)` — the call itself, plus every call made by its two subtrees.

Solving this recurrence gives the closed form:

> **`Calls(n) = 2·F(n+1) − 1`**

where `F` is the standard Fibonacci sequence (`F(0)=0, F(1)=1, F(2)=1, F(3)=2, F(4)=3, F(5)=5, F(6)=8, ...`).

> **Verify with `fib(5)`:** `F(6) = 8` → `Calls(5) = 2×8 − 1 = 15`. Counting every box in the recursion tree drawn above gives exactly **15** nodes. ✔

| n | F(n+1) | Calls(n) = 2·F(n+1) − 1 |
|---|---|---|
| 0 | 1 | 1 |
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 5 |
| 4 | 5 | 9 |
| 5 | 8 | 15 |
| 6 | 13 | 25 |

> **Why this matters:** `Calls(n)` grows exponentially — the same order as `O(2ⁿ)` — which is exactly why naive recursive Fibonacci is slow, and it confirms the time complexity below with an exact count instead of just a rough upper bound.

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

---

## Question 19

**What is BFS (Breadth-First Search)? Explain how it works using a queue, and trace it on an example graph.**

### Answer

#### 1. What is BFS?

BFS explores a graph **level by level** — it visits all neighbours of the start node first, then all neighbours of those neighbours, and so on.

> **In simple words:** it is like ripples spreading in water — the nearest things are seen before the farther things.

#### 2. How it works (using a queue)

- Put the start node in a queue, mark it visited.
- Repeat: remove (dequeue) the front node, visit it, then add (enqueue) all of its **unvisited** neighbours to the back of the queue.
- Stop when the queue is empty.

A queue is used because it naturally keeps nodes in "discovered order" (FIFO) — the earliest-discovered (nearest) node is processed first.

#### 3. Example graph

```
A -> B, C
B -> D
C -> D, E
```

```python
def bfs(graph, start):
    visited = {start}
    queue = [start]
    order = []
    while queue:
        node = queue.pop(0)        # dequeue (front)
        order.append(node)
        for nb in graph[node]:
            if nb not in visited:
                visited.add(nb)
                queue.append(nb)   # enqueue (rear)
    return order

print(bfs({"A": ["B","C"], "B": ["D"], "C": ["D","E"], "D": [], "E": []}, "A"))
# ['A', 'B', 'C', 'D', 'E']
```

#### 4. Trace

| Step | Queue (front → rear) | Visit | Visited set |
|---|---|---|---|
| 1 | `[A]` | A | {A} |
| 2 | `[B, C]` | B | {A,B,C} |
| 3 | `[C, D]` | C | {A,B,C,D,E} |
| 4 | `[D, D, E]` (dup D skip) | D | (unchanged) |
| 5 | `[E]` | E | (unchanged) |

**Visit order:** A, B, C, D, E

> **Complexity:** Time O(V + E), Space O(V) — visits every vertex and edge once; the queue/visited set can hold up to V nodes.

---

## Question 20

**What is DFS (Depth-First Search)? Explain how it works using recursion/a stack, and trace it on the same example graph.**

### Answer

#### 1. What is DFS?

DFS explores a graph by going as **deep** as possible down one path first, and only backtracks when it hits a dead end.

> **In simple words:** it is like solving a maze by always picking a path and following it all the way until you're stuck, then going back to try the next option.

#### 2. How it works (using recursion or a stack)

- Visit the start node, mark it visited.
- For each unvisited neighbour, **recurse** into it immediately (go deep) before checking the other neighbours.
- When no unvisited neighbours remain, **backtrack** (return) to the previous call.

Recursion uses the call stack automatically; an iterative version uses an explicit stack (LIFO) — both give the "go deep first" behaviour.

#### 3. Example graph (same as Question 19)

```
A -> B, C
B -> D
C -> D, E
```

```python
def dfs(graph, node, visited=None, order=None):
    if visited is None:
        visited, order = set(), []
    visited.add(node)
    order.append(node)
    for nb in graph[node]:
        if nb not in visited:
            dfs(graph, nb, visited, order)
    return order

print(dfs({"A": ["B","C"], "B": ["D"], "C": ["D","E"], "D": [], "E": []}, "A"))
# ['A', 'B', 'D', 'C', 'E']
```

#### 4. Trace (recursive calls, showing when we go deep vs backtrack)

| Call | Action |
|---|---|
| `dfs(A)` | visit A → go to neighbour B |
| `dfs(B)` | visit B → go to neighbour D |
| `dfs(D)` | visit D → no unvisited neighbours → **backtrack** |
| *(back in B)* | no more neighbours → **backtrack** |
| *(back in A)* | next neighbour C → go to C |
| `dfs(C)` | visit C → neighbour D already visited → skip; next neighbour E → go to E |
| `dfs(E)` | visit E → no neighbours → **backtrack** |
| *(back in C)* | done → **backtrack** |
| *(back in A)* | done |

**Visit order:** A, B, D, C, E

> **Complexity:** Time O(V + E), Space O(V) — worst case, the recursion/stack depth can go as deep as all V nodes (e.g., a long chain graph).

---

## Question 21

**What are the differences between BFS and DFS, and when would you use one over the other?**

### Answer

#### 1. Core difference

BFS explores level by level (nearest nodes first, uses a **queue**/FIFO). DFS explores path by path (goes deep first, uses a **stack**/recursion, LIFO).

#### 2. Comparison Table

| Point | BFS | DFS |
|---|---|---|
| Data structure used | Queue (FIFO) | Stack / recursion (LIFO) |
| Explores | Level by level (nearest first) | Path by path (goes deep before backtracking) |
| Finds shortest path | **Yes**, in an unweighted graph | Not guaranteed |
| Memory usage | Can be high (stores a whole "frontier" level at once) | Usually lower (stores just the current path) |
| Typical use | Shortest path (unweighted), level-order traversal, "people you may know", web crawling | Cycle detection, topological sort, connected components, maze/puzzle solving, backtracking problems |

#### 3. When to use which (real examples)

**Use BFS when:**
- You need the **shortest path** or **minimum number of steps** (e.g., GPS "fewest stops" route, word-ladder puzzles, social network "degrees of connection").
- You need to process a tree/graph strictly level by level.

**Use DFS when:**
- You need to explore **all possibilities** along a path before giving up (e.g., Sudoku solver, maze solving, N-Queens — all "backtracking" problems).
- You need to detect a **cycle** in a graph, find **connected components**, or produce a **topological sort** of a DAG.
- Memory is limited and the graph is very wide but not very deep (DFS typically uses less memory than BFS in that case).

> **Key line for interview:** "BFS = queue = nearest first = shortest path in unweighted graphs. DFS = stack/recursion = deepest first = used for exploring every possibility, cycle detection, and topological sort. Pick based on whether you need 'closest/fewest steps' (BFS) or 'explore everything along one path before trying another' (DFS)."

---

## Question 22

**Explain Dijkstra's algorithm for finding the shortest path from a source to all other nodes. Walk through a worked example with a small weighted graph.**

### Answer

#### 1. What is Dijkstra's Algorithm?

Dijkstra's algorithm finds the **shortest distance** from a single source node to every other node in a graph with **non-negative** edge weights.

> **In simple words:** it is like a GPS finding the shortest driving time to every city from your current location, always exploring the nearest unvisited place next.

#### 2. How it works

- Set distance of the source = 0, all others = infinity.
- Repeat until all nodes are visited:
  1. Pick the **unvisited** node with the **smallest** known distance.
  2. Mark it visited (its distance is now **final**).
  3. For each of its neighbours, try to **relax** the edge: if `(distance to current node) + (edge weight)` is smaller than the neighbour's current known distance, update it.
- A **min-priority queue** (min-heap) is used to always pick the smallest unvisited distance quickly — O((V+E) log V) overall.

#### 3. Example weighted graph (directed)

```
A -> B (4)
A -> C (1)
C -> B (2)
B -> D (1)
C -> D (5)
```

#### 4. Trace, starting from A

| Step | Visit (smallest dist) | Update distances |
|---|---|---|
| 0 | — (init) | dist: A=0, B=∞, C=∞, D=∞ |
| 1 | A (dist 0) | B = min(∞, 0+4) = 4; C = min(∞, 0+1) = 1 |
| 2 | C (dist 1, smallest) | B = min(4, 1+2=3) = **3** ← improved!; D = min(∞, 1+5=6) = 6 |
| 3 | B (dist 3, smallest) | D = min(6, 3+1=4) = **4** ← improved! |
| 4 | D (dist 4, smallest) | (no outgoing edges) → done |

**Final shortest distances from A:** A=0, B=3, C=1, D=4

> Shortest path to D is `A → C → B → D`, total `1+2+1 = 4`, **not** the direct-looking `A → B → D = 4+1 = 5`.

```python
import heapq

def dijkstra(graph, src):
    dist = {node: float('inf') for node in graph}
    dist[src] = 0
    pq = [(0, src)]
    while pq:
        d, node = heapq.heappop(pq)
        if d > dist[node]:
            continue                       # outdated entry, skip
        for nb, w in graph[node]:
            if d + w < dist[nb]:
                dist[nb] = d + w
                heapq.heappush(pq, (dist[nb], nb))
    return dist
```

> **Complexity:** O((V + E) log V) with a min-heap. Only works correctly with **non-negative** edge weights (see Question 24 for why).

---

## Question 23

**Explain the Bellman-Ford algorithm for finding shortest paths, including how it handles negative edge weights. Walk through a worked example.**

### Answer

#### 1. What is Bellman-Ford?

Bellman-Ford also finds the shortest distance from a source to every other node, but unlike Dijkstra, it works correctly even with **negative** edge weights, and it can also **detect a negative weight cycle** (a loop that keeps reducing total distance forever, which has no valid shortest path).

> **In simple words:** instead of greedily picking the "nearest" node like Dijkstra, Bellman-Ford simply tries to **improve every edge**, again and again, until nothing improves anymore.

#### 2. How it works

- Set distance of the source = 0, all others = infinity.
- Repeat **(V − 1)** times, where V = number of vertices: for **every** edge `(u → v, weight w)`, if `dist[u] + w < dist[v]`, update `dist[v] = dist[u] + w`.
- After (V − 1) passes, do **one more pass**: if any distance can still be improved, a **negative cycle** exists (no finite shortest path).

> Why V−1 passes? The shortest path between any two nodes uses at most V−1 edges, so V−1 full rounds of relaxation are enough to guarantee every shortest path has been found.

#### 3. Example weighted graph (has a negative edge, no negative cycle)

```
A -> B (4)
A -> C (5)
B -> C (-3)
B -> D (2)
C -> D (4)
```

#### 4. Trace, starting from A (V = 4, so 3 passes needed in theory)

`dist before: A=0, B=∞, C=∞, D=∞`

**Pass 1** (relax every edge once, in order A→C, A→B, B→C, C→D, B→D):

| Edge | Update | New dist |
|---|---|---|
| A→C | dist C = min(∞, 0+5) | C = 5 |
| A→B | dist B = min(∞, 0+4) | B = 4 |
| B→C | dist C = min(5, 4-3=1) | **C = 1** ← improved using B! |
| C→D | dist D = min(∞, 1+4) | D = 5 |
| B→D | dist D = min(5, 4+2=6) | D = 5 (no change, 6 is worse) |

**After Pass 1:** A=0, B=4, C=1, D=5

**Pass 2:** no distance improves further — the algorithm has effectively converged already (it may take up to V−1 passes in the worst case, but can finish earlier).

**Final shortest distances from A:** A=0, B=4, C=1, D=5

> **Note:** Dijkstra would have **wrongly** finalized C=5 (via A→C directly) before ever discovering the cheaper path A→B→C (4-3=1), because Dijkstra assumes a visited node's distance is final and never revisits it. Bellman-Ford keeps relaxing ALL edges repeatedly, so it correctly finds C=1 even though B was "farther" from A than the direct A→C edge.

```python
def bellman_ford(edges, vertices, src):
    dist = {v: float('inf') for v in vertices}
    dist[src] = 0
    for _ in range(len(vertices) - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    for u, v, w in edges:                    # extra pass: check cycle
        if dist[u] + w < dist[v]:
            raise ValueError("Negative weight cycle detected")
    return dist
```

> **Complexity:** O(V × E) — slower than Dijkstra's O((V+E) log V), but it works with negative edges and can detect negative cycles, which Dijkstra cannot do at all.

---

## Question 24

**What is the difference between Dijkstra's and Bellman-Ford's algorithms? When would you need to use Bellman-Ford instead of Dijkstra?**

### Answer

#### 1. Comparison Table

| Point | Dijkstra's Algorithm | Bellman-Ford Algorithm |
|---|---|---|
| Approach | Greedy — always picks the nearest unvisited node | Dynamic programming — relaxes **all** edges, repeatedly |
| Negative edge weights | **Not allowed** (gives wrong answers if present) | Allowed and handled correctly |
| Negative cycle detection | Cannot detect / breaks | **Can** detect a negative cycle |
| Time complexity | O((V + E) log V) with a min-heap — faster | O(V × E) — slower |
| Typical use | GPS/maps, network routing with non-negative weights | Currency arbitrage detection, graphs that may have negative weights (e.g., gains/losses) |

#### 2. Why does Dijkstra fail with negative edges?

Dijkstra's core assumption is: once a node is visited (removed from the priority queue with its "final" distance), that distance can **never** be improved later. This is true only if all edge weights are non-negative — a longer path can never suddenly become shorter by adding more (non-negative) edges. But with a **negative** edge, a path that currently looks "longer" (so its endpoint hasn't been visited yet) could later turn out to be shorter once that negative edge is used — and Dijkstra has already locked in the wrong (too large) distance for an already-visited node, with no mechanism to revisit it.

#### 3. When to use Bellman-Ford instead of Dijkstra

- The graph has **negative edge weights** (e.g., financial models where some transactions represent a "gain," modeled as a negative cost).
- You need to check whether a **negative cycle** exists at all (used in arbitrage detection in currency exchange graphs).
- The graph is small enough that Bellman-Ford's slower O(V×E) is acceptable, and correctness with negative weights matters more than speed.

> **Key line for interview:** "Use Dijkstra when all weights are non-negative — it's faster. Use Bellman-Ford when negative weights are possible, or when you specifically need to detect a negative cycle, which Dijkstra cannot do at all."

---

## Question 25

**What is a Minimum Spanning Tree (MST)? Explain Prim's algorithm and walk through a worked example.**

### Answer

#### 1. What is a Minimum Spanning Tree (MST)?

Given a connected, weighted, **undirected** graph, a Minimum Spanning Tree is a subset of its edges that:

- Connects **all** the vertices together (it's a "spanning" tree).
- Contains **no cycles** (it's a "tree" — exactly V−1 edges for V vertices).
- Has the **minimum possible total edge weight** among all such trees.

> **In simple words:** it is like laying the cheapest possible set of cables to connect every house in a neighbourhood to the network, with no redundant/looping connections.

#### 2. How Prim's Algorithm works

Prim's grows the MST one vertex at a time, always adding the **cheapest** edge that connects a **new** vertex to the tree being built so far.

- Start with any one vertex in the MST set.
- Repeat (V−1 times): among all edges that connect a vertex **already** in the MST to a vertex **not yet** in the MST, pick the one with the **smallest** weight, and add that edge + new vertex to the MST.
- Stop when all vertices are included.

A min-priority queue is typically used to always find that cheapest "crossing" edge quickly.

#### 3. Example weighted undirected graph

```
A-B (2), A-C (3), B-C (1), B-D (4), C-D (5), C-E (6), D-E (7)
```

#### 4. Trace, starting from A

| Step | MST so far | Candidate edges (one end in, one end out) | Pick |
|---|---|---|---|
| 1 | {A} | A-B=2, A-C=3 | A-B=2 |
| 2 | {A,B} | A-C=3, B-C=1, B-D=4 | B-C=1 |
| 3 | {A,B,C} | A-C=skip (both in), B-D=4, C-D=5, C-E=6 | B-D=4 |
| 4 | {A,B,C,D} | C-D=skip, C-E=6, D-E=7 | C-E=6 |
| 5 | {A,B,C,D,E} | — all vertices included, done — | — |

**MST edges chosen:** A-B(2), B-C(1), B-D(4), C-E(6)
**Total MST weight = 2 + 1 + 4 + 6 = 13**

```python
import heapq

def prim(graph, start):
    visited = {start}
    edges = [(w, start, v) for v, w in graph[start]]
    heapq.heapify(edges)
    mst, total = [], 0
    while edges and len(visited) < len(graph):
        w, u, v = heapq.heappop(edges)
        if v in visited:
            continue
        visited.add(v)
        mst.append((u, v, w))
        total += w
        for nb, nw in graph[v]:
            if nb not in visited:
                heapq.heappush(edges, (nw, v, nb))
    return mst, total
```

> **Complexity:** O(E log V) using a min-heap (similar structure to Dijkstra's algorithm — both grow a structure one vertex at a time using a priority queue).

---

## Question 26

**Explain Kruskal's algorithm for finding a Minimum Spanning Tree, including how it avoids cycles using Union-Find. Walk through a worked example.**

### Answer

#### 1. How Kruskal's Algorithm works

Unlike Prim's (which grows one connected tree outward), Kruskal's looks at the **whole graph's edges** at once, sorted from cheapest to most expensive, and greedily picks an edge if it does **not** form a cycle — regardless of which "cluster" it connects to.

- Sort **all** edges by weight, smallest first.
- Go through the sorted edges one by one: if the two endpoints are **not** already connected (in different components), **add** this edge to the MST and **merge** their components. If they're already connected, **skip** it (adding it would create a cycle).
- Stop once V−1 edges have been added.

#### 2. Union-Find (Disjoint Set Union) — how cycles are detected

Union-Find quickly answers "are these two nodes already in the same component?" and "merge these two components," both in close to O(1) time (with path compression + union by rank):

- `find(x)` → returns the representative ("root") of x's component.
- `union(x, y)` → merges x's and y's components.

If `find(u) == find(v)` for an edge `(u,v)`, adding that edge would create a **cycle**, so it is skipped.

```python
class UnionFind:
    def __init__(self, nodes):
        self.parent = {n: n for n in nodes}

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])   # path compression
        return self.parent[x]

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False      # already connected -> would form a cycle
        self.parent[rx] = ry
        return True

def kruskal(vertices, edges):              # edges = [(w, u, v), ...]
    edges = sorted(edges)                  # sort by weight
    uf = UnionFind(vertices)
    mst, total = [], 0
    for w, u, v in edges:
        if uf.union(u, v):                 # True => no cycle, add it
            mst.append((u, v, w))
            total += w
    return mst, total
```

#### 3. Example (same graph as Question 25)

```
A-B (2), A-C (3), B-C (1), B-D (4), C-D (5), C-E (6), D-E (7)
Sorted by weight: B-C=1, A-B=2, A-C=3, B-D=4, C-D=5, C-E=6, D-E=7
```

#### 4. Trace

| Edge (sorted) | `find(u)==find(v)`? | Action | MST so far |
|---|---|---|---|
| B-C = 1 | No (different) | **ADD** (union B,C) | {B-C} |
| A-B = 2 | No (A alone) | **ADD** (union A,B) | {B-C, A-B} |
| A-C = 3 | Yes (A,B,C joined) | **SKIP** — cycle! | (unchanged) |
| B-D = 4 | No (D alone) | **ADD** (union B,D) | {B-C, A-B, B-D} |
| C-D = 5 | Yes (all joined) | **SKIP** — cycle! | (unchanged) |
| C-E = 6 | No (E alone) | **ADD** (union C,E) | {B-C, A-B, B-D, C-E} |
| D-E = 7 | Yes (all joined) | **SKIP** — cycle! | — stop, 4 edges done — |

**MST edges chosen:** B-C(1), A-B(2), B-D(4), C-E(6)
**Total MST weight = 1 + 2 + 4 + 6 = 13** (same total as Prim's — there can be more than one valid MST, but the minimum total weight is always the same.)

> **Complexity:** O(E log E) for sorting the edges, plus O(E) nearly-O(1) Union-Find operations → overall O(E log E).

---

## Question 27

**What is the difference between Prim's and Kruskal's algorithms, and when would you prefer one over the other?**

### Answer

#### 1. Comparison Table

| Point | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| Approach | Grows **one** tree outward, vertex by vertex | Picks cheapest edges globally, across the **whole** graph at once |
| Data structure used | Min-priority queue (min-heap) | Sort edges + Union-Find (DSU) |
| Works well on | **Dense** graphs (many edges) | **Sparse** graphs (fewer edges) |
| Time complexity | O(E log V) with a heap | O(E log E) (dominated by the sort) |
| Needs graph connected upfront? | Connected (starts from one node and must reach all others) | Works even while initially disconnected (naturally only connects what it can) |
| Similar in spirit to | Dijkstra's algorithm (greedy, priority-queue based) | Finding connected components / cycle detection via Union-Find |

#### 2. When to prefer which

- Prefer **Prim's** when the graph is **dense** (close to V² edges) — its O(E log V) stays efficient because E and V are close in scale, and growing outward from one vertex avoids the cost of sorting every single edge upfront.
- Prefer **Kruskal's** when the graph is **sparse** (relatively few edges) — sorting a smaller edge list is cheap, and Union-Find gives nearly O(1) cycle checks, making O(E log E) very fast when E is small.
- Prefer **Kruskal's** when edges are given as a plain **list** upfront (e.g., read from a file of "connect city X to city Y with cost Z") rather than as an adjacency structure — it's a more natural fit.
- Prefer **Prim's** when you need to grow the MST incrementally from a specific starting point, or when the graph is given as an adjacency list/matrix rather than an edge list.

> **Key line for interview:** "Both Prim's and Kruskal's are greedy algorithms that always produce the same minimum total weight (though possibly different edge sets if there are ties). Prim's grows outward from one vertex using a priority queue — better for dense graphs. Kruskal's sorts all edges and uses Union-Find to avoid cycles — better for sparse graphs or when edges are already given as a list."

---

## Question 28

**Explain Bubble Sort, Selection Sort, and Insertion Sort. Trace each one step by step on the same example array, and compare their time and space complexity.**

### Answer

**Example array used for all three:** `[5, 3, 8, 4, 2]`

#### 1. Bubble Sort

Idea: repeatedly compare **adjacent** elements and swap them if the left one is bigger. The largest element "bubbles up" to the end after each full pass.

> **In simple words:** it's like bubbles rising to the top of water — the biggest value keeps moving to the right, one swap at a time.

**Step-by-step trace:**

| Pass | Comparisons | Result |
|---|---|---|
| 1 | (5,3)→swap, (5,8)→no, (8,4)→swap, (8,2)→swap | `[3,5,4,2,8]` — 8 in final spot |
| 2 | (3,5)→no, (5,4)→swap, (5,2)→swap | `[3,4,2,5,8]` — 5 in final spot |
| 3 | (3,4)→no, (4,2)→swap | `[3,2,4,5,8]` — 4 in final spot |
| 4 | (3,2)→swap | `[2,3,4,5,8]` — **done** |

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr
```

#### Bubble sort on `[5, 2, 4, 6, 1, 3]` — comparisons versus swaps

Bubble sort compares **adjacent elements** from left to right. If the left element is larger, it swaps them. Each pass moves the largest remaining element to its final position, so the next pass checks one fewer pair.

| Pass | Pairs that swap, in order | Comparisons | Swaps | Array after the pass |
|---|---|---|---|---|
| 1 | (5,2), (5,4), (6,1), (6,3) | 5 | 4 | `[2, 4, 5, 1, 3, 6]` |
| 2 | (5,1), (5,3) | 4 | 2 | `[2, 4, 1, 3, 5, 6]` |
| 3 | (4,1), (4,3) | 3 | 2 | `[2, 1, 3, 4, 5, 6]` |
| 4 | (2,1) | 2 | 1 | `[1, 2, 3, 4, 5, 6]` |
| 5 | None | 1 | 0 | `[1, 2, 3, 4, 5, 6]` |
| **Total** | | **15** | **9** | |

**Why does pass 1 have 5 comparisons but only 4 swaps?** It also compares (5,6). That pair is already in order, so it counts as **one comparison and zero swaps**. Likewise, pass 5 checks (1,2) and makes no swap.

> **Complexity:** Worst/Average O(n²), Best O(n) (already sorted, with an early-exit optimization). Space O(1) — in-place. **Stable:** Yes.

#### 2. Selection Sort

Idea: find the **smallest** element in the unsorted part of the array, and swap it into the first unsorted position.

> **In simple words:** like picking the smallest card from a spread-out hand and placing it at the front, one card at a time.

**Step-by-step trace:**

| Pass | Unsorted part scanned | Min found | Result |
|---|---|---|---|
| 1 | `[5,3,8,4,2]` | 2 (index 4) | swap with index 0 → `[2,3,8,4,5]` |
| 2 | `[3,8,4,5]` | 3 (already at index 1) | no swap → `[2,3,8,4,5]` |
| 3 | `[8,4,5]` | 4 (index 3) | swap with index 2 → `[2,3,4,8,5]` |
| 4 | `[8,5]` | 5 (index 4) | swap with index 3 → `[2,3,4,5,8]` — **done** |

```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr
```

#### Selection sort on `[5, 2, 4, 6, 1, 3]` — comparisons versus swaps

On each pass, **scan the unsorted part to find its smallest element**. After the scan, swap that element into the first unsorted position. If it is already there, skip the swap.

| Pass | Unsorted part before the pass | Smallest | Swap | Comparisons | Array after the pass |
|---|---|---|---|---|---|
| 1 | `[5, 2, 4, 6, 1, 3]` | 1 | 5 ↔ 1 | 5 | `[1, 2, 4, 6, 5, 3]` |
| 2 | `[2, 4, 6, 5, 3]` | 2 | None | 4 | `[1, 2, 4, 6, 5, 3]` |
| 3 | `[4, 6, 5, 3]` | 3 | 4 ↔ 3 | 3 | `[1, 2, 3, 6, 5, 4]` |
| 4 | `[6, 5, 4]` | 4 | 6 ↔ 4 | 2 | `[1, 2, 3, 4, 5, 6]` |
| 5 | `[5, 6]` | 5 | None | 1 | `[1, 2, 3, 4, 5, 6]` |
| **Total** | | | **3 swaps** | **15** | |

**Why does pass 2 make 4 comparisons and 0 swaps?** Start with `2` as the smallest candidate. Compare it with `4`, `6`, `5`, and `3`. It stays the smallest and is already in the correct position.

**Exam formula:** Standard selection sort always makes `(n−1) + (n−2) + ... + 1 = n(n−1)/2` key comparisons. It makes **at most n − 1 swaps** when self-swaps are skipped.

> **Complexity:** O(n²) in **all** cases (best, average, worst) — it always scans the remaining unsorted part to find the minimum, even on a sorted array. Space O(1) — in-place. **Stable:** No.

#### 3. Insertion Sort

Idea: build up a **sorted** portion at the front of the array, one element at a time, by inserting each new element into its correct position among the already-sorted elements.

> **In simple words:** like sorting playing cards in your hand — you pick up one new card and slide it into the correct spot among the cards you're already holding, sorted.

**Step-by-step trace:**

| Step | Sorted part | Insert | Action | Result |
|---|---|---|---|---|
| Start | `[5]` | — | — | `[5 \| 3,8,4,2]` |
| 1 | `[5]` | 3 | 3<5 → shift 5 right | `[3,5 \| 8,4,2]` |
| 2 | `[3,5]` | 8 | 8>5 → stays | `[3,5,8 \| 4,2]` |
| 3 | `[3,5,8]` | 4 | 8>4, 5>4 shift; 3<4 stop | `[3,4,5,8 \| 2]` |
| 4 | `[3,4,5,8]` | 2 | 8,5,4,3 all >2, shift all | `[2,3,4,5,8]` — **done** |

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```

#### Insertion sort on `[5, 2, 4, 6, 1, 3]` — counting shifts versus comparisons

The first element, `5`, starts as the sorted part. The `|` separates the sorted part from the remaining elements. Each move of a larger element one position right is a **shift**; each check of the current key against an earlier element (including the one that stops the shifting) is a **key comparison**.

| Key | What happens | Shifts | Key comparisons | Array after insertion |
|---|---|---|---|---|
| 2 | Shift `5` right. Insert `2` at the beginning. | 1 | 1 | `[2, 5 \| 4, 6, 1, 3]` |
| 4 | Shift `5` right. Compare with `2` and stop. | 1 | 2 | `[2, 4, 5 \| 6, 1, 3]` |
| 6 | Compare with `5` and stop. `6` stays in place. | 0 | 1 | `[2, 4, 5, 6 \| 1, 3]` |
| 1 | Shift `6`, `5`, `4`, and `2` right. Insert `1` at the beginning. | 4 | 4 | `[1, 2, 4, 5, 6 \| 3]` |
| 3 | Shift `6`, `5`, and `4` right. Compare with `2` and stop. | 3 | 4 | `[1, 2, 3, 4, 5, 6]` |
| **Total** | | **9** | **12** | |

The keys `4`, `6`, and `3` each make **one comparison that stops the shifting**. So `12 comparisons = 9 shifts + 3 stopping comparisons` — comparisons are always ≥ shifts for this reason, except when the key shifts all the way to the front (like `2` and `1` above), where the loop stops on the array boundary with no extra "stopping" comparison.

> **Complexity:** Worst/Average O(n²), Best O(n) (already-sorted array — each element needs only one comparison). Space O(1) — in-place. **Stable:** Yes. Also very efficient for small or nearly-sorted arrays, which is why it's used inside hybrid sorts like Timsort (Python's built-in sort) and Introsort.

#### 4. Summary Table

| Sort | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |

> **Key line for interview:** "All three are O(n²) comparison sorts with O(1) space, mainly used for small or teaching purposes. Insertion sort is the most practical of the three — it's adaptive (O(n) on near-sorted data) and is actually used inside real hybrid sorting algorithms for small sub-arrays."

---

## Question 29

**Explain Merge Sort and Quick Sort. Trace each one step by step on an example array, and compare their time/space complexity and stability.**

### Answer

#### 1. Merge Sort (Divide and Conquer)

Idea: **divide** the array into two halves, recursively sort each half, then **merge** the two sorted halves back together into one sorted array.

> **In simple words:** split the problem into smaller identical problems, solve each small one, then combine the answers.

**Example array:** `[5, 3, 8, 4, 2, 7, 1, 6]`

**Step-by-step trace:**

```
Divide:  [5,3,8,4]            [2,7,1,6]
Divide:  [5,3]  [8,4]         [2,7]  [1,6]
Divide:  [5][3] [8][4]        [2][7] [1][6]   <- base case, size 1
```

| Merge step | Result |
|---|---|
| `[5]+[3]` | `[3,5]` |
| `[8]+[4]` | `[4,8]` |
| `[2]+[7]` | `[2,7]` |
| `[1]+[6]` | `[1,6]` |
| `[3,5]+[4,8]` | `[3,4,5,8]` |
| `[2,7]+[1,6]` | `[1,2,6,7]` |
| `[3,4,5,8]+[1,2,6,7]` | `[1,2,3,4,5,6,7,8]` — **fully sorted** |

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

#### Merge sort on `[5, 2, 4, 6, 1, 3]` — step-by-step merges and comparisons

Split the array into halves, sort each half, then merge the sorted halves. During a merge, compare the first remaining value from each half and copy the smaller one into the result. Once one half is empty, copy the rest without further comparisons.

The first split gives `[5, 2, 4]` and `[6, 1, 3]`. Split each half down to single elements, then merge in this order:

| Step | Sorted lists being merged | Pairs compared, in order | Comparisons | Result |
|---|---|---|---|---|
| 1 | `[2]` and `[4]` | (2,4) | 1 | `[2, 4]` |
| 2 | `[5]` and `[2, 4]` | (5,2), (5,4) | 2 | `[2, 4, 5]` |
| 3 | `[1]` and `[3]` | (1,3) | 1 | `[1, 3]` |
| 4 | `[6]` and `[1, 3]` | (6,1), (6,3) | 2 | `[1, 3, 6]` |
| 5 | `[2, 4, 5]` and `[1, 3, 6]` | (2,1), (2,3), (4,3), (4,6), (5,6) | 5 | `[1, 2, 3, 4, 5, 6]` |
| **Total** | | | **11** | |

**Why does step 5 take 5 comparisons to merge two 3-element lists?** Neither list runs out early — every element except the very last one (`6`, copied without a comparison once `[2,4,5]` is exhausted) gets compared at least once.

**Exam shortcut:** merging lists of sizes `a` and `b` takes **at most `a + b − 1` comparisons** (one per element placed, except the last element copied once the other list is empty). Step 5 hits this maximum exactly: `3 + 3 − 1 = 5`.

> **Complexity:** O(n log n) in **all** cases (best, average, worst). Space O(n) extra — needs a separate array to merge into (not in-place). **Stable:** Yes.

#### 2. Quick Sort (Divide and Conquer, different strategy)

Idea: pick a **pivot** element, **partition** the array so everything smaller than the pivot goes to its left and everything bigger goes to its right, then recursively quicksort each side. Unlike merge sort, there's no separate "merge" step — once both sides are sorted, the array is already sorted in place.

> **In simple words:** pick one card as a reference, split the rest into "smaller" and "bigger" piles around it, then repeat on each pile.

**Example array:** `[4, 2, 7, 1, 9, 3]` (pivot = last element each time)

**Step-by-step trace (high-level — partition around pivot, then recurse):**

| Call | Pivot | < pivot | ≥ pivot | Rearranged |
|---|---|---|---|---|
| 1: `[4,2,7,1,9,3]` | 3 | `[2,1]` | `[4,7,9]` | `[2,1, 3 ,4,7,9]` (3 now in its final spot) |
| 2 (left `[2,1]`) | 1 | `[]` | `[2]` | `[1, 2]` (both sorted) |
| 3 (right `[4,7,9]`) | 9 | `[4,7]` | `[]` | recurse into `[4,7]`... |
| 3a (`[4,7]`) | 7 | `[4]` | `[]` | `[4, 7]` (sorted) → combine: `[4,7,9]` |

**Combine everything:** `[1,2] + [3] + [4,7,9] = [1,2,3,4,7,9]` — **sorted**

```python
def quick_sort(arr, low=0, high=None):
    if high is None:
        high = len(arr) - 1
    if low < high:
        p = partition(arr, low, high)
        quick_sort(arr, low, p - 1)
        quick_sort(arr, p + 1, high)
    return arr

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] < pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

#### Quick sort on `[5, 2, 4, 6, 1, 3]` — Lomuto partitioning, comparisons and swaps

Choose a pivot and partition the array so smaller values go to its left and larger values go to its right. The pivot is now in its final position. Repeat on each side.

Here we use **Lomuto partitioning with the last element as the pivot**. We process the left side first and skip counting self-swaps.

| Partition | Subarray before partition | Pivot | Comparisons | Swaps | Full array afterward |
|---|---|---|---|---|---|
| 1 | `[5, 2, 4, 6, 1, 3]` | 3 | 5 | 3 | `[2, 1, 3, 6, 5, 4]` |
| 2 | `[2, 1]` | 1 | 1 | 1 | `[1, 2, 3, 6, 5, 4]` |
| 3 | `[6, 5, 4]` | 4 | 2 | 1 | `[1, 2, 3, 4, 5, 6]` |
| 4 | `[5, 6]` | 6 | 1 | 0 | `[1, 2, 3, 4, 5, 6]` |
| **Total** | | | **9** | **5** | |

**Why does the first partition make 3 swaps?** It compares each of the five other values with `3`. When it finds `2` and `1`, it moves them to the front with swaps `5 ↔ 2` and `5 ↔ 1`. The final swap, `4 ↔ 3`, puts the pivot between the two sides.

**Exam shortcut:** merging lists of sizes `a` and `b` takes at most `a + b − 1` comparisons. **One Lomuto partition of `k` elements makes exactly `k − 1` pivot comparisons** — every element is checked against the pivot exactly once, regardless of how many swaps happen.

> **Complexity:** Average O(n log n) — pivot splits the array roughly in half each time. **Worst** O(n²) — happens when the pivot is always the smallest or largest element (e.g., an already-sorted array with last-element pivot). Space O(log n) — just the recursion stack (in-place partitioning, no extra array). **Stable:** No.

#### 3. Comparison Table

| Sort | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |

> **Key line for interview:** "Merge sort **guarantees** O(n log n) every time but needs O(n) extra space and is stable — good when stability or a guaranteed bound matters (e.g., sorting linked lists, external sorting). Quick sort is usually **faster in practice** (less memory overhead, good cache locality, in-place) but can degrade to O(n²) on bad pivot choices — mitigated in real libraries using random or median-of-three pivot selection."

---

## Question 30

**Explain Counting Sort, Radix Sort, and Bucket Sort. Trace each one step by step on an example array, and explain when a non-comparison sort is preferred over a comparison-based sort.**

### Answer

#### 1. Counting Sort

Idea: works when elements are **integers** within a small, known range. Count how many times each value appears, then rebuild the array directly from those counts — no comparisons between elements at all.

> **In simple words:** like sorting exam scores (0 to 100) by just counting how many students got each score, then listing them in order.

**Example array:** `[4, 2, 2, 8, 3, 3, 1]` (range: 1 to 8)

**Step-by-step trace:**

| Value | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Count | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 1 |

Rebuild output by going through counts in order: one 1, two 2s, two 3s, one 4, one 8 → `[1,2,2,3,3,4,8]` — **sorted**

```python
def counting_sort(arr, max_val):
    count = [0] * (max_val + 1)
    for x in arr:
        count[x] += 1
    output = []
    for value, c in enumerate(count):
        output.extend([value] * c)
    return output
```

> **Complexity:** Time O(n + k), where k = range of values. Space O(n + k). Not a comparison sort, so it can beat the O(n log n) comparison-sort lower bound — but **only** works well when k is not much bigger than n.

#### 2. Radix Sort

Idea: sort multi-digit numbers **digit by digit**, starting from the least significant digit, using a **stable** sort (usually Counting Sort) as a sub-routine for each digit position.

> **In simple words:** like sorting mail first by the last digit of a PIN code, then re-sorting (keeping ties in order) by the next digit, and so on, until the most significant digit — the mail ends up fully sorted.

**Example array:** `[170, 45, 75, 90, 802, 24, 2, 66]`

**Step-by-step trace:**

| Pass | Sort by | Result |
|---|---|---|
| 1 | Units digit (stable) | `[170, 90, 802, 2, 24, 45, 75, 66]` |
| 2 | Tens digit (stable) | `[802, 2, 24, 45, 66, 170, 75, 90]` |
| 3 | Hundreds digit (stable) | `[2, 24, 45, 66, 75, 90, 170, 802]` — **fully sorted** |

> **Complexity:** O(d × (n + k)), where d = number of digits, k = base (usually 10). Since d is small and fixed, this is effectively **O(n)** — faster than any O(n log n) comparison sort for large arrays of fixed-size integers. Space: O(n + k).

#### 3. Bucket Sort

Idea: distribute elements into several "buckets" based on their value range, sort each (small) bucket individually (e.g., with insertion sort), then concatenate all buckets in order.

> **In simple words:** like sorting letters by the first letter of the recipient's name into pigeonholes (A-bin, B-bin, ...), then sorting the few letters within each pigeonhole by hand.

**Example array** (values between 0 and 1): `[0.78, 0.17, 0.39, 0.26, 0.72, 0.94, 0.21, 0.12, 0.23, 0.68]`

**Step-by-step trace** (10 buckets, ranges `[0.0-0.1)`, `[0.1-0.2)`, ...):

| Bucket | Elements (before sort) | Sorted |
|---|---|---|
| 1 | `[0.17, 0.12]` | `[0.12, 0.17]` |
| 2 | `[0.26, 0.21, 0.23]` | `[0.21, 0.23, 0.26]` |
| 3 | `[0.39]` | `[0.39]` |
| 6 | `[0.68]` | `[0.68]` |
| 7 | `[0.78, 0.72]` | `[0.72, 0.78]` |
| 9 | `[0.94]` | `[0.94]` |

**Concatenate all buckets in order (0 to 9):**
`[0.12, 0.17, 0.21, 0.23, 0.26, 0.39, 0.68, 0.72, 0.78, 0.94]` — **fully sorted**

> **Complexity:** Average O(n + n²/k), roughly O(n) when data is spread evenly across k buckets. Worst case O(n²) if all elements land in a single bucket. Space: O(n + k).

#### 4. When to prefer a non-comparison sort over a comparison-based sort

Comparison-based sorts (merge, quick, heap, etc.) have a proven lower bound of **O(n log n)** — they cannot go faster, because they must make enough comparisons to distinguish all n! possible orderings. Non-comparison sorts sidestep this by using the **values** themselves (counting, digit extraction, or range bucketing) instead of comparing pairs — achieving O(n) or close to it, but only under specific conditions:

| Sort | Best suited for |
|---|---|
| Counting Sort | Integers in a small, known range (e.g., exam scores 0-100, ages 0-120) |
| Radix Sort | Fixed-length integers or strings (e.g., phone numbers, ZIP codes, employee IDs) |
| Bucket Sort | Data roughly uniformly distributed over a known range (e.g., floats between 0 and 1) |

If the data doesn't fit these conditions (arbitrary objects, unknown or huge range, custom comparison logic), a comparison-based sort like merge sort or quick sort is the safer, more general-purpose choice.

> **Key line for interview:** "Comparison sorts are limited to O(n log n) in theory; counting, radix, and bucket sort beat that bound by exploiting the structure of the **data itself** (small range, fixed digits, or uniform distribution) instead of comparing elements — but they only work well when that structure actually exists in the data."

---

## Question 31

**What is Backtracking? Explain the general approach and illustrate it with the N-Queens problem, including a worked example.**

### Answer

#### 1. What is Backtracking?

Backtracking is a problem-solving technique that builds a solution **piece by piece**, and the moment a partial solution is found to be invalid (cannot possibly lead to a correct full solution), it **abandons** that piece immediately and goes back ("backtracks") to try a different choice — instead of wasting time exploring further down a doomed path.

> **In simple words:** it is like solving a maze — you try a path, and the instant you hit a dead end, you walk back to the last junction and try a different turn, instead of continuing to bang into the wall.

Backtracking is essentially **DFS** over a "decision tree" of choices, with **pruning**: at every step we check "is this choice still valid?" and skip whole subtrees that can never succeed.

**The general pattern** (used in every backtracking problem):

```python
def backtrack(partial_solution):
    if partial_solution is COMPLETE:
        record/return it
        return
    for choice in all_possible_next_choices:
        if choice is VALID given partial_solution:
            make the choice (add it to partial_solution)
            backtrack(partial_solution)      # recurse / explore deeper
            undo the choice (remove it)      # <-- the backtrack step
```

#### 2. N-Queens Problem

**Problem:** place N queens on an N×N chessboard so that no two queens attack each other — meaning no two queens share the same **row**, **column**, or **diagonal**.

**Approach:** place queens one row at a time. For the current row, try every column; if placing a queen there doesn't conflict with any queen already placed in an earlier row (checked via column and both diagonals), place it and recurse to the next row. If a row has no valid column left, backtrack — remove the queen placed in the **previous** row and try its next option instead.

```python
def is_safe(board, row, col, n):
    for r in range(row):                       # check all placed queens
        c = board[r]
        if c == col:                            # same column
            return False
        if abs(c - col) == abs(r - row):        # same diagonal
            return False
    return True

def solve_n_queens(n):
    board = [-1] * n                            # board[row] = column of queen
    solutions = []

    def backtrack(row):
        if row == n:                            # all queens placed -> solution!
            solutions.append(board[:])
            return
        for col in range(n):
            if is_safe(board, row, col, n):
                board[row] = col                # CHOOSE
                backtrack(row + 1)               # EXPLORE
                board[row] = -1                  # UN-CHOOSE (backtrack)

    backtrack(0)
    return solutions
```

#### 3. Worked Example (N = 4)

| Step | Action |
|---|---|
| Row 0 | try col 0 → no conflicts yet → place queen at (0,0) |
| Row 1 | col 0 → same column, skip; col 1 → diagonal with (0,0), skip; col 2 → **safe** → place at (1,2) |
| Row 2 | col 0,1,2,3 → all conflict with (0,0) or (1,2) → **backtrack** to row 1 |
| Row 1 | try next option, col 3 → **safe** → place at (1,3) |
| Row 2 | col 1 → **safe** (no conflict with (0,0) or (1,3)) → place at (2,1) |
| Row 3 | all columns conflict → **backtrack** further, retry, until a valid solution is found |

**Final solution** (one of two for N=4): `board = [1, 3, 0, 2]` — meaning queens at (row0,col1), (row1,col3), (row2,col0), (row3,col2)

```
. Q . .
. . . Q
Q . . .
. . Q .
```

> **Complexity:** Worst-case Time O(N!) (without pruning it would be Nᴺ, but column/diagonal checks prune huge portions of the tree early). Space: O(N) for the board array and O(N) for the recursion depth.

> **Key line for interview:** "Backtracking = DFS + pruning. We make a choice, recurse deeper assuming it's valid, and the moment we can't go further (or finish and want more solutions), we undo that choice and try the next option. N-Queens is the classic teaching example because the 'safe to place here?' check makes the pruning very clear."

---

## Question 32

**How does backtracking generate all Subsets and all Permutations of a set, and how is it used to solve a Sudoku puzzle? Explain with examples.**

### Answer

#### 1. Generating all Subsets (Power Set) using Backtracking

Idea: for each element, there are exactly **two** choices — **include** it in the current subset, or **exclude** it — and we explore both choices recursively. This naturally produces all 2ⁿ subsets.

**Example:** `set = [1, 2, 3]`

```python
def subsets(nums):
    result = []
    path = []

    def backtrack(index):
        if index == len(nums):
            result.append(path[:])              # record the complete subset
            return
        path.append(nums[index])                # CHOOSE: include nums[index]
        backtrack(index + 1)
        path.pop()                                # UN-CHOOSE (backtrack)
        backtrack(index + 1)                      # CHOOSE: exclude nums[index]

    backtrack(0)
    return result

print(subsets([1, 2, 3]))
# [[1,2,3],[1,2],[1,3],[1],[2,3],[2],[3],[]]   (8 = 2³ subsets)
```

**Trace** (simplified), starting with `path=[]`:

```
include 1 -> [1]
  include 2 -> [1,2]
    include 3 -> [1,2,3]  <- record, then backtrack (remove 3)
    exclude 3 -> [1,2]    <- record, then backtrack (remove 2)
  exclude 2 -> [1]
    include 3 -> [1,3]    <- record, backtrack
    exclude 3 -> [1]      <- record, backtrack (remove 1)
exclude 1 -> []
  ... (same pattern for 2 and 3, ending with [] recorded)
```

#### 2. Generating all Permutations using Backtracking

Idea: build the permutation one position at a time. At each position, try every **unused** element; place it, recurse to fill the next position, then **undo** (remove it, mark unused again) to try a different element in that position.

**Example:** `set = [1, 2, 3]`

```python
def permutations(nums):
    result = []
    path = []
    used = [False] * len(nums)

    def backtrack():
        if len(path) == len(nums):
            result.append(path[:])               # complete permutation
            return
        for i in range(len(nums)):
            if not used[i]:
                path.append(nums[i])             # CHOOSE
                used[i] = True
                backtrack()                       # EXPLORE
                path.pop()                          # UN-CHOOSE (backtrack)
                used[i] = False

    backtrack()
    return result

print(permutations([1, 2, 3]))
# [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]   (6 = 3! permutations)
```

**Trace** (simplified), starting with `path=[]`:

```
choose 1 -> [1]
  choose 2 -> [1,2]
    choose 3 -> [1,2,3]  <- record, backtrack (remove 3)
  (no more unused)        backtrack (remove 2)
  choose 3 -> [1,3]
    choose 2 -> [1,3,2]  <- record, backtrack all the way to []
choose 2 -> [2]  ... (same pattern) ...
choose 3 -> [3]  ... (same pattern) ...
```

#### 3. Sudoku Solver using Backtracking

Idea: find the next **empty** cell; try placing digits 1-9 one at a time; for each digit, check if it's **valid** (not already used in the same row, column, or 3×3 box); if valid, place it and recurse to solve the rest of the board; if the recursive call ever fails (no digit works for some later cell), **undo** the current digit (set the cell back to empty) and try the next digit. If no digit works for the current cell, return `False` to trigger backtracking at the **previous** cell.

```python
def is_valid(board, row, col, num):
    for i in range(9):
        if board[row][i] == num or board[i][col] == num:
            return False
    box_row, box_col = (row // 3) * 3, (col // 3) * 3
    for r in range(box_row, box_row + 3):
        for c in range(box_col, box_col + 3):
            if board[r][c] == num:
                return False
    return True

def solve_sudoku(board):
    for row in range(9):
        for col in range(9):
            if board[row][col] == 0:              # empty cell found
                for num in range(1, 10):
                    if is_valid(board, row, col, num):
                        board[row][col] = num      # CHOOSE
                        if solve_sudoku(board):    # EXPLORE
                            return True
                        board[row][col] = 0        # UN-CHOOSE (backtrack)
                return False                        # no digit worked -> backtrack
    return True                                     # no empty cells left -> SOLVED
```

#### 4. Summary — the common backtracking pattern across all three

| Problem | "Choices" at each step | Base case (solution found) |
|---|---|---|
| Subsets | Include or exclude the element | Reached the end of the list |
| Permutations | Pick any unused element | Path length == n |
| Sudoku | Try digits 1-9 in an empty cell | No empty cells remain |
| N-Queens | Try each column in current row | All N rows filled |

> **Key line for interview:** "Every backtracking problem follows the same shape: **choose** a next step, check if it's still valid (pruning), **explore** deeper by recursing, and **un-choose** (undo) to try the next option if this path doesn't pan out or we want all solutions, not just one. Subsets and permutations differ only in what counts as a 'choice' at each step; Sudoku and N-Queens add a validity check before each choice to prune invalid branches early."

---

## Question 33

**How do you choose the right data structure for a given problem? Walk through the decision-making process with examples of common scenarios.**

### Answer

#### 1. The general decision-making process

Before picking a data structure, ask these questions about the problem:

- What **operations** happen most often? (read by index, search, insert/delete at front/back/middle, range queries, "give me the min/max")
- Does **order** matter? Do you need the data sorted, or in a specific sequence (arrival order, priority order)?
- Is the **size** fixed or does it change a lot?
- Do you need to find things by a **key** quickly, or by **relationship** (connections between items)?
- What are the **memory** constraints?

The answers point almost directly at the right structure — most interview "design X" questions are really just this checklist in disguise.

#### 2. Decision Table (requirement → structure → why)

| Requirement | Best Structure | Why |
|---|---|---|
| Fast access by index/position | Array | O(1) direct indexing |
| Frequent insert/delete at both ends | Deque / Linked List | O(1) at either end, no shifting |
| "Last one in, first one out" (undo, matching brackets, call stack) | Stack | O(1) push/pop, LIFO matches the problem's natural order |
| "First one in, first one out" (scheduling, BFS, buffering) | Queue | O(1) enqueue/dequeue, FIFO matches the problem's order |
| Fast lookup by key, order doesn't matter | Hash Table | O(1) average search/insert/delete |
| Need sorted order + range queries + frequent updates | Balanced BST (AVL / Red-Black) | O(log n) search/insert/delete while staying sorted |
| Repeatedly need the current min/max, or "process by priority" | Heap / Priority Queue | O(log n) insert, O(1) peek, O(log n) extract min/max |
| Prefix search / autocomplete | Trie | Shares common prefixes, O(L) lookup (L = word length) |
| Relationships/connections between entities (people, cities, pages) | Graph | Naturally models "who connects to whom" |

#### 3. Worked Examples (common interview "design" questions)

**a) "Design an LRU (Least Recently Used) Cache with O(1) get/put"**
Need: O(1) lookup by key AND O(1) "move to most-recently-used."
→ **Hash Map** (key → node) + **Doubly Linked List** (maintains recency order, O(1) move-to-front and O(1) remove-from-end).

**b) "Build an autocomplete / spell-checker feature"**
Need: fast prefix matching across many words.
→ **Trie** (each path from root = a prefix; walking down the Trie for a typed prefix instantly gives all matching words).

**c) "Show the top-K highest scores in a live leaderboard"**
Need: repeatedly know the K largest values as new scores arrive.
→ **Min-Heap of size K** (keep only the K largest seen so far; O(log K) per update instead of re-sorting everything).

**d) "Suggest 'people you may know' on a social network"**
Need: explore connections, degrees of separation.
→ **Graph + BFS** (friends-of-friends = BFS one or two levels deep from the current user).

**e) "Detect if a set of course prerequisites has a valid order"**
Need: detect cycles, produce a valid sequence.
→ **Graph + DFS** (cycle detection) + **Topological Sort**.

> **Key line for interview:** "Start from the **operations** the problem needs most (not the data itself) — if it's 'fast lookup,' think hash table; if it's 'sorted + changing,' think balanced BST; if it's 'priority order,' think heap; if it's 'connections,' think graph. Most real design questions are solved by combining two simple structures (like Hash Map + Doubly Linked List for LRU cache) rather than inventing something exotic."

---

## Question 34

**How do core data structures (arrays, linked lists, stacks, queues, trees, heaps, hash tables, graphs) map to real-world systems like databases, operating systems, and caches? Give concrete examples.**

### Answer

Data structures aren't just interview topics — they are the actual building blocks inside the real software systems we use every day.

#### 1. In Databases

| Structure | Real-world use | Why |
|---|---|---|
| B-Tree / B+ Tree | Table indexes in MySQL (InnoDB), PostgreSQL, Oracle | Keeps data **sorted** (fast range queries like `age BETWEEN 20 AND 30`); high branching factor means very few disk reads for millions of rows |
| B+ Tree's linked leaf nodes | Sequential range scans | Leaves form a linked list, so "next 10 rows" doesn't require walking the tree again |
| Hash Index | Exact-match lookups (Postgres hash indexes, Redis, Memcached) | O(1) average lookup when you don't need range queries or sorted order |
| Linked List (circular, doubly) | Database buffer pool (LRU page replacement) | Decides which disk pages to evict from memory first |

#### 2. In Operating Systems

| Structure | Real-world use | Why |
|---|---|---|
| Queue | CPU ready queue (Round Robin), I/O request queues, print spooler | Documents/processes handled in the order submitted |
| Stack | Function call stack, compiler expression evaluation, "Undo" in editors | Every function call pushes a stack frame (local vars, return address) |
| Tree (B-tree/H-tree variants) | File system directory structures (NTFS B-trees, ext4 H-trees) | Fast file lookup by name even in huge folders |
| Graph | Deadlock detection ("resource allocation graph") | A cycle in the graph means processes are waiting on each other → deadlock |
| Priority Queue / Heap | Priority-based process scheduling | Higher-priority process is always picked next |

#### 3. In Caches & Networking

| Structure | Real-world use | Why |
|---|---|---|
| Hash Map + Doubly Linked List | LRU Cache (Redis, CDNs, browser caches) | O(1) get/put while maintaining recency order |
| Trie | IP routing tables (longest prefix matching), autocomplete, spell-check | Shares common prefixes, fast lookup by prefix |
| Bloom Filter (bit array + hash functions) | Cassandra, HBase — "is this key definitely NOT in storage?" | Checked BEFORE an expensive disk read, saving huge I/O |
| Graph | Social networks (Facebook's social graph), Google Maps routing, recommendation engines | These systems are literally graphs under the hood (shortest path = Dijkstra/A*) |

#### 4. Summary Table

| Data Structure | Real-world System Example |
|---|---|
| Array | Image pixel grids, fixed-size lookup tables |
| Linked List | LRU buffer pool pages (DB), browser history |
| Stack | Function call stack, compiler expression eval, "Undo" feature |
| Queue | CPU ready queue, print spooler, message queues (Kafka/RabbitMQ) |
| Hash Table | Database hash indexes, Redis/Memcached, OS/compiler symbol tables |
| Tree (B-Tree/B+Tree) | Database table indexes, file system directory structures |
| Heap/Priority Queue | OS process scheduling, Dijkstra's algorithm, top-K leaderboard systems |
| Trie | IP routing tables, autocomplete, spell-check |
| Graph | Social networks, Google Maps routing, recommendation engines, deadlock detection |
| Bloom Filter | Fast "definitely not present" checks before disk lookups (Cassandra, HBase) |

> **Key line for interview:** "Data structures aren't abstract — a database index **is** a B+ tree, an LRU cache **is** a hash map plus a doubly linked list, and OS scheduling **is** a queue or priority queue. Framing an interview answer around a real system (e.g., 'this is exactly how MySQL indexes a primary key') shows you understand not just the structure, but why it was chosen for that system."

---

## Question 35

**What is a hash function, and how does a hash table use it to give O(1) average-case insert/search/delete? What makes a hash function "good"?**

### Answer

A **hash table** stores key-value pairs in an underlying array (called **buckets**). A **hash function** `h(key)` converts a key (string, number, object) into an integer index into that array, so you don't have to scan the array to find a key — you compute its address directly.

```
index = h(key) % table_size
```

#### Why this gives O(1) average time

- **Insert:** compute `h(key)`, go straight to that bucket, place the value there → O(1).
- **Search:** compute `h(key)` again, go straight to that bucket, check if the key is there → O(1).
- **Delete:** same as search, then remove → O(1).

No comparisons against every other element (unlike a linear scan, O(n)), and no sorted order to maintain (unlike a BST, O(log n)) — the hash function jumps directly to the right neighborhood of the array.

#### What makes a hash function "good"

1. **Deterministic** — the same key must always produce the same index (otherwise you could never find it again).
2. **Uniform distribution** — keys should spread evenly across all buckets. A bad hash function that clusters everything into a few buckets degrades performance toward O(n).
3. **Fast to compute** — O(1) itself; otherwise you lose the whole benefit.
4. **Uses the whole key** — e.g., for strings, combine all characters (not just the first letter), or two different keys ("AB" vs "BA") will collide far more than necessary.

A typical string hash (polynomial rolling hash):

```python
def hash_string(key: str, table_size: int) -> int:
    h = 0
    p = 31          # small prime, spreads values well for typical text
    for ch in key:
        h = (h * p + ord(ch)) % table_size
    return h
```

#### Formulas & Numerical Tips (CSIR UGC NET / GATE style)

These are the numbers an exam actually asks you to compute — memorize the formulas, not just the concept.

| Term | Formula | Notes |
|---|---|---|
| Hash index | `h(k) = k mod m` | `m` = table size; this is the **division method**, the most common one asked |
| Mid-square method | `h(k) = middle digits of k²` | square the key, extract the middle `r` digits |
| Multiplication method | `h(k) = ⌊m · (k·A mod 1)⌋` | `A` is a constant, `0 < A < 1` (commonly `A ≈ 0.6180339887`, the golden ratio conjugate); `k·A mod 1` means "fractional part of `k·A`" |
| Load factor | `α = n / m` | `n` = number of keys stored, `m` = table size |

**Tips for solving numericals fast:**

1. **"Insert these keys using `h(k) = k mod m`, which index does key X land in?"** → just compute `X mod m` directly. No probing needed unless the question says the slot is already taken.
2. **"How many keys collide at the same index?"** → group all given keys by `k mod m`; any group with more than one key collides.
3. **Prime table size is preferred** — if `m` is prime (and not close to a power of 2), `k mod m` spreads consecutive/patterned keys (like multiples of 2, 5, 10) more evenly. This "why prime?" reasoning is a frequent MCQ.
4. When a question gives a **sequence of keys and asks for the final table layout**, process keys strictly in the order given — the layout depends on insertion order (later keys probe around earlier ones).

#### Full Program Example with Output

```python
class SimpleHashTable:
    def __init__(self, size=7):
        self.size = size
        self.buckets = [[] for _ in range(size)]   # chaining for simplicity

    def _hash(self, key):
        return sum(ord(c) for c in key) % self.size

    def insert(self, key, value):
        idx = self._hash(key)
        for pair in self.buckets[idx]:
            if pair[0] == key:
                pair[1] = value          # update existing key
                return
        self.buckets[idx].append([key, value])

    def search(self, key):
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        return None

table = SimpleHashTable()
table.insert("apple", 10)
table.insert("banana", 20)
table.insert("cherry", 30)

print("apple ->", table.search("apple"))
print("banana ->", table.search("banana"))
print("mango  ->", table.search("mango"))
```

Output:
```
apple -> 10
banana -> 20
mango  -> None
```

---

**FAQ 35.1 — What is a collision, and how do chaining and open addressing (linear probing, quadratic probing, double hashing) each handle it? Compare them.**

A **collision** happens when two different keys hash to the same index: `h(key1) == h(key2)`. Since the table size is finite and keys are usually far more varied than the table size, collisions are inevitable (pigeonhole principle) — the question is only how you resolve them.

**1. Separate Chaining**

Each bucket holds a **list** (or linked list) of all key-value pairs that hashed to that index. A collision just means appending to that bucket's list.

```
Index 3: [("apple", 10), ("grape", 50)]   <- both hashed to 3
```

- Insert/search/delete: compute index, then scan that bucket's (usually short) list.
- Simple to implement; table never "fills up" in the traditional sense.
- Extra memory for list pointers; worst case (everything in one bucket) degrades to O(n).

**2. Open Addressing — Linear Probing**

Everything lives directly in the array itself (no extra list). On collision, keep checking the **next** slot (`+1, +2, +3, ...`) until an empty one is found.

```
h(key) = idx
while buckets[idx] is occupied:
    idx = (idx + 1) % table_size
place key at idx
```

- Cache-friendly (sequential memory access).
- Prone to **primary clustering** — once a run of filled slots forms, it keeps growing, because any key landing anywhere in that run has to probe through the whole run.

**3. Open Addressing — Quadratic Probing**

Same idea, but the probe sequence jumps quadratically: `idx, idx+1², idx+2², idx+3², ...` (i.e., `idx + i²`).

```
idx = (h(key) + i*i) % table_size   for i = 0, 1, 2, 3, ...
```

- Reduces primary clustering (keys spread out faster).
- Can still suffer **secondary clustering** — keys that collide on the *first* probe follow the *same* probe sequence afterward.

**4. Open Addressing — Double Hashing**

Uses a **second** hash function to decide the step size, so different colliding keys follow different probe sequences entirely.

```
idx = (h1(key) + i * h2(key)) % table_size   for i = 0, 1, 2, 3, ...
```

- Virtually eliminates clustering — closest to truly random probing.
- Slightly more computation per probe (two hash functions instead of one).

**Comparison table:**

| Method | Extra memory | Clustering | Cache behavior | Worst case |
|---|---|---|---|---|
| Chaining | Yes (lists) | None | Poor (pointer chasing) | O(n) in one bucket |
| Linear probing | No | Primary clustering | Excellent | O(n) with full clusters |
| Quadratic probing | No | Secondary clustering | Good | O(n) |
| Double hashing | No | Minimal | Good | O(n), rare in practice |

#### Formulas & Numerical Tips (CSIR UGC NET / GATE style)

| Method | Probe sequence formula | How to compute by hand |
|---|---|---|
| Linear probing | `h_i(k) = (h(k) + i) mod m`, `i = 0,1,2,...` | try `h(k)`, then `h(k)+1`, `h(k)+2`, ... wrapping around `m` |
| Quadratic probing | `h_i(k) = (h(k) + c₁i + c₂i²) mod m`, commonly `h_i(k) = (h(k) + i²) mod m` | try `h(k)`, then `h(k)+1`, `h(k)+4`, `h(k)+9`, ... |
| Double hashing | `h_i(k) = (h₁(k) + i·h₂(k)) mod m`, `i = 0,1,2,...` | common choice: `h₁(k) = k mod m`, `h₂(k) = R − (k mod R)` where `R` is a prime `< m` |

**Average number of probes** (classic NET/GATE numerical, in terms of load factor `α = n/m`):

| Scheme | Successful search | Unsuccessful search |
|---|---|---|
| Linear probing | `½ (1 + 1/(1−α))` | `½ (1 + 1/(1−α)²)` |
| Double hashing (uniform hashing approx.) | `(1/α) · ln(1/(1−α))` | `1/(1−α)` |
| Separate chaining | `1 + α/2` | `α` (average chain length) |

**Tips for solving numericals fast:**

1. **"Insert these keys with linear probing, `h(k) = k mod m`. What is the final position of key X?"** → compute `h(X)`, and if that slot is already filled (by an earlier key in the sequence), move to the next slot `(+1, +2, ...)`, wrapping with `mod m`, until you hit an empty slot.
2. **For quadratic probing**, the offsets are `0, 1, 4, 9, 16, ...` (perfect squares) added to `h(k)`, each `mod m` — don't forget to wrap around.
3. **For double hashing**, always compute `h₂(k)` first (it must never evaluate to 0, or you'd loop on the same slot forever), then step by that amount each probe.
4. **Plug `α` directly into the average-probes formulas above** — most numericals just give you `n` and `m`, so compute `α = n/m` first, then substitute into whichever formula the question asks for (successful vs. unsuccessful search).
5. **Clustering identification:** if a question shows a run of consecutive filled slots and asks "which probing method caused this," primary clustering (long *consecutive* runs) → linear probing; scattered small clumps → quadratic; near-random → double hashing.

#### Full Program Example with Output

```python
class LinearProbingHashTable:
    def __init__(self, size=7):
        self.size = size
        self.table = [None] * size     # each slot: (key, value) or None

    def _hash(self, key):
        return key % self.size

    def insert(self, key, value):
        idx = self._hash(key)
        for _ in range(self.size):             # probe at most `size` times
            if self.table[idx] is None or self.table[idx][0] == key:
                self.table[idx] = (key, value)
                return
            idx = (idx + 1) % self.size        # linear probe: next slot
        raise Exception("Hash table is full")

    def search(self, key):
        idx = self._hash(key)
        for _ in range(self.size):
            if self.table[idx] is None:
                return None
            if self.table[idx][0] == key:
                return self.table[idx][1]
            idx = (idx + 1) % self.size
        return None

ht = LinearProbingHashTable(size=7)
for k in [10, 17, 24, 31]:       # 10%7=3, 17%7=3, 24%7=3, 31%7=3 -> all collide!
    ht.insert(k, f"value_{k}")

print(ht.table)
print("search 24 ->", ht.search(24))
print("search 99 ->", ht.search(99))
```

Output:
```
[None, None, None, (10, 'value_10'), (17, 'value_17'), (24, 'value_24'), (31, 'value_31')]
search 24 -> value_24
search 99 -> None
```

(All four keys hash to index 3 — linear probing pushes them into slots 3, 4, 5, 6 one after another.)

---

**FAQ 35.2 — What is load factor, and why and how does a hash table rehash when it grows too large?**

**Load factor** measures how "full" a hash table is:

```
load_factor (α) = number_of_stored_elements / table_size
```

- `α = 0` → empty table.
- `α = 1` → exactly as many elements as slots (for open addressing, this is the absolute max — the table is completely full).
- Chaining can technically exceed `α = 1` (multiple keys per bucket), but performance still degrades as α grows.

**Why load factor matters:** as α increases, collisions become more frequent, and the average chain length (or probe sequence length) grows, pushing insert/search/delete away from O(1) toward O(n). Most implementations keep α below a threshold:

- Python's `dict` resizes around α ≈ 0.66 (two-thirds full).
- Java's `HashMap` resizes at the default load factor 0.75.

**Rehashing** is the fix: when α crosses the threshold,
1. Allocate a **new**, larger underlying array (commonly double the size).
2. **Re-insert every existing key** into the new array using the hash function recomputed against the new size (`h(key) % new_size` — the index changes because the modulus changed).
3. Discard the old array.

This is an O(n) operation, but it happens rarely (geometric doubling means the *total* rehashing cost across n insertions is still O(n) amortized — same idea as dynamic array resizing).

#### Formulas & Numerical Tips (CSIR UGC NET / GATE style)

| Term | Formula |
|---|---|
| Load factor | `α = n / m` (n = elements stored, m = table size) |
| Threshold / resize trigger | rehash when `n / m > max_load_factor` ⟺ `n > max_load_factor × m` |
| New size after rehash | `m_new = 2 × m_old` (most common; some implementations use the next prime ≥ `2m`) |
| Amortized insert cost | O(1) — total cost of all rehashes across n inserts is O(n), so average per insert stays O(1) |

**Tips for solving numericals fast:**

1. **"A hash table has size m, max load factor L. After how many insertions does it first rehash?"** → find the smallest `n` such that `n/m > L`, i.e. `n > L×m`, so the answer is `n = ⌊L×m⌋ + 1`.
2. **"Table resizes from m to 2m — how many elements get a *different* index after rehashing?"** → for `h(k) = k mod m`, a key keeps the same index only if `k mod m == k mod 2m`; in general, expect **roughly half** the keys to move (this is the standard NET "why rehashing costs O(n)" trick question).
3. **Don't confuse load factor with "percentage full" loosely** — for open addressing, α is literally the fraction of slots occupied (max 1.0); for chaining, α is the *average chain length*, and can exceed 1.
4. **If asked for load factor after a mix of inserts and deletes**, just recompute `n` as the *current* count of stored keys (not total inserts ever made) divided by the *current* table size — deletions reduce `n` but not `m`.

#### Full Program Example with Output

```python
class RehashingHashTable:
    def __init__(self, size=4, max_load_factor=0.7):
        self.size = size
        self.count = 0
        self.max_load_factor = max_load_factor
        self.buckets = [[] for _ in range(size)]

    def _hash(self, key, size):
        return key % size

    def insert(self, key, value):
        if (self.count + 1) / self.size > self.max_load_factor:
            self._rehash()
        idx = self._hash(key, self.size)
        self.buckets[idx].append((key, value))
        self.count += 1

    def _rehash(self):
        old_buckets = self.buckets
        self.size *= 2                           # double the table size
        self.buckets = [[] for _ in range(self.size)]
        for bucket in old_buckets:
            for key, value in bucket:
                idx = self._hash(key, self.size)  # recompute index for new size
                self.buckets[idx].append((key, value))
        print(f"-> rehashed! new size = {self.size}")

    def load_factor(self):
        return self.count / self.size

ht = RehashingHashTable(size=4, max_load_factor=0.7)
for k in [1, 2, 3, 4, 5]:
    ht.insert(k, f"v{k}")
    print(f"inserted {k}, load_factor = {ht.load_factor():.2f}, table_size = {ht.size}")
```

Output:
```
inserted 1, load_factor = 0.25, table_size = 4
inserted 2, load_factor = 0.50, table_size = 4
-> rehashed! new size = 8
inserted 3, load_factor = 0.38, table_size = 8
inserted 4, load_factor = 0.50, table_size = 8
inserted 5, load_factor = 0.62, table_size = 8
```

(With `size=4` and `max_load_factor=0.7`, inserting the 3rd element would push load factor to `3/4 = 0.75 > 0.7`, so rehashing is triggered *before* that insert, doubling the table to size 8.)

---

**FAQ 35.3 — Where is hashing actually used in real systems — sets, maps, caching, frequency counting?**

| Application | How hashing is used | Example |
|---|---|---|
| **Sets** (membership testing) | Each element hashes to a bucket; checking "is X in the set?" is an O(1) hash lookup instead of an O(n) scan | Python `set`, checking if a username is already taken |
| **Maps / dictionaries** | Key → value lookups in O(1) average time | Python `dict`, JSON objects, environment variables, routing tables (URL path → handler) |
| **Caching** | Cache keys (e.g., a request signature or DB query) hash to a slot holding the cached result; an LRU cache combines a hash map (O(1) lookup) with a doubly linked list (O(1) recency update) | Redis, Memcached, browser HTTP cache, CDN edge caches |
| **Frequency counting** | A hash map from item → count lets you tally occurrences in a single O(n) pass instead of repeatedly scanning | Word frequency in text, "most frequent element," detecting duplicates |
| **Database indexing** | Hash indexes give O(1) average lookup for exact-match queries (no range queries, unlike a B-tree) | PostgreSQL hash indexes, Redis as a key-value store |
| **Security** | Cryptographic hash functions (SHA-256, bcrypt) are a specialized, one-way kind of hash function used to store passwords and verify data integrity | Password storage, file checksums, digital signatures |

#### Formulas & Numerical Tips (CSIR UGC NET / GATE style)

| Term | Formula | Notes |
|---|---|---|
| Birthday paradox (collision probability) | `P(collision) ≈ 1 − e^(−n²/2m)` | `n` = number of items hashed, `m` = number of possible hash values (table size / hash space) |
| Keys needed for ~50% collision chance | `n ≈ 1.1774 × √m` | the classic "how many keys before a collision becomes likely" numerical |
| Frequency counting — time complexity | O(n) time, O(k) space | `n` = input size, `k` = number of distinct keys; one pass with a hash map beats O(n²) nested-loop counting or O(n log n) sort-then-count |
| Set membership check | O(1) average per check, O(n) total for n checks | vs. O(n) per check (O(n²) total) with a linear scan / unsorted array |

**Tips for solving numericals fast:**

1. **"How many random keys must be hashed into an m-slot table before a collision is likely (>50%)?"** → use `n ≈ 1.1774√m`; e.g., for `m = 365` (the literal birthday problem), `n ≈ 23`.
2. **"Compare hash-map frequency counting vs. nested-loop counting — what's the complexity gain?"** → nested loop is O(n²) (compare every pair), hash map is O(n) (one pass, O(1) average increment per element) — always state both time *and* the O(k) extra space trade-off.
3. **"Why is a hash set faster than an array for duplicate detection?"** → array requires O(n) scan per check → O(n²) total; hash set gives O(1) average check → O(n) total. This complexity jump (O(n²) → O(n)) is the most commonly tested "why hashing" numerical/conceptual question.
4. **For LRU cache numericals** ("what is the time complexity of get/put"), the answer is always **O(1)** for both, because it's a hash map (O(1) lookup) combined with a doubly linked list (O(1) insert/remove at known node) — never O(log n) or O(n).

#### Full Program Example with Output

```python
from collections import Counter

text = "the quick brown fox jumps over the lazy dog the fox runs"
words = text.split()

# Frequency counting with a hash map
freq = {}
for w in words:
    freq[w] = freq.get(w, 0) + 1      # O(1) average lookup + update per word

print("Frequency map:", freq)

# Most frequent word, using Counter (also hash-map based)
most_common = Counter(words).most_common(1)
print("Most frequent word:", most_common)

# Set membership: detect first duplicate word in O(n) using a hash set
seen = set()
first_duplicate = None
for w in words:
    if w in seen:          # O(1) average membership check
        first_duplicate = w
        break
    seen.add(w)
print("First repeated word:", first_duplicate)
```

Output:
```
Frequency map: {'the': 3, 'quick': 1, 'brown': 1, 'fox': 2, 'jumps': 1, 'over': 1, 'lazy': 1, 'dog': 1, 'runs': 1}
Most frequent word: [('the', 3)]
First repeated word: the
```

---

## Formula Quick-Reference Summary

A condensed cheat-sheet of the key closed-form results from the Recursion, Stack, and Sorting sections above (Questions 3–5).

#### Recursion (Question 5)

| Problem | Formula | Notes |
|---|---|---|
| Factorial — total function calls | `n + 1` | `n` recursive calls down to `factorial(n)...factorial(1)` plus the base-case call `factorial(0)` |
| Fibonacci — total recursion-tree nodes (naive `fib(n)`) | `Calls(n) = 2·F(n+1) − 1` | `F` is the standard Fibonacci sequence; e.g. `fib(5)`: `F(6)=8 → Calls(5) = 2×8−1 = 15` (matches the 15-node tree drawn above) |
| Fibonacci — time complexity | `O(2ⁿ)` | Each call branches into 2 more calls, with heavy repeated (overlapping) subproblems |
| Tower of Hanoi — minimum moves | `2ⁿ − 1` | From the recurrence `T(n) = 2·T(n−1) + 1`; e.g. `n=3 → 7` moves, matching the trace above |
| Tower of Hanoi — time complexity | `O(2ⁿ)` | Exactly `2ⁿ − 1` moves required |
| Tower of Hanoi — max simultaneous stack calls (depth) | `n + 1` | The `n` nested calls `hanoi(n)…hanoi(1)` plus the base-case call `hanoi(0)` |

#### Stack (Question 3)

- Worked trace — `push(10), push(20), push(30), pop(), push(40), pop(), pop()`: the 3 popped values, in order, are **30, 40, 20**; `peek()` after the final `pop()` returns **10** (the one element left on the stack).
- Final `top` index after a sequence of successful pushes/pops (0-indexed array, `top` starts at `-1`): `top_final = −1 + (number of pushes) − (number of pops)`. After `n` successful pushes with no pops: `top = n − 1`.
- Elements currently held, given `top`: `count = top + 1`.
- Given `top` and `capacity`: free slots remaining `= capacity − (top + 1)`; once total push *attempts* exceed `capacity`, the excess attempts are overflows (`overflow count = attempts − capacity`, when positive).
- Overflow/underflow counting: simulate the operation sequence — an **overflow** is any `push` attempted while already full (`top == capacity − 1`); an **underflow** is any `pop` attempted while already empty (`top == −1`); both are failed ops that leave the stack unchanged, so count them as you trace through.

#### Balanced Brackets (Stack Application)

- Maximum number of opening brackets sitting in the stack at any one time = the deepest level of *unclosed* nesting reached during the scan (track a running stack size and take its max).
- First mismatch is detected the moment a **closing** bracket is scanned and either (a) the stack is empty (nothing to match it to), or (b) the top of the stack is an opening bracket of a **different** type than the closing one — whichever happens first, scanning left to right.

#### Postfix / Prefix / Infix Evaluation (Question 4)

- Postfix: evaluate by scanning **left to right** (operand → push; operator → pop two, compute, push result).
- Prefix: evaluate by scanning **right to left** (operand → push; operator → pop two, compute in the opposite pop order, push result).
- Infix: must follow operator **precedence** and **associativity** rules to evaluate or convert correctly (no fixed scan direction alone is enough).
- Precedence (high → low): `^` (power) → `*`, `/` (multiplication/division) → `+`, `-` (addition/subtraction). Associativity: `^` is right-to-left; `*`, `/`, `+`, `-` are left-to-right.

#### Sorting (Question 28)

- Bubble sort: each pass compares **adjacent pairs**, starting from the 1st element and moving rightward, swapping whenever out of order; total swaps/comparisons depend on the specific input (trace it to count exactly).
- Optimized (early-exit) bubble sort: once a full pass makes **zero swaps**, the array is sorted and it stops — but that confirming pass still needs `n − 1` comparisons before it can conclude this.
- Selection sort: repeatedly scan the remaining unsorted suffix to find its minimum, then swap it into place; number of comparisons on `n` elements = `n(n − 1) / 2`.
- Insertion sort: take each next element and insert it into its correct position within the already-sorted portion built up so far (shifting larger elements right to make room), rather than building a separate new array.
