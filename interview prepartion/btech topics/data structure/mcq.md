# Data Structures — MCQ Quiz (Recursion, Stacks)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.

---

## Fibonacci

**1.** How many total nodes are in the naive recursion tree for `fib(5)`? Count the original call and every base-case call.

A. 5
B. 9
C. 15
D. 31

<details>
<summary>Answer</summary>

**C — 15 calls.** Using `Calls(n) = 2·F(n+1) − 1`: `Calls(5) = 2·F(6) − 1 = 2(8) − 1 = 15`.

</details>

**2.** What value does `fib(6)` return? Use `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n−1) + F(n−2)`.

A. 5
B. 8
C. 13
D. 25

<details>
<summary>Answer</summary>

**B — 8.** `F(6) = F(5) + F(4) = 5 + 3 = 8`.

</details>

**6.** What is a common Big-O upper bound for naive recursive Fibonacci? Each call to `fib(n)` for `n ≥ 2` computes `fib(n−1)` and `fib(n−2)` without caching.

A. O(log n)
B. O(n)
C. O(n²)
D. O(2ⁿ)

<details>
<summary>Answer</summary>

**D — O(2ⁿ).** Each call can create two child calls, and the depth is at most n. That makes O(2ⁿ) an upper bound. The tighter bound is Θ(1.618ⁿ) because the n−2 branch reaches its base case sooner.

</details>

---

## Tower of Hanoi

**3.** What is the minimum number of moves needed to transfer 4 disks in the standard three-peg Tower of Hanoi?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**C — 15 moves.** `2⁴ − 1 = 15`.

</details>

**4.** What is the maximum number of calls on the stack at the same time when solving Tower of Hanoi for 4 disks? Assume the function stops at `n = 0` and count that base-case call.

A. 4
B. 5
C. 8
D. 15

<details>
<summary>Answer</summary>

**B — 5 calls on the stack.** The deepest path is `4 → 3 → 2 → 1 → 0`.

</details>

**7.** What is the time complexity of the standard recursive Tower of Hanoi solution for `n` disks?

A. O(n)
B. O(n log n)
C. O(n²)
D. O(2ⁿ)

<details>
<summary>Answer</summary>

**D — O(2ⁿ).** Move n−1 disks, move the largest disk once, then move n−1 disks again. The recurrence is `T(n) = 2T(n−1) + 1`, giving exactly `2ⁿ − 1` moves.

</details>

**8.** If the number of disks increases from `n` to `n + 1`, how does the Tower of Hanoi move count change?

A. It increases by 1
B. It doubles
C. It doubles and increases by 1
D. It squares

<details>
<summary>Answer</summary>

**C — It doubles and increases by 1.** With 3 disks, you need 7 moves. With 4 disks, you need `2×7 + 1 = 15`.

</details>

---

## Factorial

**5.** How many total function calls are made to compute `factorial(5)` recursively? The function calls `factorial(n−1)` until `n = 0`. Count the original call and the base-case call.

A. 5
B. 6
C. 10
D. 120

<details>
<summary>Answer</summary>

**B — 6 calls.** The call chain is `5 → 4 → 3 → 2 → 1 → 0`.

</details>

**9.** What is the time complexity of computing `n!` recursively? Assume each multiplication takes constant time.

A. O(log n)
B. O(n)
C. O(2ⁿ)
D. O(n!)

<details>
<summary>Answer</summary>

**B — O(n).** There is one call for each input from n down to 0, so the function makes n + 1 calls and performs n multiplications.

</details>

---

## Stack

**10.** Pop order. An empty stack executes `push(10)`, `push(20)`, `push(30)`, `pop()`, `push(40)`, `pop()`, `pop()`. What are the three popped values, in order?

A. 30, 20, 40
B. 30, 40, 20
C. 10, 20, 30
D. 40, 30, 20

<details>
<summary>Answer</summary>

**B — 30, 40, 20.** Trace: push 10 → `[10]`; push 20 → `[10,20]`; push 30 → `[10,20,30]`; pop → returns **30**, `[10,20]`; push 40 → `[10,20,40]`; pop → returns **40**, `[10,20]`; pop → returns **20**, `[10]`.

</details>

**11.** What is the peek value? An empty stack executes `push(10)`, `push(20)`, `push(30)`, `pop()`, `push(40)`, `pop()`, `pop()`. What does `peek()` return after the final `pop()`?

A. 10
B. 20
C. 30
D. 40

<details>
<summary>Answer</summary>

**A — 10.** After the full sequence (see Q10's trace), only `10` remains on the stack, so `peek()` returns **10**.

</details>

**12.** Array top index. A stack starts empty. It executes four successful pushes, two pops, and one push. What is the final value of `top`?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** For an array-based stack, `top` starts at `-1`. Four pushes: `-1 → 0 → 1 → 2 → 3` (4 elements, `top = 3`). Two pops: `3 → 2 → 1`. One more push: `1 → 2`. Final `top = 2` (holding 3 elements total).

</details>

**13.** Overflow and underflow. An empty array stack has capacity 3. Execute four pushes followed by four pops. A failed operation leaves the stack unchanged. How many overflows and underflows occur?

A. 0, 0
B. 1, 0
C. 0, 1
D. 1, 1

<details>
<summary>Answer</summary>

**D — 1, 1.** Pushes: push1 `[a]`, push2 `[a,b]`, push3 `[a,b,c]` (now full), push4 → **overflow** (capacity 3 exceeded, stack unchanged). Pops: pop → `c`, `[a,b]`; pop → `b`, `[a]`; pop → `a`, `[]` (now empty); pop → **underflow** (stack already empty). Total: 1 overflow, 1 underflow.

</details>

**14.** Stack permutation. Input values 1, 2, 3 must be pushed in that order, but you may pop between pushes. Which output is impossible?

A. 2, 1, 3
B. 2, 3, 1
C. 3, 1, 2
D. 3, 2, 1

<details>
<summary>Answer</summary>

**C — 3, 1, 2 is impossible.** Simulate with the rule "push the next input, or pop if the stack's top matches the next required output": pushing 1, 2, 3 gets `3` out first (pop → `3`, stack `[1,2]`), but the next required output is `1` — and `1` is buried under `2`, which must come out first. Since all inputs are already pushed, there's no way to reach `1` before `2`, so `3, 1, 2` can never be produced. (The other three are all valid stack permutations of 1, 2, 3.)

</details>

**15.** Find the final top. An empty stack performs 12 successful pushes and 5 successful pops. What is the final top index?

A. 5
B. 6
C. 7
D. 8

<details>
<summary>Answer</summary>

**B — 6.** `top` starts at `-1`. After 12 pushes: `top = -1 + 12 = 11`. After 5 pops: `top = 11 - 5 = 6`.

</details>

**16.** Find the number of unused slots. An array stack has capacity 12 and `top = 7`. How many more elements can be pushed without overflow?

A. 3
B. 4
C. 5
D. 7

<details>
<summary>Answer</summary>

**B — 4.** Elements currently held = `top + 1 = 8`. Free slots = `capacity − elements = 12 − 8 = 4` (equivalently, `n − 1 − top = 12 − 1 − 7 = 4`).

</details>

**17.** Count overflow and underflow. An empty stack of capacity 4 attempts 7 pushes followed by 6 pops. How many overflows and underflows occur, respectively?

A. 2, 3
B. 3, 2
C. 3, 3
D. 4, 2

<details>
<summary>Answer</summary>

**B — 3, 2.** Pushes: the first 4 succeed (stack fills to capacity 4); pushes 5, 6, 7 each **overflow** (3 overflows), since the stack is already full. Pops: the first 4 succeed, removing all 4 elements (stack now empty); pops 5 and 6 each **underflow** (2 underflows), since the stack is already empty. Total: 3 overflows, 2 underflows.

</details>

---

## Balanced Brackets (Stack Application)

**18.** Maximum bracket depth. While checking `{[()()]([])}` from left to right, what is the maximum number of opening brackets in the stack at once?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** Trace the stack depth, pushing each opening bracket and popping on its match:
`{`→1, `[`→2, `(`→3 (peak), `)`→2, `(`→3 (peak again), `)`→2, `]`→1, `(`→2, `[`→3 (peak again), `]`→2, `)`→1, `}`→0.
The stack depth reaches **3** at its highest (e.g., `{[(` ), and never goes higher.

</details>

**19.** First bracket error. For `([)]{}`, at which 1-based position does the stack-based checker first detect a mismatch?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — position 3.** Trace: pos 1 `(` → push, stack `(`; pos 2 `[` → push, stack `([`; pos 3 `)` → closing bracket, compare against the stack's top `[` — `)` should match `(`, not `[`, so the checker reports a mismatch right here, at **position 3** (it never even gets to see `]` at position 4).

</details>

---

## Postfix Expression Evaluation

**20.** Evaluate the postfix expression `8 2 3 ^ / 4 2 * +`.

A. 8
B. 9
C. 12
D. 16

<details>
<summary>Answer</summary>

**B — 9.** Trace with a stack (operator pops `b` then `a`, computes `a op b`):
push 8 → `[8]`; push 2 → `[8,2]`; push 3 → `[8,2,3]`; `^` → pop 3, pop 2 → `2^3 = 8`, push → `[8,8]`; `/` → pop 8, pop 8 → `8/8 = 1`, push → `[1]`; push 4 → `[1,4]`; push 2 → `[1,4,2]`; `*` → pop 2, pop 4 → `4*2 = 8`, push → `[1,8]`; `+` → pop 8, pop 1 → `1+8 = 9`, push → `[9]`.
Result = **9**.

</details>

**21.** Infix to postfix. Convert `(8 + 2) * (9 - 3) / 5` to postfix.

A. 8 2 + 9 3 - * 5 /
B. 8 2 + 9 3 - 5 / *
C. 8 2 9 3 - * + 5 /
D. 8 2 + 9 3 - 5 * /

<details>
<summary>Answer</summary>

**A — `8 2 + 9 3 - * 5 /`.** Trace: `(` push; `8` → output; `+` push (top is `(`); `2` → output `8 2`; `)` pops `+` → output `8 2 +`, discard `(`; `*` push (stack empty) → stack `*`; `(` push → stack `* (`; `9` → output `8 2 + 9`; `-` push (top is `(`); `3` → output `8 2 + 9 3`; `)` pops `-` → output `8 2 + 9 3 -`, discard `(`; `/` has equal precedence to stack top `*` (left-associative) → pop `*` → output `8 2 + 9 3 - *`, then push `/`; `5` → output `8 2 + 9 3 - * 5`; end → pop `/` → final output `8 2 + 9 3 - * 5 /`.

</details>

## Sorting

**22.** Bubble sort — first pass. Starting with `[7, 3, 5, 2, 6]`, what is the array after one complete left-to-right pass?

A. [3, 5, 2, 6, 7]
B. [2, 3, 5, 6, 7]
C. [3, 5, 2, 7, 6]
D. [3, 2, 5, 6, 7]

<details>
<summary>Answer</summary>

**A — `[3, 5, 2, 6, 7]`.** Compare adjacent pairs left to right, swapping whenever the left element is bigger:
`[7,3,5,2,6]` → compare (7,3) swap → `[3,7,5,2,6]` → compare (7,5) swap → `[3,5,7,2,6]` → compare (7,2) swap → `[3,5,2,7,6]` → compare (7,6) swap → `[3,5,2,6,7]`.
The large value 7 "bubbles" all the way to the end in a single pass; the rest of the array isn't fully sorted yet.

</details>

**23.** Bubble sort — total swaps. How many swaps does standard bubble sort perform on `[4, 1, 3, 2]`?

A. 3
B. 5
C. 4
D. 6

<details>
<summary>Answer</summary>

**C — 4.** Pass 1: `[4,1,3,2]` → swap(4,1) → `[1,4,3,2]` → swap(4,3) → `[1,3,4,2]` → swap(4,2) → `[1,3,2,4]` (3 swaps). Pass 2: `[1,3,2,4]` → no swap(1,3) → swap(3,2) → `[1,2,3,4]` (1 swap). Pass 3: `[1,2,3,4]` → no swaps, array sorted. Total swaps = 3 + 1 = **4**.

</details>

**24.** Optimized bubble sort — early exit. An already sorted array has 12 elements. Bubble sort stops after the first pass that makes no swaps. How many comparisons does it make?

A. 0
B. 11
C. 12
D. 66

<details>
<summary>Answer</summary>

**B — 11.** Even on an already-sorted array, the optimized version must still make one full pass to *confirm* no swaps are needed before it can stop. One pass over `n = 12` elements compares each adjacent pair: `n − 1 = 11` comparisons, zero swaps, then it exits early (skipping the remaining 10 passes a non-optimized version would otherwise run).

</details>

**25.** Selection sort — comparison count. Standard selection sort scans the entire unsorted suffix to find the minimum on each pass. How many comparisons does it make on 10 elements?

A. 9
B. 20
C. 50
D. 45

<details>
<summary>Answer</summary>

**D — 45.** Pass `i` (0-indexed) scans the remaining `n − i − 1` elements to find the minimum. Total comparisons = `(n−1) + (n−2) + ... + 1 = n(n−1)/2`. For `n = 10`: `10 × 9 / 2 = 45`. Unlike bubble sort, this count never changes — selection sort always scans the full unsorted suffix regardless of how sorted the input already is.

</details>

**26.** Insertion sort — shifts versus comparisons. Sort `[5, 2, 4, 6, 1, 3]` using insertion sort. Count each move of a larger element one position right as a shift. Count every comparison of the current key with an earlier element, including a comparison that stops the shifting. What are the totals (shifts, comparisons)?

A. (9, 9)
B. (12, 9)
C. (9, 12)
D. (10, 13)

<details>
<summary>Answer</summary>

**C — (9, 12).** Trace (key = element being inserted; each `arr[j] > key` check is one comparison, each resulting move is one shift):

- `i=1`, key=2: compare 5>2 → shift `[2,5,4,6,1,3]` (1 shift, 1 comparison); reach start, no element left to compare.
- `i=2`, key=4: compare 5>4 → shift `[2,4,5,6,1,3]` (2 shifts, 2 comparisons); compare 2>4 → false, stop (3 comparisons).
- `i=3`, key=6: compare 5>6 → false, stop immediately (4 comparisons, 0 shifts) — array unchanged `[2,4,5,6,1,3]`.
- `i=4`, key=1: compare 6>1 → shift (5 shifts, 5 comparisons); compare 5>1 → shift (6 shifts, 6 comparisons); compare 4>1 → shift (7 shifts, 7 comparisons); compare 2>1 → shift (8 shifts, 8 comparisons); reach start, no element left → `[1,2,4,5,6,3]`.
- `i=5`, key=3: compare 6>3 → shift (9 shifts, 9 comparisons); compare 5>3 → shift (10 shifts, 10 comparisons); compare 4>3 → shift (11 shifts, 11 comparisons); compare 2>3 → false, stop (12 comparisons) → `[1,2,3,4,5,6]`.

Totals: **9 shifts, 12 comparisons.** Note comparisons ≥ shifts, because every pass that ends by finding a smaller (or no) earlier element spends one extra "stopping" comparison that doesn't produce a shift.

</details>

**27.** Merge — maximum comparisons. Two nonempty sorted arrays contain 5 and 7 elements. A standard merge compares the first remaining element of each array and copies any leftover elements when one array is exhausted. What is the maximum number of comparisons?

A. 11
B. 10
C. 12
D. 35

<details>
<summary>Answer</summary>

**A — 11 comparisons.** A merge compares the **first remaining element in each array**, copies the smaller one to the result, and advances only in the array it copied from.

Example that takes all 11 comparisons — Array A (5 elements) → `[2, 4, 6, 8, 11]`, Array B (7 elements) → `[1, 3, 5, 7, 9, 10, 12]`:

| Comparison | Front of A | Front of B | Copy to result |
|---|---|---|---|
| 1 | 2 | 1 | 1 |
| 2 | 2 | 3 | 2 |
| 3 | 4 | 3 | 3 |
| 4 | 4 | 5 | 4 |
| 5 | 6 | 5 | 5 |
| 6 | 6 | 7 | 6 |
| 7 | 8 | 7 | 7 |
| 8 | 8 | 9 | 8 |
| 9 | 11 | 9 | 9 |
| 10 | 11 | 10 | 10 |
| 11 | 11 | 12 | 11 |

After comparison 11, Array A is exhausted (all 5 of its elements have been copied). The one remaining element of B, `12`, is copied directly **without a further comparison**.

**Exam formula:** merging arrays of size `a` and `b` takes **at most `a + b − 1` comparisons** — one comparison per element copied, except the very last element, which is copied for free once the other array runs out. For `a = 5`, `b = 7`: `5 + 7 − 1 = 11`.

</details>

**28.** Merge sort — worst-case comparisons. Standard merge sort repeatedly splits an array of 16 elements into equal halves. What is the exact worst-case comparison count?

A. 32
B. 48
C. 64
D. 49

<details>
<summary>Answer</summary>

**D — 49.** Split `16 → 8+8 → 4+4+4+4 → ...` down to single elements, then add up the **maximum** comparisons (`a + b − 1`, from MCQ 27) for every merge at every level, working back up:

| Level (merging pairs of size) | Number of merges | Max comparisons per merge (`a+b−1`) | Comparisons at this level |
|---|---|---|---|
| 1 + 1 → 2 | 8 | 1 | 8 |
| 2 + 2 → 4 | 4 | 3 | 12 |
| 4 + 4 → 8 | 2 | 7 | 14 |
| 8 + 8 → 16 | 1 | 15 | 15 |
| **Total** | | | **49** |

**Exam formula:** for `n` a power of 2, merge sort's exact worst-case comparison count is `n·log₂(n) − n + 1`. For `n = 16`: `16 × 4 − 16 + 1 = 64 − 16 + 1 = 49`. This is **less** than `n log₂ n = 64` (option C) because the very last element merged at each step is copied for free, not compared.

</details>

**29.** Quick sort — worst-case comparisons. Quick sort uses the last element as pivot on an already sorted array of 9 distinct elements. Partitioning a subarray of size `k` makes `k−1` pivot comparisons. What is the total?

A. 36
B. 28
C. 45
D. 81

<details>
<summary>Answer</summary>

**A — 36.** On an already-sorted array, the last element is always the **maximum** of the current subarray, so every element else is smaller — the partition is maximally unbalanced: one side gets `k−1` elements, the other gets 0.

| Partition | Subarray size | Comparisons (`size−1`) |
|---|---|---|
| 1 | 9 | 8 |
| 2 | 8 | 7 |
| 3 | 7 | 6 |
| 4 | 6 | 5 |
| 5 | 5 | 4 |
| 6 | 4 | 3 |
| 7 | 3 | 2 |
| 8 | 2 | 1 |
| 9 | 1 | 0 |
| **Total** | | **36** |

**Formula:** worst-case comparisons `= (n−1) + (n−2) + ... + 1 + 0 = n(n−1)/2`. For `n = 9`: `9 × 8 / 2 = 36`.

**As a recursion tree**, this degenerate case is completely **skewed** (every partition peels off exactly one element — the same shape as inserting sorted data into a BST):

```
9 → 8 → 7 → 6 → 5 → 4 → 3 → 2 → 1
```

A single downward chain of height `n`, not a balanced tree — that skew is exactly why this is the *worst* case.

</details>

**30.** Quick sort — balanced comparisons. Given 15 distinct elements, suppose quick sort chooses the exact median at every partition. Partitioning a subarray of size `k` makes `k−1` comparisons. What is the total?

A. 28
B. 32
C. 48
D. 34

<details>
<summary>Answer</summary>

**D — 34.** The median pivot splits every subarray into two **equal** halves (excluding the pivot itself), so the recursion is perfectly balanced:

| Level | Subarray size | Number of calls | Comparisons each (`size−1`) | Level total |
|---|---|---|---|---|
| 0 | 15 | 1 | 14 | 14 |
| 1 | 7 | 2 | 6 | 12 |
| 2 | 3 | 4 | 2 | 8 |
| 3 | 1 | 8 | 0 | 0 |
| **Total** | | | | **34** |

**Formula (recurrence):** `C(n) = (n−1) + 2·C((n−1)/2)`, with `C(0) = C(1) = 0` — solved level by level above.

**As a recursion tree**, since `n = 15 = 2⁴ − 1`, this is a **perfect binary tree** of depth 4 (every internal node's cost = its subtree size minus 1; leaves cost 0):

```
                 15
         /                \
        7                  7
      /    \             /    \
     3      3           3      3
    / \    / \         / \    / \
   1   1  1   1       1   1  1   1
```

Sum of every node's `(size − 1)` cost = `14 + 12 + 8 + 0 = 34`. Compare this to MCQ 29: same `n`-scale reasoning (`size − 1` per partition), but a **balanced** tree of depth `log₂(n)` instead of a **skewed** chain of depth `n` — this is precisely why balanced pivoting gives O(n log n) instead of O(n²).

</details>

## Heap Sort

**31.** Heap — parent and child indices. A zero-based max-heap has 15 elements. For the node at index 4, what are its parent, left child, and right child indices?

A. (2, 8, 9)
B. (1, 8, 9)
C. (1, 9, 10)
D. (2, 9, 10)

<details>
<summary>Answer</summary>

**C — (1, 9, 10).**

| Relation | Formula | Computation | Index |
|---|---|---|---|
| Parent | `⌊(i−1)/2⌋` | `⌊(4−1)/2⌋ = ⌊1.5⌋` | **1** |
| Left child | `2i + 1` | `2(4) + 1` | **9** |
| Right child | `2i + 2` | `2(4) + 2` | **10** |

**As a tree**, a zero-based array heap maps directly onto a complete binary tree level by level:

```
index:          0
             /      \
            1        2
          /   \     /  \
         3     4   5    6
        / \   / \
       7   8 9  10
```

Index 4 sits as the right child of index 1, and branches down to indices 9 and 10 — exactly matching the formulas above.

</details>

**32.** Build heap — count initial sift-down calls. For a zero-based array of 20 elements, bottom-up heap construction starts at the last internal node and calls sift-down once at each internal index. What are the starting index and number of calls, respectively?

A. (10, 10)
B. (9, 10)
C. (9, 9)
D. (10, 11)

<details>
<summary>Answer</summary>

**B — (9, 10).**

| Term | Formula | Computation |
|---|---|---|
| Last internal node index | `⌊n/2⌋ − 1` | `⌊20/2⌋ − 1 = 10 − 1 = 9` |
| Number of sift-down calls | indices `0` through `9`, inclusive | `9 − 0 + 1 = 10` |

**Why this formula:** in a zero-based complete binary tree of `n` nodes, indices `⌊n/2⌋` through `n−1` are **leaves** (no children, so sift-down on them does nothing); only indices `0` through `⌊n/2⌋ − 1` are **internal nodes** that actually need to sift an element down. For `n = 20`: leaves are indices `10..19` (10 leaves), internal nodes are indices `0..9` (10 internal nodes) — so bottom-up heapify starts at index **9** (the last internal node) and makes exactly **10** sift-down calls, walking backward to index 0.

</details>

**33.** Heap sort — first extraction. The max-heap is `[90, 70, 80, 20, 40, 60, 50]`. Swap the root with the last element, reduce the active heap size by one, and sift down. What is the full array, including the sorted suffix?

A. [80, 70, 50, 20, 40, 60, 90]
B. [70, 50, 80, 20, 40, 60, 90]
C. [90, 70, 80, 20, 40, 60, 50]
D. [80, 70, 60, 20, 40, 50, 90]

<details>
<summary>Answer</summary>

**D — `[80, 70, 60, 20, 40, 50, 90]`.**

| Step | Action | Array state |
|---|---|---|
| Start | — | `[90, 70, 80, 20, 40, 60, 50]` |
| Swap root & last | swap index 0 (`90`) with index 6 (`50`) | `[50, 70, 80, 20, 40, 60, 90]` |
| Reduce heap size | active heap = indices 0–5 (size 6); index 6 (`90`) is now the sorted suffix | — |
| Sift-down @ 0 | children: idx 1 (`70`), idx 2 (`80`); larger is `80` at idx 2 → swap | `[80, 70, 50, 20, 40, 60, 90]` |
| Sift-down @ 2 | children: idx 5 (`60`) only (idx 6 is outside the size-6 heap); `60 > 50` → swap | `[80, 70, 60, 20, 40, 50, 90]` |
| Sift-down @ 5 | children would be idx 11, 12 — out of range → stop | `[80, 70, 60, 20, 40, 50, 90]` |

**As a tree**, sift-down walks down one level at a time, always swapping with the larger child when the parent is smaller:

```
        50                  80                  80
       /  \                /  \                /  \
     70    80     →      70    50     →      70    60
    /  \                /  \                /  \
  20   40   60        20   40   60        20   40   50
```

(The root's right branch `90` is excluded after the first swap — it has left the active heap and become the sorted suffix.) Final array: **`[80, 70, 60, 20, 40, 50, 90]`**.

</details>

## Counting, Radix, and Bucket Sort

**34.** Counting sort — count-array length. The smallest key is −4 and the largest is 7. Use key − minimum to map keys to indices. How many count-array slots are required?

A. 11
B. 12
C. 8
D. 7

<details>
<summary>Answer</summary>

**B — 12.**

| Term | Value |
|---|---|
| Min key | −4 |
| Max key | 7 |
| Range (slots needed) | `max − min + 1` |
| = | `7 − (−4) + 1 = 12` |

**Formula:** count-array size `= max − min + 1`; an element with key `k` maps to count-array index `k − min`. Using `k − min` as the index (instead of `k` directly) is exactly what lets the array handle **negative** keys like `−4` without needing negative indices.

</details>

**35.** Counting sort — positions from cumulative counts. Sort `[4, 2, 2, 8, 3, 3, 1]`. Which zero-based indices will the two keys equal to 3 occupy?

A. 2, 3
B. 4, 5
C. 3, 4
D. 5, 6

<details>
<summary>Answer</summary>

**C — 3, 4.**

| Key | Count | Cumulative count |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 2 | 5 |
| 4 | 1 | 6 |
| 8 | 1 | 7 |

**Formula:** a key `k`'s final positions occupy the index range `[cumulative(k) − count(k), cumulative(k) − 1]` (the cumulative count tells you how many elements are `≤ k`, so they must end just before that boundary). For `k = 3`: `cumulative(3) = 5`, `count(3) = 2` → range `= [5 − 2, 5 − 1] = [3, 4]`.

</details>

**36.** Radix sort — one digit pass. Apply the first stable pass of base-10 LSD radix sort to `[170, 45, 75, 90, 802, 24, 2, 66]`. What is the array after sorting by the units digit?

A. [170, 90, 802, 2, 24, 45, 75, 66]
B. [90, 170, 2, 802, 24, 75, 45, 66]
C. [2, 24, 45, 66, 75, 90, 170, 802]
D. [170, 90, 24, 45, 75, 66, 802, 2]

<details>
<summary>Answer</summary>

**A — `[170, 90, 802, 2, 24, 45, 75, 66]`.**

| Original | Units digit |
|---|---|
| 170 | 0 |
| 45 | 5 |
| 75 | 5 |
| 90 | 0 |
| 802 | 2 |
| 24 | 4 |
| 2 | 2 |
| 66 | 6 |

Group **stably** (preserving original left-to-right order within each digit) by ascending units digit: digit 0 → `170, 90`; digit 2 → `802, 2`; digit 4 → `24`; digit 5 → `45, 75`; digit 6 → `66`.

**Formula/principle:** LSD radix sort is a **stable** counting sort applied once per digit, from least significant to most significant. Stability is what makes the technique correct across multiple passes — `170` stays before `90` here (both end in `0`) only because it appeared first in the input, not because of its other digits (which get sorted in later passes). Concatenating the groups gives `[170, 90, 802, 2, 24, 45, 75, 66]`.

</details>

**37.** Bucket sort — count work inside the buckets. Four buckets receive 3, 0, 4, 2 distinct elements, respectively. Each nonempty bucket is sorted by insertion sort and is initially in reverse order. How many key comparisons are made inside the buckets in total?

A. 7
B. 9
C. 12
D. 10

<details>
<summary>Answer</summary>

**D — 10.**

| Bucket size | Comparisons (worst-case insertion sort `= size(size−1)/2`) |
|---|---|
| 3 | 3 |
| 0 | 0 (empty — skipped) |
| 4 | 6 |
| 2 | 1 |
| **Total** | **10** |

**Formula:** a **reverse-sorted** array is insertion sort's worst case — every key must shift past *all* earlier elements, making exactly `size(size−1)/2` comparisons for a bucket of that size (the same `n(n−1)/2` formula as MCQ 29's quicksort worst case, and MCQ 25's selection sort count). Summing the nonempty buckets: `3 + 6 + 1 = 10`.

</details>
