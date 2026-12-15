# Data Structures — MCQ Quiz (Recursion, Stacks, Sorting, Trees)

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

**C — 15 calls.** A recursion tree for naive Fibonacci branches into two child calls at every node where `n ≥ 2`, so counting "total calls" means counting every node in that tree, not just the leaves.

**Formula:** `Calls(n) = 2·F(n+1) − 1`, where `F` is the Fibonacci sequence (this falls out because every non-base-case call spawns exactly two more calls).

| Step | Expression | Value |
|---|---|---|
| Look up `F(6)` | `F(6) = F(5) + F(4) = 5 + 3` | 8 |
| Plug into formula | `2 × F(6) − 1 = 2 × 8 − 1` | 15 |

**Final answer: 15 calls.**

</details>

**2.** What value does `fib(6)` return? Use `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n−1) + F(n−2)`.

A. 5
B. 8
C. 13
D. 25

<details>
<summary>Answer</summary>

**B — 8.** The Fibonacci sequence is defined by a two-term recurrence: every value past the two base cases is just the sum of the two values immediately before it.

**Formula:** `F(n) = F(n−1) + F(n−2)`, with `F(0) = 0`, `F(1) = 1`.

| n | F(n) | How it's built |
|---|---|---|
| 0 | 0 | base case |
| 1 | 1 | base case |
| 2 | 1 | F(1)+F(0) = 1+0 |
| 3 | 2 | F(2)+F(1) = 1+1 |
| 4 | 3 | F(3)+F(2) = 2+1 |
| 5 | 5 | F(4)+F(3) = 3+2 |
| 6 | 8 | F(5)+F(4) = 5+3 |

**Final answer: F(6) = 8.**

</details>

**6.** What is a common Big-O upper bound for naive recursive Fibonacci? Each call to `fib(n)` for `n ≥ 2` computes `fib(n−1)` and `fib(n−2)` without caching.

A. O(log n)
B. O(n)
C. O(n²)
D. O(2ⁿ)

<details>
<summary>Answer</summary>

**D — O(2ⁿ).** Big-O upper bounds for recursion trees are usually found by assuming the worst-case branching factor holds all the way down, even if the real tree ends up a bit smaller — that gives a safe (if loose) bound.

**Reasoning, step by step:**

| Step | Observation |
|---|---|
| 1 | Each call to `fib(n)`, `n ≥ 2`, spawns exactly 2 child calls (`fib(n−1)`, `fib(n−2)`) |
| 2 | The longest possible chain of calls has depth `n` |
| 3 | A binary-branching tree of depth `n` has at most `2ⁿ` nodes |

**Final answer: O(2ⁿ)** is a valid upper bound. The *tight* bound is actually `Θ(1.618ⁿ)` (the golden ratio), because the `n−2` branch reaches its base case sooner than the `n−1` branch, making the real tree slightly smaller than a full binary tree of depth `n`.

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

**C — 15 moves.** Tower of Hanoi's move count follows from its recursive structure: to move `n` disks you must move the top `n−1` disks aside, move the largest disk once, then move those `n−1` disks back on top — giving the recurrence `T(n) = 2·T(n−1) + 1`.

**Formula:** solving that recurrence gives `T(n) = 2ⁿ − 1`.

| n (disks) | 2ⁿ | 2ⁿ − 1 (moves) |
|---|---|---|
| 1 | 2 | 1 |
| 2 | 4 | 3 |
| 3 | 8 | 7 |
| 4 | 16 | **15** |

**Final answer: 15 moves.**

</details>

**4.** What is the maximum number of calls on the stack at the same time when solving Tower of Hanoi for 4 disks? Assume the function stops at `n = 0` and count that base-case call.

A. 4
B. 5
C. 8
D. 15

<details>
<summary>Answer</summary>

**B — 5 calls on the stack.** The maximum call-stack depth equals the number of calls alive *simultaneously* along the longest chain of nested calls — not the total number of calls ever made (which is larger, since each level also makes a second call after the first one returns).

**Algorithm step:** `hanoi(n)` calls `hanoi(n−1)` before anything else, all the way down to base case `hanoi(0)`.

**Formula:** `max stack depth = n + 1` (the n recursive calls `hanoi(n), hanoi(n−1), …, hanoi(1)` plus the base-case call `hanoi(0)`).

| Depth | Active call |
|---|---|
| 1 | `hanoi(4)` |
| 2 | `hanoi(3)` |
| 3 | `hanoi(2)` |
| 4 | `hanoi(1)` |
| 5 | `hanoi(0)` (base case) |

For `n = 4`: `max depth = 4 + 1 = 5`, matching the trace above.

**Final answer: 5 calls** are on the stack at the deepest point (`4 → 3 → 2 → 1 → 0`).

</details>

**7.** What is the time complexity of the standard recursive Tower of Hanoi solution for `n` disks?

A. O(n)
B. O(n log n)
C. O(n²)
D. O(2ⁿ)

<details>
<summary>Answer</summary>

**D — O(2ⁿ).** A recurrence where the problem calls itself **twice** at the next size down (even with only a little extra work) is the hallmark of exponential growth — the same shape of recurrence that produces naive Fibonacci's `O(2ⁿ)` bound (MCQ 6).

**Formula (recurrence):** `T(n) = 2·T(n−1) + 1`, with `T(0) = 0`.

| n | Unrolled | T(n) |
|---|---|---|
| 0 | base case | 0 |
| 1 | `2·T(0)+1 = 2(0)+1` | 1 |
| 2 | `2·T(1)+1 = 2(1)+1` | 3 |
| 3 | `2·T(2)+1 = 2(3)+1` | 7 |

Solving the recurrence in closed form gives `T(n) = 2ⁿ − 1`, matching this pattern.

**Final answer: O(2ⁿ)** — specifically, exactly `2ⁿ − 1` moves.

</details>

**8.** If the number of disks increases from `n` to `n + 1`, how does the Tower of Hanoi move count change?

A. It increases by 1
B. It doubles
C. It doubles and increases by 1
D. It squares

<details>
<summary>Answer</summary>

**C — It doubles and increases by 1.** This follows directly from Tower of Hanoi's recurrence (MCQ 7): solving for `n` disks requires solving the `n−1`-disk subproblem **twice** (move it off, then move it back), plus one extra move for the largest disk.

**Formula:** `T(n) = 2·T(n−1) + 1`.

| Step | Expression | Value |
|---|---|---|
| Moves for 3 disks | `T(3) = 2³ − 1` | 7 |
| Apply recurrence for 4 disks | `T(4) = 2·T(3) + 1 = 2(7) + 1` | 15 |

**Final answer: the count doubles and adds 1** — going from 7 moves (3 disks) to 15 moves (4 disks).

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

**B — 6 calls.** A simple linear recursion like `factorial(n) = n × factorial(n−1)` makes exactly one recursive call per level, so the total number of calls equals the number of distinct values of `n` visited down to and including the base case.

**Formula:** total calls `= n + 1` (one call for each of `n, n−1, ..., 1, 0`).

| Call # | n |
|---|---|
| 1 | 5 |
| 2 | 4 |
| 3 | 3 |
| 4 | 2 |
| 5 | 1 |
| 6 | 0 (base case) |

**Final answer: 6 calls** total (`5 + 1`).

</details>

**9.** What is the time complexity of computing `n!` recursively? Assume each multiplication takes constant time.

A. O(log n)
B. O(n)
C. O(2ⁿ)
D. O(n!)

<details>
<summary>Answer</summary>

**B — O(n).** Recursive `factorial(n)` makes exactly one call per integer from `n` down to `0` (see MCQ 5's call-count trace), and each call does a single constant-time multiplication before returning.

**Formula:** total work `=` `n + 1` calls, each O(1) → `T(n) = O(n)`.

**Final answer: O(n)** — linear in `n`, since there's one call (and one multiplication) per integer from `n` down to `0`.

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

**B — 30, 40, 20.** A stack is LIFO (Last-In, First-Out): every `pop()` removes whichever element was pushed most recently, regardless of how long other elements have sat underneath it.

**Algorithm step:** on `push(x)`, place `x` on top; on `pop()`, remove and return the top element.

| Operation | Stack after (bottom → top) | Returned |
|---|---|---|
| push(10) | [10] | — |
| push(20) | [10, 20] | — |
| push(30) | [10, 20, 30] | — |
| pop() | [10, 20] | **30** |
| push(40) | [10, 20, 40] | — |
| pop() | [10, 20] | **40** |
| pop() | [10] | **20** |

**Final answer: the three popped values, in order, are 30, 40, 20.**

</details>

**11.** What is the peek value? An empty stack executes `push(10)`, `push(20)`, `push(30)`, `pop()`, `push(40)`, `pop()`, `pop()`. What does `peek()` return after the final `pop()`?

A. 10
B. 20
C. 30
D. 40

<details>
<summary>Answer</summary>

**A — 10.** `peek()` (sometimes called `top()`) returns the current top element **without removing it** — it just reports what the next `pop()` would return.

Reusing the trace from MCQ 10: after all seven operations (`push 10, push 20, push 30, pop, push 40, pop, pop`), the stack holds only `[10]`.

**Final answer: `peek()` returns 10** — the sole remaining element.

</details>

**12.** Array top index. A stack starts empty. It executes four successful pushes, two pops, and one push. What is the final value of `top`?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** In an array-based stack, `top` is just an index: it starts at `-1` (meaning "empty"), increments by 1 on every successful `push`, and decrements by 1 on every successful `pop`.

**Formula:** `top_final = -1 + (number of pushes) − (number of pops)`.

| Operation sequence | top |
|---|---|
| Start (empty) | −1 |
| 4 pushes | −1 + 4 = 3 |
| 2 pops | 3 − 2 = 1 |
| 1 more push | 1 + 1 = 2 |

**Final answer: top = 2** (holding 3 elements total).

</details>

**13.** Overflow and underflow. An empty array stack has capacity 3. Execute four pushes followed by four pops. A failed operation leaves the stack unchanged. How many overflows and underflows occur?

A. 0, 0
B. 1, 0
C. 0, 1
D. 1, 1

<details>
<summary>Answer</summary>

**D — 1, 1.** An **overflow** happens when `push` is attempted on an already-full stack; an **underflow** happens when `pop` is attempted on an already-empty stack. Both are failed operations that leave the stack unchanged.

**Algorithm trace** (capacity 3, starting empty):

| Operation | Stack before | Result |
|---|---|---|
| push(a) | [] | pushed → [a] |
| push(b) | [a] | pushed → [a,b] |
| push(c) | [a,b] | pushed → [a,b,c] (now full) |
| push(d) | [a,b,c] | **overflow** — stack unchanged |
| pop() | [a,b,c] | returns c → [a,b] |
| pop() | [a,b] | returns b → [a] |
| pop() | [a] | returns a → [] (now empty) |
| pop() | [] | **underflow** — stack unchanged |

**Final answer: 1 overflow, 1 underflow.**

</details>

**14.** Stack permutation. Input values 1, 2, 3 must be pushed in that order, but you may pop between pushes. Which output is impossible?

A. 2, 1, 3
B. 2, 3, 1
C. 3, 1, 2
D. 3, 2, 1

<details>
<summary>Answer</summary>

**C — 3, 1, 2 is impossible.** A sequence is a valid **stack permutation** of the input if it can be reproduced using only two moves at each step: push the next input value, or pop the stack's current top. Because the stack is LIFO, whatever is pushed later and not yet popped always sits on top of — and must come out before — whatever was pushed earlier.

**Algorithm (simulate greedily):** push inputs one at a time; whenever the stack's top equals the next required output, pop it.

| Target output | Action | Stack after |
|---|---|---|
| 3 | push 1, push 2, push 3, then pop → outputs 3 | [1, 2] |
| 1 (next needed) | top is 2, not 1 — and all inputs are already pushed, so there's no way to reach 1 before popping 2 | stuck |

Since `2` sits on top of `1` and no more inputs remain to push, `1` can never be popped before `2`.

**Final answer: option C, `3, 1, 2`, is impossible.** (The other three options are all valid stack permutations of `1, 2, 3`.)

</details>

**15.** Find the final top. An empty stack performs 12 successful pushes and 5 successful pops. What is the final top index?

A. 5
B. 6
C. 7
D. 8

<details>
<summary>Answer</summary>

**B — 6.** Just like MCQ 12, an array-based stack's `top` index tracks `(number of pushes) − (number of pops)`, offset by the starting value `-1`.

**Formula:** `top_final = -1 + pushes − pops`.

| Step | Computation | top |
|---|---|---|
| Start | — | −1 |
| After 12 pushes | −1 + 12 | 11 |
| After 5 pops | 11 − 5 | **6** |

**Final answer: top = 6.**

</details>

**16.** Find the number of unused slots. An array stack has capacity 12 and `top = 7`. How many more elements can be pushed without overflow?

A. 3
B. 4
C. 5
D. 7

<details>
<summary>Answer</summary>

**B — 4.** The number of elements currently stored in an array-based stack is always `top + 1` (since `top` is a 0-based index of the highest occupied slot), and the remaining free capacity is what's left after subtracting that count.

**Formula:** `free slots = capacity − (top + 1)`.

| Term | Computation | Value |
|---|---|---|
| Elements held | `top + 1 = 7 + 1` | 8 |
| Free slots | `capacity − elements = 12 − 8` | **4** |

**Final answer: 4 more elements** can be pushed before overflow.

</details>

**17.** Count overflow and underflow. An empty stack of capacity 4 attempts 7 pushes followed by 6 pops. How many overflows and underflows occur, respectively?

A. 2, 3
B. 3, 2
C. 3, 3
D. 4, 2

<details>
<summary>Answer</summary>

**B — 3, 2.** With capacity 4, only the first 4 pushes can succeed before the stack is full; any push attempted after that fails as an **overflow**. Symmetrically, only as many pops can succeed as there are elements present; any pop attempted once the stack is empty fails as an **underflow**.

| Attempt # | Operation | Result |
|---|---|---|
| 1–4 | push | succeed — stack now full (4/4) |
| 5, 6, 7 | push | **overflow** ×3 — stack already full |
| 1–4 (of the pops) | pop | succeed — stack now empty (0/4) |
| 5, 6 (of the pops) | pop | **underflow** ×2 — stack already empty |

**Final answer: 3 overflows, 2 underflows.**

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

**B — 3.** Checking balanced brackets with a stack means **pushing** every opening bracket and **popping** on its matching close; the stack's size at any moment equals how many brackets are currently "open." The maximum depth is simply the highest that size ever reaches.

**Algorithm step:** push on `{`, `[`, `(`; pop on `}`, `]`, `)`.

| Character | `{` | `[` | `(` | `)` | `(` | `)` | `]` | `(` | `[` | `]` | `)` | `}` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Stack depth | 1 | 2 | **3** | 2 | **3** | 2 | 1 | 2 | **3** | 2 | 1 | 0 |

**Final answer: the maximum stack depth is 3**, first reached at `{[(`.

</details>

**19.** First bracket error. For `([)]{}`, at which 1-based position does the stack-based checker first detect a mismatch?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — position 3.** A stack-based bracket checker pushes every opening bracket, and on every closing bracket it compares that closer against whatever is currently on **top** of the stack — not against any other bracket in the string. A mismatch is reported the instant that comparison fails.

| Position | Character | Action | Stack after |
|---|---|---|---|
| 1 | `(` | push | `(` |
| 2 | `[` | push | `([` |
| 3 | `)` | closing — compare against top `[`; `)` should match `(`, not `[` | **mismatch detected here** |

**Final answer: the mismatch is detected at position 3** — the checker never even reaches position 4 (`]`).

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

**B — 9.** Postfix (Reverse Polish) evaluation uses a stack: push every operand, and whenever an operator is seen, pop its two most recent operands, apply the operator, and push the result back.

**Algorithm step:** for operator `op`, pop `b` then `a`, compute `a op b`, push the result.

| Token | Action | Stack after |
|---|---|---|
| 8 | push | [8] |
| 2 | push | [8, 2] |
| 3 | push | [8, 2, 3] |
| `^` | pop 3, pop 2 → `2^3 = 8`, push | [8, 8] |
| `/` | pop 8, pop 8 → `8/8 = 1`, push | [1] |
| 4 | push | [1, 4] |
| 2 | push | [1, 4, 2] |
| `*` | pop 2, pop 4 → `4*2 = 8`, push | [1, 8] |
| `+` | pop 8, pop 1 → `1+8 = 9`, push | [9] |

**Final answer: result = 9.**

</details>

**21.** Infix to postfix. Convert `(8 + 2) * (9 - 3) / 5` to postfix.

A. 8 2 + 9 3 - * 5 /
B. 8 2 + 9 3 - 5 / *
C. 8 2 9 3 - * + 5 /
D. 8 2 + 9 3 - 5 * /

<details>
<summary>Answer</summary>

**A — `8 2 + 9 3 - * 5 /`.** Converting infix to postfix with the shunting-yard algorithm uses an **operator stack**: operands go straight to output; an operator is pushed only after popping off any stack-top operators of **equal or higher** precedence (for left-associative operators); `(` always pushes, and `)` pops everything back to the matching `(`, discarding both parentheses.

| Token | Action | Output so far | Operator stack |
|---|---|---|---|
| `(` | push | | `(` |
| `8` | output | `8` | `(` |
| `+` | push (top is `(`) | `8` | `( +` |
| `2` | output | `8 2` | `( +` |
| `)` | pop to output until `(`; discard both parens | `8 2 +` | |
| `*` | push (stack empty) | `8 2 +` | `*` |
| `(` | push | `8 2 +` | `* (` |
| `9` | output | `8 2 + 9` | `* (` |
| `-` | push (top is `(`) | `8 2 + 9` | `* ( -` |
| `3` | output | `8 2 + 9 3` | `* ( -` |
| `)` | pop to output until `(`; discard both parens | `8 2 + 9 3 -` | `*` |
| `/` | equal precedence to top `*` (left-assoc) → pop `*` to output, then push `/` | `8 2 + 9 3 - *` | `/` |
| `5` | output | `8 2 + 9 3 - * 5` | `/` |
| end | pop remaining stack to output | `8 2 + 9 3 - * 5 /` | |

**Final answer: `8 2 + 9 3 - * 5 /`.**

</details>

## Sorting

**22.** Bubble sort — first pass. Starting with `[7, 3, 5, 2, 6]`, what is the array after one complete left-to-right pass?

A. [3, 5, 2, 6, 7]
B. [2, 3, 5, 6, 7]
C. [3, 5, 2, 7, 6]
D. [3, 2, 5, 6, 7]

<details>
<summary>Answer</summary>

**A — `[3, 5, 2, 6, 7]`.** Bubble sort repeatedly compares each **adjacent pair** left to right and swaps them if they're out of order — one full left-to-right sweep is called a "pass."

**Algorithm step:** for each adjacent pair `(arr[i], arr[i+1])`, swap if `arr[i] > arr[i+1]`.

| Comparison | Pair checked | Swap? | Array after |
|---|---|---|---|
| 1 | (7, 3) | yes | [3, 7, 5, 2, 6] |
| 2 | (7, 5) | yes | [3, 5, 7, 2, 6] |
| 3 | (7, 2) | yes | [3, 5, 2, 7, 6] |
| 4 | (7, 6) | yes | [3, 5, 2, 6, 7] |

**Final answer: `[3, 5, 2, 6, 7]`.** The largest value, `7`, "bubbles" all the way to the end in a single pass — but the rest of the array isn't fully sorted yet (that takes further passes).

</details>

**23.** Bubble sort — total swaps. How many swaps does standard bubble sort perform on `[4, 1, 3, 2]`?

A. 3
B. 5
C. 4
D. 6

<details>
<summary>Answer</summary>

**C — 4.** Bubble sort performs one left-to-right pass of adjacent swaps at a time, and keeps making passes until a full pass produces zero swaps (the array is then sorted).

**Algorithm step:** repeat passes of adjacent compare-and-swap until no swap occurs in a pass.

| Pass | Trace | Swaps this pass | Array after pass |
|---|---|---|---|
| 1 | swap(4,1) → swap(4,3) → swap(4,2) | 3 | [1, 3, 2, 4] |
| 2 | no swap(1,3) → swap(3,2) | 1 | [1, 2, 3, 4] |
| 3 | no swap(1,2), no swap(2,3), no swap(3,4) | 0 | [1, 2, 3, 4] (sorted — stop) |

**Final answer: 4 total swaps** (`3 + 1 + 0`).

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

## Binary Trees & BST Fundamentals

**38.** Maximum nodes by height. A binary tree's height is the number of edges on the longest root-to-leaf path (a single node has height 0). What is the **maximum** number of nodes possible in a binary tree of height 3?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**C — 15.** A binary tree is "full" at every level when it holds the maximum possible nodes: level 0 has `2⁰ = 1` node, level 1 has `2¹ = 2`, ..., level h has `2ʰ` nodes.

**Formula:** maximum nodes for height `h` = `2⁰ + 2¹ + ... + 2ʰ = 2^(h+1) − 1`. For `h = 3`: `2⁴ − 1 = 16 − 1 = 15`.

</details>

**39.** Minimum nodes by height. Using the same height definition, what is the **minimum** number of nodes possible in a binary tree of height 6?

A. 6
B. 7
C. 12
D. 64

<details>
<summary>Answer</summary>

**B — 7.** The minimum case is a completely **skewed** tree (every node has exactly one child), so each level adds exactly one node.

**Formula:** minimum nodes for height `h` = `h + 1` (one node per level, from level 0 to level h). For `h = 6`: `6 + 1 = 7`.

</details>

**40.** Full binary tree — leaf count. In a **full** binary tree (every node has either 0 or 2 children), there are 15 internal nodes (nodes with 2 children). How many leaf nodes does the tree have?

A. 14
B. 15
C. 16
D. 30

<details>
<summary>Answer</summary>

**C — 16.** A **full** binary tree only allows nodes with 0 or 2 children — there's no way to add a node without either starting a brand-new 2-child split or extending an existing leaf into an internal node with two fresh leaf children.

**Formula:** `L = I + 1`, where `L` = leaf count and `I` = internal (2-child) node count.

**Why (by induction):** start from a single node (`I=0, L=1`, so `L=I+1` holds). Each time a leaf is split into an internal node with 2 new leaf children, `I` increases by 1, and `L` changes by `−1` (the split leaf disappears) `+2` (its two new children appear) `= +1` net. So `L = I + 1` is preserved at every step.

| I (internal nodes) | L = I + 1 |
|---|---|
| 15 | **16** |

**Final answer: 16 leaf nodes.**

</details>

**41.** Counting distinct shapes. How many **structurally distinct** binary trees can be formed with 5 nodes (unlabeled, counting only shape)?

A. 32
B. 42
C. 120
D. 16

<details>
<summary>Answer</summary>

**B — 42.**

**Formula:** the number of distinct binary tree shapes with `n` nodes is the `n`-th **Catalan number**: `Cₙ = (2n)! / ((n+1)! · n!)`. The sequence is `C₀=1, C₁=1, C₂=2, C₃=5, C₄=14, C₅=42, ...`. For `n = 5`: `C₅ = 42`.

</details>

## Tree Traversals

All three traversal questions below use this binary tree:

```
        1
      /   \
     2     3
    / \   / \
   4   5 6   7
```

**42.** What is the **preorder** traversal (root, left, right) of the tree above?

A. 1, 2, 4, 5, 3, 6, 7
B. 4, 2, 5, 1, 6, 3, 7
C. 4, 5, 2, 6, 7, 3, 1
D. 1, 2, 3, 4, 5, 6, 7

<details>
<summary>Answer</summary>

**A — 1, 2, 4, 5, 3, 6, 7.** Preorder traversal visits a node **before** either of its subtrees — the order you'd naturally print nodes while walking "root, then down-and-left first."

**Algorithm step:** `preorder(node) = visit(node) → preorder(left) → preorder(right)`.

| Call | Visits |
|---|---|
| `preorder(1)` | visit `1`, then recurse left, then right |
| `preorder(2)` (left subtree of 1) | `2, 4, 5` |
| `preorder(3)` (right subtree of 1) | `3, 6, 7` |

**Final answer: 1, 2, 4, 5, 3, 6, 7.** (Option B is this tree's inorder, option C its postorder, option D its level-order.)

</details>

**43.** What is the **postorder** traversal (left, right, root) of the same tree?

A. 1, 2, 4, 5, 3, 6, 7
B. 4, 5, 2, 6, 7, 3, 1
C. 4, 2, 5, 1, 6, 3, 7
D. 1, 2, 3, 4, 5, 6, 7

<details>
<summary>Answer</summary>

**B — 4, 5, 2, 6, 7, 3, 1.** Postorder traversal visits a node **after** both of its subtrees — the root is always the very last thing printed, which is why postorder is the natural traversal for tasks like "delete a tree" or "evaluate an expression tree" (children must be fully processed before their parent).

**Algorithm step:** `postorder(node) = postorder(left) → postorder(right) → visit(node)`.

| Call | Visits |
|---|---|
| `postorder(2)` (left subtree of 1) | `4, 5, 2` |
| `postorder(3)` (right subtree of 1) | `6, 7, 3` |
| visit root | `1` |

**Final answer: 4, 5, 2, 6, 7, 3, 1.**

</details>

**44.** Tree construction. A binary tree has **inorder** traversal `D B E A F C G` and **preorder** traversal `A B D E C F G`. What is its **postorder** traversal?

A. D E B F G C A
B. D B E F C G A
C. B D E C F G A
D. A B D E C F G

<details>
<summary>Answer</summary>

**A — D E B F G C A.**

**How to solve (standard technique):** the first element of preorder is always the root. Find that root in inorder — everything to its left is the left subtree's inorder, everything to its right is the right subtree's inorder. Recurse.

- Root = `A` (first of preorder). In inorder `D B E | A | F C G`, left subtree inorder = `D B E`, right subtree inorder = `F C G`.
- Left subtree (3 nodes) takes the next 3 preorder elements: `B D E`. Right subtree takes the rest: `C F G`.
- Recurse on left: inorder `D B E`, preorder `B D E` → root `B`, left inorder `D`, right inorder `E` → `B` has left child `D`, right child `E`.
- Recurse on right: inorder `F C G`, preorder `C F G` → root `C`, left inorder `F`, right inorder `G` → `C` has left child `F`, right child `G`.

Reconstructed tree:

```
          A
        /   \
       B     C
      / \   / \
     D   E F   G
```

Postorder (left, right, root) = left subtree's postorder (`D, E, B`) + right subtree's postorder (`F, G, C`) + root (`A`) = **`D E B F G C A`**.

</details>

**45.** Concept check. For a **Binary Search Tree**, which traversal visits the nodes in strictly ascending (sorted) order?

A. Preorder
B. Inorder
C. Postorder
D. Level-order

<details>
<summary>Answer</summary>

**B — Inorder.** This is the single most-tested BST fact in exams: because a BST keeps every left subtree `<` the node `<` every right subtree, visiting left → node → right (inorder) always produces keys in increasing order. This property is the basis of "validate a BST" and "find the k-th smallest element" problems.

</details>

## BST Operations (Insertion, Deletion, Search)

**46.** Insertion order versus preorder. Keys `50, 30, 70, 20, 40, 60, 80` are inserted **in that order** into an empty BST (no rebalancing). What is the **preorder** traversal of the resulting tree?

A. 20, 30, 40, 50, 60, 70, 80
B. 50, 30, 20, 40, 70, 60, 80
C. 50, 70, 30, 80, 60, 40, 20
D. 20, 40, 30, 60, 80, 70, 50

<details>
<summary>Answer</summary>

**B — 50, 30, 20, 40, 70, 60, 80.** Tracing each insertion (go left if smaller, right if bigger) builds:

```
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
```

**Key insight:** when keys are inserted one by one into an initially empty BST with **no rotations**, the preorder traversal of the final tree always **reproduces the exact insertion order** — because preorder visits each node (in the order it was created as a root of its subtree) before its children, which is exactly the order nodes were inserted. (Option A is the inorder/sorted order; it would be the answer only if the question asked for inorder.)

</details>

**47.** Deletion with two children. Using the same BST from the previous question, delete the root `50` (which has two children) using the **inorder-successor** method (replace it with the smallest key in its right subtree). What value becomes the new root?

A. 40
B. 60
C. 70
D. 80

<details>
<summary>Answer</summary>

**B — 60.** The inorder successor of `50` is the **leftmost (smallest) node in its right subtree**. The right subtree is rooted at `70`, with left child `60` — so `60` is the smallest value there (it has no further left child). `60` is copied up to replace `50` at the root, and the original `60` leaf is then removed from its old position:

```
          60
        /    \
      30      70
     /  \        \
   20   40        80
```

(Deleting via the **inorder predecessor** instead — the largest key in the left subtree, here `40` — is equally valid and would make `40` the new root; the question specifies the successor method to pin down a single answer.)

</details>

**48.** Worst-case search. What is the worst-case time complexity of searching for a key in a BST with `n` nodes?

A. O(1)
B. O(log n), always
C. O(n), in the worst case
D. O(n log n)

<details>
<summary>Answer</summary>

**C — O(n).** A BST's search cost is proportional to its **height**, not directly to `n`. If keys are inserted in sorted order (or any order that produces a completely **skewed** tree, degenerating into a linked list), the height becomes `n − 1`, making search O(n) in the worst case. O(log n) only holds when the tree stays **balanced** — which plain BST insertion does **not** guarantee (that guarantee is exactly what AVL/Red-Black trees add).

</details>

## AVL Trees (Balanced BST)

**49.** Rotation identification. Insert `10, 20, 30` (in that order) into an empty **AVL tree**. Which rotation is needed immediately after inserting `30`, and what is the new root?

A. Single Right Rotation; root = 10
B. Single Left Rotation; root = 20
C. Left-Right Rotation; root = 20
D. Right-Left Rotation; root = 30

<details>
<summary>Answer</summary>

**B — Single Left Rotation; root = 20.** After inserting `10` then `20`, the tree `10 → right child 20` is still balanced (balance factor `−1`, allowed). Inserting `30` as the right child of `20` creates an imbalance at node `10`: its balance factor becomes `−2` (empty left subtree vs. right subtree of height 1). Since the new node was inserted into the **right subtree of the right child** ("RR case"), the fix is a single **left rotation** at `10`, promoting `20` to the root:

```
  10                    20
    \                  /  \
     20      →       10    30
       \
        30
```

</details>

**50.** Balance factor range. In an AVL tree, the balance factor of a node is defined as `height(left subtree) − height(right subtree)`. For the tree to remain valid (AVL-balanced), what values must every node's balance factor be restricted to?

A. 0 only
B. −1, 0, or +1
C. −2 to +2
D. Any integer, as long as it's the same at every node

<details>
<summary>Answer</summary>

**B — −1, 0, or +1.** This is the **definition** of AVL balance: as soon as an insertion or deletion pushes any node's balance factor to `−2` or `+2`, a rotation (single or double) must be applied to restore it to the `{−1, 0, +1}` range. This guarantees height stays `O(log n)`.

</details>

**51.** Minimum nodes in an AVL tree. The minimum number of nodes in an AVL tree of height `h` follows the recurrence `N(h) = N(h−1) + N(h−2) + 1`, with `N(0) = 1` and `N(−1) = 0`. What is the minimum number of nodes in an AVL tree of height 3?

A. 7
B. 8
C. 12
D. 15

<details>
<summary>Answer</summary>

**A — 7.**

| h | N(h) | Computation |
|---|---|---|
| −1 | 0 | (given) |
| 0 | 1 | (given) |
| 1 | 2 | N(0) + N(−1) + 1 = 1 + 0 + 1 |
| 2 | 4 | N(1) + N(0) + 1 = 2 + 1 + 1 |
| 3 | 7 | N(2) + N(1) + 1 = 4 + 2 + 1 |

This recurrence is structurally the **Fibonacci recurrence shifted by a constant** — it's exactly what makes an AVL tree's worst-case height provably `O(log n)` (specifically, about `1.44 log₂(n)`), unlike a plain BST which can degrade to `O(n)`.

</details>

## Red-Black Trees

**52.** Which of the following is **NOT** a valid property of a Red-Black tree?

A. Every node is colored either red or black
B. The root is always black
C. A red node can have a red child
D. Every path from a node to its descendant NULL leaves contains the same number of black nodes

<details>
<summary>Answer</summary>

**C — "A red node can have a red child" is false.** The actual Red-Black property is the opposite: **a red node's children must both be black** (equivalently, no two red nodes can appear consecutively on any path — "no red-red violation"). This property, combined with (D) ("black-height" is uniform on every path), is what bounds the tree's height to at most `2·log₂(n+1)`.

</details>

**53.** Height bound. A Red-Black tree has `n = 15` nodes. Using the standard bound `height ≤ 2·log₂(n + 1)`, what is the maximum possible height?

A. 4
B. 6
C. 8
D. 15

<details>
<summary>Answer</summary>

**C — 8.** `log₂(n + 1) = log₂(16) = 4`. So `height ≤ 2 × 4 = 8`. This bound comes directly from the Red-Black properties: the **shortest** root-to-leaf path has at least half the black nodes of the **longest** one (since no path can have two reds in a row), which caps the height at roughly double the minimum (`log₂(n+1)`) possible height.

</details>

## Heaps (Min-Heap / Max-Heap / Build-Heap)

**54.** Valid heap check. Which of the following level-order (0-indexed) arrays represents a valid **max-heap**?

A. [50, 30, 40, 10, 20, 35, 25]
B. [50, 40, 30, 10, 20, 25, 35]
C. [30, 50, 40, 10, 20, 35, 25]
D. [50, 30, 40, 45, 20, 35, 25]

<details>
<summary>Answer</summary>

**A — `[50, 30, 40, 10, 20, 35, 25]`.** Check every parent `i` against its children at `2i+1` and `2i+2`:

| Array | Violation |
|---|---|
| A | idx0=50≥30,40; idx1=30≥10,20; idx2=40≥35,25 — **all pass, valid** |
| B | idx2=30, but child idx6=35 > 30 — **violation** |
| C | idx0=30, but child idx1=50 > 30 (root isn't the max) — **violation** |
| D | idx1=30, but child idx3=45 > 30 — **violation** |

A max-heap requires **every** parent to be `≥` both of its children, at every level — one failing pair anywhere invalidates the whole structure.

</details>

**55.** Build-heap complexity. Building a binary heap from an unsorted array of `n` elements, using **bottom-up** heapify (sift-down starting from the last internal node up to the root), takes:

A. O(n log n) — same as n calls to sift-down, each costing O(log n)
B. O(n) — most nodes are near the bottom and need very few sift-down swaps
C. O(log n) — independent of n
D. O(n²) — every node is compared against every other node

<details>
<summary>Answer</summary>

**B — O(n).** This is a classic exam "trick": naively multiplying "n calls" by "O(log n) per call" overestimates the cost, because most nodes live near the **bottom** of the tree and have a very short distance left to sift down. Precisely: `n/2` nodes (the leaves) do **zero** work, `n/4` nodes sift down at most 1 level, `n/8` at most 2 levels, and so on. Summing `Σ (n / 2^(k+1)) × k` over all levels converges to `O(n)`, **not** `O(n log n)`.

</details>

## Tries (Prefix Trees)

**56.** In a trie (prefix tree) storing a set of strings over a fixed alphabet, what is the time complexity to search for a string of length `L`, **regardless** of how many strings `n` are stored in the trie?

A. O(1)
B. O(L)
C. O(log n), where n = number of stored strings
D. O(n · L)

<details>
<summary>Answer</summary>

**B — O(L).** A trie search walks down exactly `L` edges (one per character of the search string), following child pointers directly indexed by character — it never needs to compare against other stored strings. This is the key advantage tries have over a hash set or sorted array for prefix-based operations (autocomplete, spell-check): lookup cost depends only on the **query length**, not on how many strings (`n`) are stored.

</details>

## Segment Trees & Fenwick Trees (BIT)

**57.** For an array of `n` elements, a segment tree built for range-sum queries supports both range-query and point-update operations in what time complexity, and what array size is typically allocated for its array-based representation?

A. O(n) per operation; size n
B. O(log n) per operation; size about 4n
C. O(√n) per operation; size 2n
D. O(n log n) per operation; size n²

<details>
<summary>Answer</summary>

**B — O(log n) per operation; size about 4n.** Both a range-sum **query** and a single-element **update** only need to touch the `O(log n)` nodes on the path(s) from the root down to the relevant leaf/leaves, since the tree has height `O(log n)`. The array-based representation commonly over-allocates `4n` slots (rather than the tight `2n` that applies only when `n` is an exact power of 2) so index arithmetic (`2i`, `2i+1`) never runs out of bounds for arbitrary `n`. A **Fenwick tree (Binary Indexed Tree)** achieves the same `O(log n)` update/query bounds for prefix sums with just `n+1` array slots — more memory-efficient, at the cost of being usable only for operations (like sum) that have an inverse.

</details>

## Asymptotic Notation & Growth Rates

**58.** Which of the following correctly lists these functions in **increasing** order of asymptotic growth rate?

A. log n < n < n log n < n² < 2ⁿ
B. n < log n < n log n < 2ⁿ < n²
C. log n < n log n < n < n² < 2ⁿ
D. 2ⁿ < n² < n log n < n < log n

<details>
<summary>Answer</summary>

**A — `log n < n < n log n < n² < 2ⁿ`.** This is the standard growth-rate hierarchy every complexity question assumes:

| Rank | Growth | Example algorithm |
|---|---|---|
| 1 (slowest) | `log n` | Binary search |
| 2 | `n` | Linear scan |
| 3 | `n log n` | Merge sort, quick sort (average) |
| 4 | `n²` | Bubble/selection/insertion sort |
| 5 (fastest-growing) | `2ⁿ` | Naive recursive Fibonacci, subset enumeration |

Each option D is exactly this list reversed (decreasing), and B and C scramble the middle terms — a common distractor pattern.

</details>

**59.** Which of the following correctly defines `f(n) = Θ(g(n))`?

A. There exist positive constants `c` and `n₀` such that `f(n) ≤ c·g(n)` for all `n ≥ n₀`
B. There exist positive constants `c₁, c₂, n₀` such that `c₁·g(n) ≤ f(n) ≤ c₂·g(n)` for all `n ≥ n₀`
C. There exists a positive constant `c` such that `f(n) ≥ c·g(n)` for all `n ≥ n₀`
D. `f(n) = g(n)` for all `n`

<details>
<summary>Answer</summary>

**B.** This is the formal definition of **Big-Theta** (a *tight* bound — `f(n)` is sandwiched between a lower and an upper multiple of `g(n)`). Option A is the definition of **Big-O** (upper bound only); option C is the definition of **Big-Omega** (lower bound only); option D is far too strict (exact equality, not asymptotic). Remembering `Θ = O ∩ Ω` (both bounds must hold) is the fastest way to answer this style of question.

</details>

**60.** What is the tight asymptotic bound for `f(n) = 3n² + 50n log n + 1000`?

A. O(n)
B. O(n log n)
C. O(n²)
D. O(n³)

<details>
<summary>Answer</summary>

**C — O(n²).** When adding terms of different growth rates, only the **dominant** (fastest-growing) term survives asymptotically — constants and lower-order terms are dropped. Here `n²` grows faster than `n log n`, which grows faster than the constant `1000`, so `f(n) = Θ(n²)`.

</details>

**61.** If an algorithm's running time is `T(n) = 5n³ + 2ⁿ`, what is its tight asymptotic bound?

A. Θ(n³)
B. Θ(2ⁿ)
C. Θ(n³ + 2ⁿ)
D. Θ(n³ · 2ⁿ)

<details>
<summary>Answer</summary>

**B — Θ(2ⁿ).** Exponential functions **always** eventually outgrow any polynomial, no matter the polynomial's degree or coefficient. So the `2ⁿ` term dominates `5n³` for large `n`, and the tight bound keeps only that dominant term: `Θ(2ⁿ)`. (Option C keeps both terms, which is technically a valid but non-tight/non-simplified bound — exams expect the simplified dominant-term answer.)

</details>

**62.** What are the best-case and worst-case time complexities of **linear search** on an unsorted array of `n` elements, respectively?

A. O(1) best, O(n) worst
B. O(n) best, O(n) worst
C. O(1) best, O(log n) worst
D. O(log n) best, O(n) worst

<details>
<summary>Answer</summary>

**A — O(1) best, O(n) worst.** Best case: the target is the very **first** element checked → found in one comparison, O(1). Worst case: the target is the **last** element, or not present at all → every one of the `n` elements must be checked, O(n). (There is no way to do better than O(n) worst case without first sorting the array or using an auxiliary structure like a hash set.)

</details>

**63.** For sufficiently large `n`, which grows faster: `n¹⁰⁰` (a fixed-degree polynomial) or `2ⁿ` (exponential)?

A. `n¹⁰⁰` always grows faster, since the exponent 100 is so large
B. `2ⁿ` eventually overtakes `n¹⁰⁰`, for sufficiently large `n`
C. They grow at exactly the same asymptotic rate
D. It depends on the base of the logarithm used

<details>
<summary>Answer</summary>

**B — `2ⁿ` eventually overtakes `n¹⁰⁰`.** This is a frequently-tested conceptual trap: **any** exponential function `cⁿ` (for `c > 1`) eventually exceeds **any** polynomial function `n^k`, no matter how large the fixed exponent `k` is — it just takes a (possibly astronomically) large `n` for the crossover to happen. Asymptotic analysis cares only about behavior as `n → ∞`, not about which function is larger for small/practical `n`.

</details>

## Loop Complexity Analysis

**64.** What is the time complexity of the following loop?

```
i = 1
while i < n:
    i = i * 2
```

A. O(n)
B. O(log n)
C. O(n log n)
D. O(√n)

<details>
<summary>Answer</summary>

**B — O(log n).** Since `i` **doubles** every iteration (`1, 2, 4, 8, 16, ...`), it takes exactly `⌈log₂ n⌉` iterations to reach or exceed `n`. Any loop where the control variable is **multiplied or divided** by a constant factor each iteration (rather than incremented/decremented) runs in O(log n) — this is the same reasoning behind binary search's complexity.

</details>

**65.** What is the time complexity of the following nested loop?

```
for i in range(n):
    for j in range(i):
        print(i, j)
```

A. O(n)
B. O(n log n)
C. O(n²)
D. O(2ⁿ)

<details>
<summary>Answer</summary>

**C — O(n²).** The inner loop's bound depends on the outer loop's variable `i`, so the total number of `print` calls is `0 + 1 + 2 + ... + (n−1) = n(n−1)/2`.

**Formula:** `n(n−1)/2 = O(n²)` — dropping the `/2` constant and the lower-order `−n/2` term leaves the dominant `n²` behavior. This "triangular" loop-bound pattern (inner loop depends on outer index) is one of the most common complexity-analysis questions.

</details>

**66.** What is the time complexity of three independent nested loops, each running from `0` to `n−1`?

```
for i in range(n):
    for j in range(n):
        for k in range(n):
            ...
```

A. O(n)
B. O(n²)
C. O(n³)
D. O(3n)

<details>
<summary>Answer</summary>

**C — O(n³).** Each loop runs `n` times **independently** of the others (unlike MCQ 65, where the inner bound depended on the outer index), so the total number of iterations of the innermost statement is `n × n × n = n³`. In general, `k` independent nested loops each running `n` times give O(nᵏ).

</details>

**67.** What is the time complexity of the following loop, where `k` is a fixed constant (does not grow with `n`)?

```
i = 0
while i < n:
    i = i + k
```

A. O(n)
B. O(log n)
C. O(n/k), which is a fundamentally different (smaller) complexity class than O(n)
D. O(k)

<details>
<summary>Answer</summary>

**A — O(n).** The loop runs `n/k` times. Since `k` is a **constant** (independent of `n`), `n/k` is just `n` scaled by a constant factor — and Big-O notation **drops constant factors**. So `O(n/k) = O(n)` for any fixed `k`; it is *not* a smaller complexity class (option C is a common misconception — only dividing by a quantity that itself **grows with `n`**, like `i = i + i` or `i = i * 2`, changes the complexity class, as in MCQ 64).

</details>

**68.** A dynamic array starts with capacity 1 and **doubles** its capacity (copying all existing elements) whenever it becomes full. What is the **amortized** time complexity of a single `push_back`, over a sequence of `n` insertions?

A. O(n)
B. O(log n)
C. O(1)
D. O(n²)

<details>
<summary>Answer</summary>

**C — O(1) amortized.** Individual resizes are expensive (O(k) to copy k elements), but they happen **rarely** — only at insertion counts `1, 2, 4, 8, ..., n` (geometric spacing).

| Resize at insertion # | Elements copied |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 4 | 4 |
| 8 | 8 |
| ... | ... |
| n/2 | n/2 |
| **Total copying cost** | `1+2+4+...+n/2 ≈ n` |

Total cost for `n` insertions = `n` (the appends themselves) + `≈ n` (all resize copies, a geometric series summing to about `2n`) = **O(n) total**, so the **average (amortized) cost per insertion** is `O(n)/n = O(1)`. This is the standard justification for why Python's `list.append()` and Java's `ArrayList.add()` are documented as O(1) amortized, not O(n).

</details>

**69.** What is the space complexity (due to the call stack) of computing `factorial(n)` using simple recursion, with no tail-call optimization?

A. O(1)
B. O(log n)
C. O(n)
D. O(n²)

<details>
<summary>Answer</summary>

**C — O(n).** Each recursive call `factorial(n) → factorial(n−1) → ... → factorial(0)` adds one more stack frame **before** any of them returns, so at the deepest point there are `n + 1` frames alive simultaneously. An **iterative** version of the same function uses only O(1) auxiliary space (a single loop variable and accumulator) — recursion trades extra space for simpler code whenever it isn't optimized into a loop by the compiler/interpreter.

</details>

## Recursive Complexity — Master Theorem

The Master theorem solves recurrences of the form `T(n) = a·T(n/b) + f(n)` by comparing `f(n)` to `n^(log_b a)`:

| Case | Condition | Result |
|---|---|---|
| 1 | `f(n) = O(n^(log_b a − ε))` for some `ε > 0` | `T(n) = Θ(n^log_b a)` |
| 2 | `f(n) = Θ(n^log_b a)` | `T(n) = Θ(n^log_b a · log n)` |
| 3 | `f(n) = Ω(n^(log_b a + ε))` for some `ε > 0`, plus a regularity condition | `T(n) = Θ(f(n))` |

**70.** Using the Master theorem, what is the time complexity of `T(n) = 2T(n/2) + n`?

A. Θ(n)
B. Θ(n log n)
C. Θ(n²)
D. Θ(log n)

<details>
<summary>Answer</summary>

**B — Θ(n log n).** Here `a = 2`, `b = 2`, so `n^log_b a = n^log₂2 = n¹ = n`. Since `f(n) = n = Θ(n^log_b a)`, this is **Case 2**, giving `T(n) = Θ(n¹ · log n) = Θ(n log n)`. This is exactly **merge sort's** recurrence: split into 2 halves (`a=2, b=2`), then do O(n) work to merge (`f(n)=n`).

</details>

**71.** What is the time complexity of `T(n) = 4T(n/2) + n`?

A. Θ(n)
B. Θ(n log n)
C. Θ(n²)
D. Θ(n³)

<details>
<summary>Answer</summary>

**C — Θ(n²).** Here `a = 4`, `b = 2`, so `n^log_b a = n^log₂4 = n²`. Since `f(n) = n` grows **polynomially slower** than `n²` (i.e., `f(n) = O(n^(2−ε))` for `ε=1`), this is **Case 1**, giving `T(n) = Θ(n^log_b a) = Θ(n²)` — the `f(n) = n` work term is asymptotically irrelevant; the recursive branching dominates.

</details>

**72.** What is the time complexity of `T(n) = T(n/2) + 1`?

A. Θ(1)
B. Θ(log n)
C. Θ(n)
D. Θ(n log n)

<details>
<summary>Answer</summary>

**B — Θ(log n).** Here `a = 1`, `b = 2`, so `n^log_b a = n^log₂1 = n⁰ = 1`. Since `f(n) = 1 = Θ(n^log_b a)`, this is **Case 2**, giving `T(n) = Θ(n⁰ · log n) = Θ(log n)`. This is exactly **binary search's** recurrence: halve the search space (`a=1, b=2`), doing O(1) work per call (`f(n)=1`) to compare and decide which half to recurse into.

</details>

**73.** Which Master theorem case applies when `f(n)` grows polynomially **faster** than `n^log_b a` (i.e., `f(n) = Ω(n^(log_b a + ε))` for some `ε > 0`), and the regularity condition holds?

A. Case 1: `T(n) = Θ(n^log_b a)`
B. Case 2: `T(n) = Θ(n^log_b a · log n)`
C. Case 3: `T(n) = Θ(f(n))`
D. The Master theorem cannot be applied

<details>
<summary>Answer</summary>

**C — Case 3: `T(n) = Θ(f(n))`.** When the "combine" work `f(n)` at each level **dominates** the cost of the recursive subcalls, the total running time is governed entirely by that top-level work, so `T(n) = Θ(f(n))` — the recursive calls contribute only a lower-order amount by comparison. (The "regularity condition," `a·f(n/b) ≤ c·f(n)` for some `c<1`, is a technical requirement that rules out pathological `f(n)` for which this intuition breaks down — rarely tested in detail, but its name is sometimes asked.)

</details>

## Best / Average / Worst Case & Space Complexity

**74.** What is the **best-case** time complexity of standard insertion sort, when run on an array that is **already sorted**?

A. O(1)
B. O(n)
C. O(n log n)
D. O(n²)

<details>
<summary>Answer</summary>

**B — O(n).** On an already-sorted array, every key needs exactly **one** comparison against its immediate predecessor (which is never greater), so no shifting ever happens — just `n − 1` comparisons total, giving O(n). This is why insertion sort is called **adaptive**: its running time improves automatically on nearly-sorted input, unlike selection sort, which always makes O(n²) comparisons regardless of input order (see MCQ 25).

</details>

**75.** Which has the better (lower) **auxiliary space** complexity: an iterative loop-based `factorial(n)`, or a recursive one (with no tail-call optimization)?

A. Iterative: O(1); Recursive: O(n), due to the call stack
B. Both are O(1)
C. Both are O(n)
D. Iterative: O(n); Recursive: O(1)

<details>
<summary>Answer</summary>

**A — Iterative: O(1); Recursive: O(n).** An iterative version keeps just one loop variable and one running product — constant extra space, regardless of `n`. A recursive version (see MCQ 69) builds up `n` stack frames before any multiplication happens, costing O(n) extra space. Both have the **same time complexity** (O(n)) — this question is specifically about the **space** trade-off recursion introduces.

</details>

## Linked List Fundamentals (Singly / Doubly / Circular)

**76.** What is the worst-case time complexity of accessing an arbitrary element (by index) in a singly linked list of `n` nodes?

A. O(1), same as an array
B. O(log n)
C. O(n), since there is no random access — you must traverse from the head
D. O(n²)

<details>
<summary>Answer</summary>

**C — O(n).** Unlike an array, a linked list has no direct indexing: reaching the `k`-th node requires following `next` pointers one at a time, starting from the head. In the worst case (`k` near the end), this costs O(n) — the single biggest practical trade-off a linked list makes against arrays (see MCQ 92).

</details>

**77.** In a **doubly** linked list, each node additionally stores a pointer to:

A. The head node only
B. The previous node, in addition to the next node
C. A random other node (skip-list style)
D. The tail node only

<details>
<summary>Answer</summary>

**B — The previous node.** This extra `prev` pointer is what lets a doubly linked list be traversed in **both directions** and lets a node be deleted in O(1) given only a reference to it (no need to search for its predecessor, unlike in a singly linked list) — at the cost of one extra pointer's worth of memory per node.

</details>

**78.** In a **circular** singly linked list, what does the `next` pointer of the LAST node point to?

A. NULL, same as a regular (non-circular) singly linked list
B. The head (first) node
C. Itself
D. The second-to-last node

<details>
<summary>Answer</summary>

**B — The head node.** This is exactly what makes it "circular": there is no NULL terminator, so traversal can loop back to the start indefinitely — useful for things like round-robin CPU scheduling or a circular playlist, where processing needs to continuously cycle back to the first element.

</details>

**79.** Which type of linked list lets you reach the head node again starting a traversal from **any** node, without ever hitting NULL?

A. Singly linked list (non-circular)
B. Doubly linked list (non-circular)
C. Circular linked list (singly or doubly)
D. None of these

<details>
<summary>Answer</summary>

**C — Circular linked list.** Because the last node's `next` wraps back to the head (and, in a circular doubly linked list, the head's `prev` wraps back to the tail), repeatedly following `next` from **any** starting node eventually cycles back through the whole list and returns to that same node — there's no NULL to stop at.

</details>

## Insertion, Deletion & Traversal

**80.** You already hold a reference to node `p` in a singly linked list. What is the time complexity to insert a new node immediately **after** `p`?

A. O(1)
B. O(n)
C. O(log n)
D. O(n²)

<details>
<summary>Answer</summary>

**A — O(1).** Since you already have `p`, inserting after it needs only: `new_node.next = p.next`, then `p.next = new_node` — two pointer assignments, no traversal required. This is precisely why linked lists are preferred over arrays when insertions happen at a known, already-referenced position (see MCQ 91).

</details>

**81.** You are given only a reference to node `p` in a singly linked list (NOT a reference to its previous node), and `p` is not the last node. How can you still effectively "delete" `p` in O(1) time?

A. Traverse from the head to find the previous node first — this is unavoidable, no shortcut exists
B. Copy the data from `p.next` into `p`, then delete the node `p.next` instead (bypassing it) — this makes `p` effectively hold the next node's value
C. Set `p = NULL` directly
D. This is never possible in a singly linked list

<details>
<summary>Answer</summary>

**B — Copy `p.next`'s data into `p`, then delete `p.next`.** This classic trick works because you don't actually need to remove the literal node `p` — you just need the **value** at position `p` to disappear from the sequence. Overwriting `p`'s data with its successor's data, then unlinking the (now-duplicate) successor node, achieves exactly that in O(1), with no traversal. (It fails only if `p` is the **last** node, since there's no `p.next` to copy from — in that case, O(n) traversal from the head is genuinely unavoidable.)

</details>

**82.** What is the time complexity to insert a new node at the **head** of a singly linked list?

A. O(1)
B. O(n)
C. O(log n)
D. Depends on the list's current length

<details>
<summary>Answer</summary>

**A — O(1).** `new_node.next = head`, then `head = new_node` — two constant-time pointer updates, regardless of how many nodes already exist. This is another classic linked-list advantage over a plain array, where inserting at the front requires shifting every existing element (O(n)).

</details>

**83.** What is the time complexity to insert a new node at the **tail** of a singly linked list that does **NOT** maintain a separate `tail` pointer?

A. O(1)
B. O(n), because you must traverse the entire list to find the last node
C. O(log n)
D. O(n²)

<details>
<summary>Answer</summary>

**B — O(n).** Without a cached `tail` reference, the only way to find the last node is to walk `next` pointers all the way from the head until you hit NULL — an O(n) traversal. **This is exactly why most practical linked-list implementations maintain a separate `tail` pointer**, updated on every insertion/deletion: doing so brings tail-insertion back down to O(1), at the minor cost of keeping that extra pointer in sync.

</details>

## Linked List Reversal

**84.** What is the time and space complexity of **iteratively** reversing a singly linked list of `n` nodes (using three pointers: `prev`, `curr`, `next`)?

A. O(n) time, O(1) space
B. O(n) time, O(n) space
C. O(n²) time, O(1) space
D. O(log n) time, O(1) space

<details>
<summary>Answer</summary>

**A — O(n) time, O(1) space.** Each node is visited exactly once to flip its `next` pointer (O(n) time), and only three pointer variables are used throughout, regardless of list length (O(1) auxiliary space) — no extra array, stack, or recursion is needed.

</details>

**85.** What is the space complexity of reversing a singly linked list **recursively** (not iteratively)?

A. O(1)
B. O(n), due to the recursive call stack
C. O(log n)
D. O(n²)

<details>
<summary>Answer</summary>

**B — O(n).** Just like recursive `factorial` (MCQ 69), a recursive reversal makes one call per node before any of them returns, building up `n` stack frames at the deepest point. This is a direct, frequently-tested trade-off: recursive reversal is arguably more elegant to write, but the iterative version (MCQ 84) is strictly better on space.

</details>

**86.** The singly linked list `1 → 2 → 3 → 4 → 5 → NULL` is reversed iteratively using the standard `prev`/`curr`/`next` algorithm. What is the resulting list?

A. 5 → 4 → 3 → 2 → 1 → NULL
B. 1 → 2 → 3 → 4 → 5 → NULL (unchanged)
C. 5 → 3 → 1 → 2 → 4 → NULL
D. NULL (the list is destroyed)

<details>
<summary>Answer</summary>

**A — `5 → 4 → 3 → 2 → 1 → NULL`.**

| Step | `curr` (before) | Action | Reversed portion so far |
|---|---|---|---|
| 1 | 1 | save `next=2`; `1.next = prev(NULL)`; `prev=1`; `curr=2` | `1 → NULL` |
| 2 | 2 | save `next=3`; `2.next = prev(1)`; `prev=2`; `curr=3` | `2 → 1 → NULL` |
| 3 | 3 | save `next=4`; `3.next = prev(2)`; `prev=3`; `curr=4` | `3 → 2 → 1 → NULL` |
| 4 | 4 | save `next=5`; `4.next = prev(3)`; `prev=4`; `curr=5` | `4 → 3 → 2 → 1 → NULL` |
| 5 | 5 | save `next=NULL`; `5.next = prev(4)`; `prev=5`; `curr=NULL` → loop ends | `5 → 4 → 3 → 2 → 1 → NULL` |

The loop exits once `curr` becomes `NULL`; `prev` (now `5`) is returned as the new head.

</details>

## Fast & Slow Pointer Technique

**87.** In Floyd's cycle detection algorithm ("tortoise and hare"), the slow pointer moves 1 step and the fast pointer moves 2 steps per iteration, both starting at the head. If the list **contains a cycle**, what is guaranteed?

A. The fast pointer will reach NULL before the slow pointer
B. The fast and slow pointers will eventually meet at some node inside the cycle
C. The two pointers will never meet, which is how you confirm a cycle exists
D. The slow pointer will always reach the cycle's start node first

<details>
<summary>Answer</summary>

**B — They will eventually meet inside the cycle.** Once both pointers have entered the cycle, the fast pointer gains on the slow pointer by 1 net step every iteration (relative speed difference). Since the cycle has finite length, this gap must eventually hit exactly `0 mod cycle_length` — guaranteeing a meeting. (If there's **no** cycle, the fast pointer instead reaches NULL first, which is how the algorithm reports "no cycle.")

</details>

**88.** What is the standard technique to find the **middle** node of a singly linked list in a single pass, without first counting the list's length?

A. Use two pointers, both starting at the head, moving at the same speed
B. Use a slow pointer (1 step) and a fast pointer (2 steps); when the fast pointer reaches the end, the slow pointer is at the middle
C. Reverse the list first, then take its new head
D. Push every node onto a stack, then access the middle by index

<details>
<summary>Answer</summary>

**B — Slow/fast pointers, 1 step vs. 2 steps.** By the time the fast pointer (moving twice as fast) reaches the end of the list, the slow pointer has covered exactly half the distance — landing it on the middle node, in a **single pass** and O(1) extra space. (Option D also works, but needs O(n) extra space for the stack — strictly worse than the two-pointer technique.)

</details>

**89.** What is the time and space complexity of Floyd's cycle detection algorithm on a linked list with `n` nodes?

A. O(n) time, O(n) space
B. O(n) time, O(1) space
C. O(n²) time, O(1) space
D. O(log n) time, O(1) space

<details>
<summary>Answer</summary>

**B — O(n) time, O(1) space.** The meeting (if a cycle exists) happens within at most one full traversal of the list/cycle, giving O(n) time, while only two pointer variables are used — O(1) space. This is the key advantage Floyd's algorithm has over the "obvious" alternative of storing every visited node in a hash set (which also works, in O(n) time, but costs O(n) **extra space**).

</details>

**90.** A linked list has a cycle. Slow and fast pointers (1 step vs. 2 steps per iteration) meet at some node inside the cycle. How do you then find the **exact starting node** of the cycle?

A. It's impossible to find the exact start node without extra memory
B. Reset one pointer to the head; keep the other at the meeting point. Move both pointers 1 step at a time — they will meet exactly at the cycle's start node
C. The meeting point found in phase one IS always the start of the cycle
D. Count the total number of nodes visited so far and divide by two

<details>
<summary>Answer</summary>

**B — Reset one pointer to the head, then advance both one step at a time.** This is Floyd's algorithm's well-known **second phase**. If the non-cycle prefix has length `k` and the meeting point is `m` steps into the cycle (of length `C`), the math works out (from the distances traveled by slow and fast before meeting) that walking `k` more steps from **both** the head and the meeting point lands on the **same node** — which must be the cycle's start. This "reset-and-walk-together" trick is one of the most frequently asked linked-list interview follow-ups.

</details>

## Linked List vs. Array Trade-offs

**91.** Which operation is generally **faster** in a linked list compared to a dynamic array, assuming you already hold a direct reference to the relevant position?

A. Random access by index
B. Insertion or deletion at an arbitrary, already-known position
C. Cache-friendly sequential traversal
D. Binary search

<details>
<summary>Answer</summary>

**B — Insertion/deletion at a known position.** A linked list does this in O(1) (just re-link a couple of pointers — see MCQ 80), while an array must **shift** every subsequent element to keep things contiguous, costing O(n). The other three options (A, C, D) are all areas where **arrays** win instead, due to contiguous memory and true random access.

</details>

**92.** Which of the following is a key **disadvantage** of a linked list compared to an array?

A. O(n) insertion at the head
B. No random access — accessing the k-th element takes O(n) time instead of O(1)
C. A fixed size that cannot grow once created
D. It cannot be traversed in order

<details>
<summary>Answer</summary>

**B — No random access.** This is the single biggest linked-list weakness (directly reinforcing MCQ 76): every indexed access requires an O(n) pointer-chasing traversal from the head, whereas an array computes any index's memory address directly in O(1). (Option A is false — head insertion is linked lists' O(1) strength, not a weakness; option C describes a static array's limitation, not a linked list's; option D is simply false.)

</details>

**93.** In terms of memory usage, why does a linked list typically use **more** memory per element than an array storing the same data type?

A. Linked lists use dynamic memory allocation, which is inherently slower
B. Each linked list node stores one or more extra pointers (`next`, and `prev` for a doubly linked list) alongside the data, while an array stores only the raw data, packed contiguously
C. Arrays are always cached by the CPU, while linked lists never are
D. Linked lists require sorting the data first before storage

<details>
<summary>Answer</summary>

**B — Extra pointer overhead per node.** A singly linked list node needs `data + 1 pointer`; a doubly linked list node needs `data + 2 pointers` — all on top of the actual payload. An array, by contrast, is a contiguous block holding **only** the raw data, with no per-element bookkeeping. This overhead also hurts **cache locality**: array elements sit next to each other in memory (fast sequential access), while linked-list nodes can be scattered anywhere on the heap (frequent cache misses during traversal).

</details>

## Hashing

**94.** Division method. Using the hash function `h(k) = k mod m` with table size `m = 7`, at which index does key `k = 45` hash?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** The **division method** is the simplest hash function: it maps a key to a table slot using the remainder after dividing by the table size, spreading keys across all `m` available slots.

**Formula:** `h(k) = k mod m`.

| Step | Computation | Result |
|---|---|---|
| Largest multiple of 7 ≤ 45 | `7 × 6` | 42 |
| Remainder | `45 − 42` | **3** |

**Final answer: h(45) = 3.**

</details>

**95.** Collision detection. Using `h(k) = k mod 7`, do keys `18` and `32` collide, and if so, at which index?

A. No collision; 18 → 4, 32 → 3
B. Yes, collision at index 4
C. Yes, collision at index 3
D. No collision; both map to indices beyond the table size

<details>
<summary>Answer</summary>

**B — Yes, collision at index 4.**

| Key | Computation | Index |
|---|---|---|
| 18 | `18 mod 7 = 18 − 14` | 4 |
| 32 | `32 mod 7 = 32 − 28` | 4 |

Both keys map to the **same** index — a collision is inevitable here by the **pigeonhole principle**: whenever two keys are congruent mod `m` (differ by a multiple of `m`; here `32 − 18 = 14 = 2×7`), they always hash to the same slot under the division method.

</details>

**96.** Linear probing trace. Insert keys `10, 17, 24, 31` (in that order) into a hash table of size `m = 7` using `h(k) = k mod 7`, resolving collisions with **linear probing**. At which index does `31` finally get placed?

A. 3
B. 4
C. 5
D. 6

<details>
<summary>Answer</summary>

**D — 6.**

| Key | `h(k) = k mod 7` | Probe sequence | Final slot |
|---|---|---|---|
| 10 | 3 | slot 3 is empty | **3** |
| 17 | 3 | slot 3 full → try 4 (empty) | **4** |
| 24 | 3 | slot 3 full → 4 full → try 5 (empty) | **5** |
| 31 | 3 | slot 3 full → 4 full → 5 full → try 6 (empty) | **6** |

All four keys are congruent mod 7 (`10, 17, 24, 31` each differ by exactly `7`), so they collide **every single time** and linear probing pushes them into consecutive slots `3, 4, 5, 6` — a textbook illustration of **primary clustering**.

</details>

**97.** Compared to linear probing, quadratic probing primarily helps reduce which problem?

A. Secondary clustering, which it eliminates entirely
B. Primary clustering (long runs of consecutive filled slots)
C. Load factor growth
D. Hash function computation time

<details>
<summary>Answer</summary>

**B — Primary clustering.** Linear probing's fixed `+1, +2, +3, ...` step means once a run of filled slots forms, it only keeps growing (every key landing anywhere in that run must probe through the whole thing). Quadratic probing's `+1, +4, +9, +16, ...` jumps spread keys out faster, breaking up long runs — but it can still suffer **secondary clustering** (keys that collide on their *first* probe share the *same* probe sequence from then on), which only **double hashing** (MCQ 98) effectively eliminates.

</details>

**98.** Double hashing. Using `h₁(k) = k mod 7` and `h₂(k) = 5 − (k mod 5)`, what is the probe **step size** for key `k = 23`?

A. 1
B. 2
C. 3
D. 5

<details>
<summary>Answer</summary>

**B — 2.** `h₂(23) = 5 − (23 mod 5) = 5 − 3 = 2`. In double hashing, the probe sequence is `idx_i = (h₁(k) + i·h₂(k)) mod m` for `i = 0, 1, 2, ...` — so this key's probe sequence advances by `2` slots each time it collides, rather than linear probing's fixed `+1` or quadratic probing's `+1, +4, +9, ...`. (The common choice `h₂(k) = R − (k mod R)`, with `R` a prime smaller than `m`, guarantees `h₂(k)` is never `0` — a zero step size would make the probe sequence loop on the same slot forever.)

</details>

**99.** Load factor / rehashing. A hash table has `m = 10` slots and rehashes whenever its load factor would exceed `0.7`. After how many successful insertions does it **first** trigger a rehash?

A. 7
B. 8
C. 10
D. 14

<details>
<summary>Answer</summary>

**B — 8.** Rehashing triggers at the smallest `n` such that `n/m > 0.7`, i.e., `n > 0.7 × 10 = 7`. So `n = 7` keeps load factor at exactly `0.7` (not yet over the threshold), and it's the **8th** insertion (`n = 8`, load factor `0.8 > 0.7`) that first crosses it.

**Formula:** trigger point `n = ⌊L × m⌋ + 1`, where `L` = max load factor. Here: `⌊0.7 × 10⌋ + 1 = 7 + 1 = 8`.

</details>

**100.** Which of the following operations is generally **NOT** well-suited to a plain hash table (i.e., doesn't benefit from its O(1) average-time hashing)?

A. Checking set membership
B. Key-value lookups (dictionaries/maps)
C. Maintaining elements in sorted order while supporting fast insertion
D. Frequency counting

<details>
<summary>Answer</summary>

**C — Maintaining sorted order.** A hash table deliberately scatters keys across buckets based on their hash value, with **no relationship** to their actual ordering — so it cannot efficiently answer "what's the smallest/next key?" or produce elements in sorted order. That job belongs to an ordered structure instead, such as a **balanced BST** (AVL/Red-Black) or a sorted array/skip list. Options A, B, and D are precisely the classic hashing use cases covered in `question_answer.md` FAQ 35.3 (sets, maps, frequency counting) — all genuinely O(1) average-case with a hash table.

</details>

## Arrays & Strings

**101.** What is the key difference between a **static** array and a **dynamic** array?

A. A static array can resize at runtime; a dynamic array cannot
B. A static array has a fixed size determined at creation time; a dynamic array can grow at runtime, typically by reallocating a larger block and copying elements over
C. Static arrays use linked nodes; dynamic arrays use contiguous memory
D. There is no real difference — the terms are interchangeable

<details>
<summary>Answer</summary>

**B.** A static array (e.g., a plain C array, or Java's `int[]`) is allocated once at a fixed size and cannot grow. A dynamic array (e.g., Python's `list`, Java's `ArrayList`, C++'s `vector`) starts with some capacity and, once full, allocates a **new, larger** block (commonly double the size) and copies all existing elements over — which is exactly the resizing behavior analyzed in the amortized-doubling question earlier in this file (Complexity Analysis, MCQ 68): O(n) for an individual resize, but O(1) **amortized** per insertion overall.

</details>

**102.** Inserting a new element at the **beginning** of an array containing `n` elements requires shifting how many existing elements, in the worst case?

A. 0
B. 1
C. n (every existing element shifts right by one position)
D. log n

<details>
<summary>Answer</summary>

**C — n.** To make room at index `0`, every one of the `n` existing elements must move one slot to the right (to avoid overwriting data), making head-insertion O(n) in an array — in sharp contrast to a linked list, where head-insertion is O(1) (see the Linked Lists section, MCQ 82). Insertion/deletion at the **end** of an array, by contrast, needs no shifting at all (O(1), ignoring occasional resize cost).

</details>

**103.** What is the best achievable **worst-case** time complexity for searching a specific value in a **sorted** array?

A. O(1)
B. O(log n), via binary search
C. O(n)
D. O(n log n)

<details>
<summary>Answer</summary>

**B — O(log n).** Sorting unlocks **binary search**: each comparison eliminates half of the remaining candidates, so the search space shrinks geometrically, giving `O(log n)` worst-case comparisons. (Without sorting, the best you can guarantee is `O(n)` linear search — see the Complexity Analysis section, MCQ 62 — sorting the array first, if it's reused for many searches, is often worth that one-time `O(n log n)` cost.)

</details>

**104.** Address calculation (row-major order). A 2D array `A[0..9][0..19]` (10 rows, 20 columns) is stored in **row-major** order, each element takes 4 bytes, and the base address is `1000`. What is the address of `A[3][5]`?

A. 1240
B. 1260
C. 1280
D. 1220

<details>
<summary>Answer</summary>

**B — 1260.**

**Formula (row-major, 0-indexed):** `Address(A[i][j]) = Base + (i × num_cols + j) × element_size`.

| Term | Value |
|---|---|
| `i × num_cols` | `3 × 20 = 60` |
| `+ j` | `60 + 5 = 65` |
| `× element_size` | `65 × 4 = 260` |
| `+ Base` | `1000 + 260 = 1260` |

In row-major order, all of row `i`'s elements are stored contiguously before row `i+1` begins — so you first "skip past" `i` complete rows (`i × num_cols` elements), then move `j` more elements within the target row, before converting that element offset into a byte offset.

</details>

**105.** In languages where strings are **immutable** (e.g., Python, Java), what actually happens when you execute `s = s + "x"`?

A. The original string object is modified in place, in memory
B. A completely new string object is created (holding the concatenated value), and the variable `s` is simply rebound to point to it
C. This operation is disallowed and raises an error
D. Only the last character of the existing string is modified in place

<details>
<summary>Answer</summary>

**B.** "Immutable" means the string object itself, once created, can **never** be changed — every operation that looks like it "modifies" a string (concatenation, replacement, case conversion, etc.) actually builds a **brand-new** string object and leaves the original untouched. The variable `s` is just a reference/pointer, which gets reassigned to point at this new object. This is also why repeatedly concatenating strings in a loop (`s = s + x` many times) is inefficient — each iteration allocates an entirely new string, copying all prior characters again.

</details>

**106.** What is the time and space complexity of reversing a string of length `n` **in place**, using the two-pointer technique (swap characters from both ends, moving inward)?

A. O(n) time, O(1) extra space
B. O(n) time, O(n) extra space
C. O(n²) time, O(1) space
D. O(log n) time, O(1) space

<details>
<summary>Answer</summary>

**A — O(n) time, O(1) extra space.** Two pointers start at opposite ends and swap characters while moving toward the center, meeting after exactly `n/2` swaps (O(n) time), using only the two pointer variables as extra memory (O(1) space) — no auxiliary array or buffer needed. (In a language with truly **immutable** strings, like Python, you'd first need to convert the string into a mutable sequence such as a character list — but the algorithm's own time/space complexity remains the same.)

</details>

**107.** What is the worst-case time complexity of the **naive (brute-force)** substring search algorithm, searching for a pattern of length `m` within a text of length `n`?

A. O(n)
B. O(m)
C. O(n × m)
D. O(n + m)

<details>
<summary>Answer</summary>

**C — O(n × m).** The naive algorithm tries each of the `n − m + 1` possible starting positions in the text, and at each one, compares up to `m` characters before confirming a match or mismatch — giving `O(n × m)` in the worst case (e.g., searching for `"aaaa...ab"` inside a text of all `a`'s, where nearly every position requires a long partial comparison before failing). Option D, `O(n + m)`, is instead the complexity of the much faster **KMP (Knuth-Morris-Pratt)** algorithm, which uses a precomputed "failure function" to avoid re-examining characters it has already matched.

</details>

## Graphs

**108.** Representations. For a graph with `V` vertices and `E` edges, what is the space complexity of an **adjacency matrix** versus an **adjacency list**, respectively?

A. O(V + E) matrix; O(V²) list
B. O(V²) matrix; O(V + E) list
C. O(V²) for both
D. O(V + E) for both

<details>
<summary>Answer</summary>

**B — O(V²) matrix; O(V + E) list.** An adjacency matrix always allocates a full `V × V` grid, regardless of how many edges actually exist, while an adjacency list only stores an entry for each vertex plus one (or two, for undirected) entries per actual edge. The difference is dramatic for **sparse** graphs:

| Example: V = 1000, E = 2000 | Adjacency matrix | Adjacency list |
|---|---|---|
| Cells/entries stored | `1000² = 1,000,000` | `V + 2E = 1000 + 4000 = 5000` |

Matrices only become competitive for **dense** graphs (E close to `V²`), which is why adjacency lists are the default choice for most real-world (typically sparse) graphs.

</details>

**109.** Directed vs. undirected density. For a **simple** graph (no self-loops, no multi-edges) with `V` vertices, what is the maximum possible number of edges in the **undirected** case, versus the **directed** case?

A. `V(V−1)/2` undirected; `V(V−1)` directed
B. `V²` for both
C. `V(V−1)` undirected; `V(V−1)/2` directed
D. `V − 1` for both (tree only)

<details>
<summary>Answer</summary>

**A — `V(V−1)/2` undirected; `V(V−1)` directed.** An undirected edge between `u` and `v` is a single unordered pair `{u,v}`, so the maximum is "choose 2 vertices from V," `C(V,2) = V(V−1)/2`. A directed graph instead allows **both** `(u→v)` and `(v→u)` as distinct edges, doubling the count to `V(V−1)`. (Option D describes a **tree**'s edge count, `V−1` — the *minimum* needed to keep an undirected graph connected, not a maximum.)

</details>

**110.** Traversals. Consider the undirected graph with edges `{1-2, 1-3, 2-4, 3-4, 4-5}`. Starting from vertex `1` and always visiting the smallest-numbered unvisited neighbor first, what are the **BFS** and **DFS** traversal orders, respectively?

A. BFS: 1, 2, 3, 4, 5 — DFS: 1, 2, 4, 3, 5
B. BFS: 1, 2, 4, 3, 5 — DFS: 1, 2, 3, 4, 5
C. BFS: 1, 3, 2, 4, 5 — DFS: 1, 2, 3, 4, 5
D. BFS: 1, 2, 3, 4, 5 — DFS: 1, 2, 3, 4, 5

<details>
<summary>Answer</summary>

**A.** Adjacency lists (ascending order): `1:[2,3]`, `2:[1,4]`, `3:[1,4]`, `4:[2,3,5]`, `5:[4]`.

**BFS (queue, level by level):**

| Step | Dequeue & visit | Enqueue (unvisited neighbors) | Queue after |
|---|---|---|---|
| 1 | 1 | 2, 3 | [2, 3] |
| 2 | 2 | 4 | [3, 4] |
| 3 | 3 | (4 already queued) | [4] |
| 4 | 4 | 5 | [5] |
| 5 | 5 | — | [] |

BFS order: **1, 2, 3, 4, 5** (visits everything at distance 1 from `1` before anything at distance 2).

**DFS (recursive, dives into the smallest unvisited neighbor first):** from `1` → `2` (smallest neighbor) → from `2`, `1` is visited, so go to `4` → from `4`, `2` is visited, so go to `3` (next smallest unvisited) → from `3`, both neighbors (`1`, `4`) are visited, **backtrack** to `4` → from `4`, visit the remaining neighbor `5`.

DFS order: **1, 2, 4, 3, 5** (plunges as deep as possible before backtracking — notice `3` is reached much later than in BFS, via `4` rather than directly from `1`).

</details>

**111.** Shortest path. Which statement correctly contrasts **Dijkstra's** and **Bellman-Ford's** algorithms for single-source shortest paths?

A. Dijkstra works correctly with negative edge weights; Bellman-Ford does not
B. Dijkstra runs in O((V+E) log V) with a min-heap but gives incorrect results if any edge weight is negative; Bellman-Ford runs in O(V × E) but correctly handles negative edges and can also detect negative-weight cycles
C. Both algorithms have identical time complexity and handle negative weights equally well
D. Bellman-Ford only works on undirected graphs; Dijkstra only works on directed graphs

<details>
<summary>Answer</summary>

**B.** Dijkstra is a **greedy** algorithm: once it pops a vertex from the priority queue, it permanently finalizes that vertex's distance, assuming no shorter path can appear later. A **negative** edge discovered afterward could still shorten that "finalized" distance, breaking correctness — so Dijkstra requires all edge weights to be non-negative. Bellman-Ford instead **relaxes every edge, `V−1` times** (guaranteed sufficient for any shortest path, which has at most `V−1` edges), costing `O(V × E)` but correctly handling negative weights — and a cheap extra (`V`-th) round of relaxation that still manages to shorten a distance reveals a **negative-weight cycle**.

</details>

**112.** Minimum Spanning Tree. Kruskal's algorithm processes edges in ascending order of weight. How does it decide whether to include an edge connecting vertices `u` and `v`?

A. It always includes the edge, then removes any cycles afterward
B. It includes the edge only if `u` and `v` currently belong to **different** components — checked (and then merged) via a Union-Find structure; including an edge between vertices already in the same component would create a cycle
C. It includes the edge only if it's the very first edge considered
D. It checks whether `u` and `v` are adjacent in the original input graph

<details>
<summary>Answer</summary>

**B.** Kruskal's greedily takes the cheapest remaining edge and asks **Union-Find**: "are `u` and `v` already connected (same set)?" via `find(u)` and `find(v)`. If they're in different sets, the edge safely joins two separate components without forming a cycle, so it's added and the two sets are merged (`union(u, v)`); if they're already in the **same** set, adding this edge would create a cycle, so it's skipped. This is precisely why Union-Find (MCQ 114) is the data structure of choice for Kruskal's cycle-avoidance check.

</details>

**113.** Topological sorting & cycle detection. Topological sorting (a linear vertex ordering such that every directed edge `u → v` has `u` appearing before `v`) is possible **if and only if** the graph is:

A. Undirected and connected
B. A Directed Acyclic Graph (DAG) — a graph containing a cycle has no valid topological order
C. A complete graph
D. Weighted

<details>
<summary>Answer</summary>

**B — a DAG.** If the graph has a directed cycle `a → b → c → a`, no linear ordering can place `a` before `b`, `b` before `c`, **and** `c` before `a` simultaneously — a logical contradiction. This is exactly why topological sort algorithms (Kahn's BFS-based approach, or DFS with finish-time ordering) **double as cycle detectors**: Kahn's algorithm fails to process all `V` vertices if a cycle exists (some vertices never reach in-degree 0), and DFS-based detection flags a cycle the moment it finds a **back edge** (an edge to an ancestor still on the current recursion stack).

</details>

## Union-Find (Disjoint Set Union)

**114.** A Disjoint Set Union (Union-Find) structure uses **both** path compression (in `find`) and union by rank/size (in `union`). What is the resulting amortized time complexity of a single `find` or `union` operation, for `n` elements?

A. O(log n)
B. O(n)
C. O(α(n)), where α is the inverse Ackermann function — effectively constant for any practically imaginable `n`
D. O(n log n)

<details>
<summary>Answer</summary>

**C — O(α(n)).** Using **either** optimization alone (path compression, or union by rank) already gets you to `O(log n)` amortized; combining **both** pushes the bound down to `O(α(n))`, where `α` is the inverse Ackermann function — a function that grows so slowly it is less than `5` for any `n` you could ever actually construct (e.g., even `n` as large as the number of atoms in the observable universe). In practice, this is treated as **"effectively constant time"** — the standard justification for why Kruskal's algorithm's overall complexity is dominated by its `O(E log E)` edge-sorting step, not by the Union-Find operations.

</details>

## Algorithm Design Techniques

**115.** Greedy algorithms. Which statement correctly distinguishes **Fractional Knapsack** from **0/1 Knapsack**?

A. Fractional Knapsack is correctly solved by a greedy strategy (always take the item with the highest value/weight ratio first, taking a fraction if needed); 0/1 Knapsack is **not**, in general, solvable optimally by this same greedy strategy
B. Both are correctly solved by the same greedy value/weight-ratio strategy
C. 0/1 Knapsack is greedy-solvable, but Fractional Knapsack requires full DP
D. Neither can ever be solved greedily — both always require DP

<details>
<summary>Answer</summary>

**A.** In **Fractional** Knapsack, you're allowed to take any fraction of an item, so greedily filling the sack with the highest-ratio items first (taking a partial amount of the last one that doesn't fully fit) is provably optimal. In **0/1** Knapsack, items are all-or-nothing — greedily grabbing the best ratio first can lock in a choice that blocks a better combination later (e.g., a high-ratio item might be *just* too big to leave room for two other items that together beat it). This forces 0/1 Knapsack into full dynamic programming (MCQ 118) to guarantee optimality. This Fractional-vs-0/1 contrast is one of the most frequently tested "why greedy works here but not there" questions.

</details>

**116.** Divide and conquer. Which of the following is **NOT** a defining step of the standard divide-and-conquer paradigm?

A. Divide the problem into smaller subproblems of the same type
B. Conquer (solve) each subproblem recursively, with a base case for trivially small inputs
C. Combine the subproblem solutions into a solution for the original problem
D. Memoize overlapping subproblem results to avoid recomputing them

<details>
<summary>Answer</summary>

**D.** Classic divide-and-conquer (merge sort, quick sort, binary search) assumes its subproblems are **independent** — they never overlap, so there is nothing to memoize or reuse. **Memoization** (caching results to avoid recomputation) only becomes necessary — and is the defining feature of **dynamic programming** — exactly when subproblems *do* overlap (e.g., naive recursive Fibonacci recomputes `fib(2)` many times). This "do the subproblems overlap?" question is the standard way exams distinguish D&C from DP.

</details>

**117.** Memoization vs. tabulation. What is the key difference between **memoization** (top-down DP) and **tabulation** (bottom-up DP)?

A. Memoization uses recursion and caches results as they're computed on demand (solving only the subproblems actually needed); tabulation iteratively fills a table starting from the smallest subproblems, typically computing all of them
B. Tabulation always uses less memory than memoization, with no trade-offs
C. Memoization cannot be used for problems with overlapping subproblems
D. There is no practical difference — the two terms are synonyms

<details>
<summary>Answer</summary>

**A.** **Memoization** keeps the natural recursive structure of the problem but wraps it in a cache (array/hash map), so a subproblem is computed once and reused if asked for again — it may skip subproblems the recursion never actually visits. **Tabulation** instead builds a table bottom-up in a loop, from base cases up to the final answer, and conventionally fills in **every** entry along the way (even some the final answer doesn't strictly need) — but avoids recursion's call-stack overhead entirely, which matters for very deep recursions that might otherwise overflow the stack.

</details>

**118.** 0/1 Knapsack (numeric). Items have `(weight, value)` pairs `(2,3)`, `(3,4)`, `(4,5)`, `(5,6)`. Knapsack capacity = 5. What is the maximum achievable value?

A. 6
B. 7
C. 8
D. 9

<details>
<summary>Answer</summary>

**B — 7.** Using the 0/1 Knapsack DP recurrence `dp[i][w] = max(dp[i−1][w], value[i] + dp[i−1][w − weight[i]])`:

| After considering item | Items available | Best value achievable at capacity 5 |
|---|---|---|
| 0 | none | 0 |
| 1 | (2,3) | 3 |
| 2 | (2,3), (3,4) | **7** — take both: weight `2+3=5`, value `3+4=7` |
| 3 | + (4,5) | still 7 (adding item 3 doesn't improve on taking both items 1 & 2) |
| 4 | + (5,6) | still 7 (item 4 alone gives only 6, worse than items 1+2 together) |

Taking items `(2,3)` and `(3,4)` together exactly fills the capacity (`2+3=5`) for a combined value of `7` — better than any single item alone (the best single item, `(5,6)`, only gives `6`).

</details>

**119.** Longest Common Subsequence (numeric). What is the length of the LCS of the strings `ABCBDAB` and `BDCABA`?

A. 3
B. 4
C. 5
D. 6

<details>
<summary>Answer</summary>

**B — 4.** This is a standard textbook LCS example. Using the recurrence `LCS[i][j] = LCS[i−1][j−1] + 1` if characters match, else `max(LCS[i−1][j], LCS[i][j−1])`, the DP table resolves to a common subsequence of length 4 — for example, **`BCBA`** or **`BDAB`**, both of which appear (in order, not necessarily contiguously) within both strings:

```
ABCBDAB
 B C B A   ← one valid LCS: B-C-B-A (length 4)

BDCABA
B   C A  B A  ← rearranged view: B, (D skipped), C, (A skipped), B, A
```

A **subsequence** need not be contiguous — it only has to preserve relative order — which is what lets both `BCBA` and `BDAB` be extracted from each string despite their different surrounding letters.

</details>

**120.** Edit Distance (numeric). Using the standard Levenshtein edit distance (insertion, deletion, and substitution each cost 1), what is the minimum number of operations to transform `"kitten"` into `"sitting"`?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** This is the single most commonly cited edit-distance example in textbooks:

| Step | Operation | Result |
|---|---|---|
| Start | — | `kitten` |
| 1 | Substitute `k` → `s` | `sitten` |
| 2 | Substitute `e` → `i` | `sittin` |
| 3 | Insert `g` at the end | `sitting` |

Three operations transform `kitten` into `sitting`, and no shorter sequence of insert/delete/substitute operations can do it — matching the DP recurrence `dp[i][j] = dp[i−1][j−1]` if characters match, else `1 + min(dp[i−1][j], dp[i][j−1], dp[i−1][j−1])` (delete, insert, substitute).

</details>

**121.** Backtracking (N-Queens). How many distinct solutions exist for the classic **4-Queens** problem (placing 4 queens on a 4×4 chessboard so that no two attack each other along any row, column, or diagonal)?

A. 0
B. 1
C. 2
D. 4

<details>
<summary>Answer</summary>

**C — 2.** The 4-Queens problem has exactly **2** solutions (one being the mirror image of the other): queens at columns `(2, 4, 1, 3)` and `(3, 1, 4, 2)` for rows `1–4`. This small case is the standard example used to introduce backtracking's structure: try placing a queen in each row, **prune** (backtrack) immediately whenever a placement conflicts with an already-placed queen, and only continue deeper when no conflict exists — far more efficient than generating and checking all `4⁴ = 256` raw placements (or even all `4! = 24` one-queen-per-row-and-column arrangements) one by one. (By contrast, the frequently-cited 8-Queens problem has **92** total solutions.)

</details>

## Queues

**122.** Circular queue — rear index. A circular queue has capacity 5 (indices `0`–`4`). Currently `front = 2`, `rear = 4`. After one more successful `enqueue`, what is the new `rear` index?

A. 0
B. 1
C. 4
D. 5

<details>
<summary>Answer</summary>

**A — 0.**

**Formula:** `rear = (rear + 1) mod capacity`. Here: `(4 + 1) mod 5 = 5 mod 5 = 0`. This **wraparound** via the modulo operation is exactly what makes a circular queue "circular" — once `rear` reaches the last index, the next enqueue wraps it back to index `0` (reusing slots freed by earlier dequeues), instead of reporting a premature overflow the way a simple linear array-queue would (see MCQ 124).

</details>

**123.** Circular queue — full condition. A circular queue has capacity `n = 6`, using the common convention "full when `(rear + 1) mod n == front`" (this convention sacrifices one slot to distinguish full from empty). If `front = 3`, what must `rear` equal for the queue to be considered full?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.**

**Formula:** full ⟺ `(rear + 1) mod n = front` ⟺ `rear = (front − 1 + n) mod n`. Here: `(3 − 1 + 6) mod 6 = 8 mod 6 = 2`. With this convention, the queue can hold at most `n − 1 = 5` elements at once (one slot is deliberately left empty) — the price paid for being able to tell "full" and "empty" apart using only `front`/`rear`, without a separate element-count variable.

</details>

**124.** Array-based (non-circular) linear queue. `front = 2`, `rear = 5` in a linear array-queue of capacity 8 (indices `0`–`7`, no wraparound). How many elements are currently held, and how many more successful enqueues are possible before the queue reports "full" — even though earlier dequeues may have freed up low-indexed slots?

A. 4 elements; 2 more enqueues possible
B. 4 elements; 5 more enqueues possible
C. 3 elements; 3 more enqueues possible
D. 6 elements; 1 more enqueue possible

<details>
<summary>Answer</summary>

**A — 4 elements; 2 more enqueues possible.** Elements held = `rear − front + 1 = 5 − 2 + 1 = 4`. Since this queue does **not** wrap around, `rear` can only advance up to index `7` (the last valid slot): that's `7 − 5 = 2` more successful enqueues (filling indices `6` and `7`). After that, `rear` would need index `8` — out of bounds — so the queue reports **overflow**, even though indices `0` and `1` are sitting completely free. This exact "wasted space" problem is the textbook motivation for the **circular queue** (MCQ 122–123), which reclaims those freed front slots instead of abandoning them.

</details>

**125.** Deque trace. Starting from an empty deque, perform: `insertRear(10)`, `insertRear(20)`, `insertFront(5)`, `insertRear(30)`, `deleteFront()`, `insertFront(1)`. What is the final deque content, from front to rear?

A. [1, 10, 20, 30]
B. [10, 20, 30, 1]
C. [1, 5, 10, 20, 30]
D. [5, 10, 20, 30]

<details>
<summary>Answer</summary>

**A — `[1, 10, 20, 30]`.**

| Operation | Deque (front → rear) |
|---|---|
| Start | `[]` |
| `insertRear(10)` | `[10]` |
| `insertRear(20)` | `[10, 20]` |
| `insertFront(5)` | `[5, 10, 20]` |
| `insertRear(30)` | `[5, 10, 20, 30]` |
| `deleteFront()` (removes `5`) | `[10, 20, 30]` |
| `insertFront(1)` | `[1, 10, 20, 30]` |

A **deque** (double-ended queue) uniquely supports O(1) insertion/deletion at **both** ends — generalizing both a stack (using only one end) and a queue (using `insertRear`/`deleteFront`).

</details>

**126.** Priority queue extraction order. Elements with priorities `5, 1, 8, 3, 9` are inserted one by one into a **min-priority-queue** (min-heap, lower value = higher priority). What is the order in which `extract-min` would return them?

A. 5, 1, 8, 3, 9 (insertion order)
B. 1, 3, 5, 8, 9
C. 9, 8, 5, 3, 1
D. 1, 5, 3, 8, 9

<details>
<summary>Answer</summary>

**B — 1, 3, 5, 8, 9.** Regardless of insertion order, a min-priority-queue's `extract-min` always returns the **currently smallest** remaining element — so repeated extraction naturally produces the values in **ascending sorted order**. (This is exactly how **heap sort** works: push everything into a heap, then repeatedly extract the min/max — see the Heap Sort section earlier in this file.)

</details>

**127.** BFS "frontier" size. A BFS traversal from a source discovers `1` node at distance `0`, `3` nodes at distance `1`, `5` nodes at distance `2`, and `2` nodes at distance `3`. What is the size of the **widest** BFS frontier (the largest number of nodes found at any single distance/level)?

A. 1
B. 3
C. 5
D. 11 (the sum of all levels)

<details>
<summary>Answer</summary>

**C — 5.** The widest frontier is simply the **maximum** count across all levels: `max(1, 3, 5, 2) = 5` (occurring at distance 2). This matters practically because a BFS queue's peak size roughly tracks the widest frontier it must hold while transitioning between levels — a graph that "fans out" heavily at some level (like a near-complete bipartite structure) needs correspondingly more queue memory at that point, even though the total node count (option D, `11`) is irrelevant to this peak.

</details>

**128.** Round Robin scheduling. Processes `P1, P2, P3` (burst times `4, 3, 5` respectively, all arriving at time `0`) are scheduled with **Round Robin**, quantum `= 2`, using a FIFO circular ready queue initially ordered `P1, P2, P3`. At what time does `P2` complete?

A. 6
B. 8
C. 9
D. 11

<details>
<summary>Answer</summary>

**C — 9.**

| Time slice | Runs | Remaining burst after slice | Ready queue after |
|---|---|---|---|
| 0–2 | P1 (4 → 2) | P1:2 | P2, P3, P1 |
| 2–4 | P2 (3 → 1) | P2:1 | P3, P1, P2 |
| 4–6 | P3 (5 → 3) | P3:3 | P1, P2, P3 |
| 6–8 | P1 (2 → 0) | **P1 completes at t=8** | P2, P3 |
| 8–9 | P2 (1 → 0) | **P2 completes at t=9** | P3 |
| 9–11 | P3 (3 → 1) | P3:1 | P3 |
| 11–12 | P3 (1 → 0) | **P3 completes at t=12** | — |

Round Robin cycles through the ready queue (itself commonly implemented as a **circular queue** — hence this topic's link to Queues), giving each process at most `quantum = 2` time units per turn before rotating to the next. `P2` only needed one more unit (`1`) in its second turn, finishing at `t = 9`.

</details>

## Searching Algorithms

**129.** Binary search trace. Searching for `target = 23` in the sorted array `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]` (0-indexed, 10 elements), using `mid = (low + high) // 2`, how many comparisons does it take to find `23`?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.**

| Comparison | low | high | mid | arr[mid] | vs. 23 | Action |
|---|---|---|---|---|---|---|
| 1 | 0 | 9 | 4 | 16 | 16 < 23 | search right: low = 5 |
| 2 | 5 | 9 | 7 | 56 | 56 > 23 | search left: high = 6 |
| 3 | 5 | 6 | 5 | 23 | **match!** | found at index 5 |

Each comparison **halves** the remaining search space, which is why binary search reaches a 10-element array's answer in just 3–4 comparisons instead of up to 10 for linear search.

</details>

**130.** Binary search — worst case. What is the maximum number of comparisons binary search ever needs on a sorted array of `1000` elements?

A. 9
B. 10
C. 11
D. 1000

<details>
<summary>Answer</summary>

**B — 10.**

**Formula:** worst-case comparisons `= ⌊log₂ n⌋ + 1` (equivalently `⌈log₂(n+1)⌉`). For `n = 1000`: `log₂(1000) ≈ 9.97`, so `⌊9.97⌋ + 1 = 9 + 1 = 10`. Each comparison can only eliminate **half** the remaining candidates, so the search space shrinks `1000 → 500 → 250 → ... → 1`, taking exactly `⌈log₂ 1000⌉ = 10` halvings in the worst case.

</details>

**131.** First/last occurrence. In the array `[2, 4, 4, 4, 4, 8, 8, 10]` (0-indexed, 8 elements), using the binary-search variants for first and last occurrence of `4`, what are the resulting indices `(first, last)`?

A. (1, 3)
B. (1, 4)
C. (2, 4)
D. (0, 4)

<details>
<summary>Answer</summary>

**B — (1, 4).** The array is `index: 0=2, 1=4, 2=4, 3=4, 4=4, 5=8, 6=8, 7=10` — so `4` occupies indices `1` through `4`. The "first occurrence" binary search variant, upon finding a match, keeps searching the **left** half (`high = mid − 1`) to check for an even earlier match; the "last occurrence" variant keeps searching the **right** half (`low = mid + 1`) instead — both still run in O(log n), just with one extra direction of continued search after a match, rather than stopping immediately.

</details>

**132.** Search in a rotated sorted array. The sorted array `[1,2,3,4,5,6,7]` is rotated to become `[4,5,6,7,1,2,3]`. Using the modified binary search for rotated arrays, at which index (0-indexed) is `target = 6` found?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — index 2.**

| Step | low | high | mid | arr[mid] | Which half is sorted? | Is 6 in that sorted half's range? | Action |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 7 | left `[4..7]` sorted (`arr[0]=4 ≤ arr[3]=7`) | `4 ≤ 6 < 7` → yes | search left: high = 2 |
| 2 | 0 | 2 | 1 | 5 | left `[4,5]` sorted | `4 ≤ 6`? yes, but `6 ≤ 5`? no → not in range | search right: low = 2 |
| 3 | 2 | 2 | 2 | 6 | — | **match!** | found at index 2 |

At each step, the algorithm first figures out **which half is contiguous/sorted** (comparing `arr[low]` to `arr[mid]`), then checks whether the target falls within that sorted half's value range — if yes, recurse there; if no, it must be in the other (rotated) half. This keeps the search at O(log n) despite the rotation.

</details>

**133.** Finding the rotation point. The sorted array `[1,2,3,4,5,6,7]` was rotated to produce `[5,6,7,1,2,3,4]`. What is the index of the minimum element (equivalently, how many positions was the array left-rotated by)?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — index 3.** The minimum element (`1`) sits at index `3` in `[5,6,7,1,2,3,4]` — meaning the original array was left-rotated by exactly 3 positions. This is found via a binary-search variant too: at each step, compare `arr[mid]` to `arr[high]`; if `arr[mid] > arr[high]`, the minimum must be in the right half (`low = mid + 1`); otherwise it's in the left half including `mid` (`high = mid`) — converging on the single "dip" point in O(log n), without ever needing a linear O(n) scan.

</details>

**134.** Searching a row-and-column sorted matrix. In a matrix where every **row** is sorted left-to-right and every **column** is sorted top-to-bottom, the standard O(m+n) "staircase search" starts at which corner, and moves in which directions?

A. Starts top-left; moves right if the target is larger, down if smaller
B. Starts top-right; moves left if the target is smaller, down if the target is larger
C. Starts bottom-left; moves up if smaller, right if larger
D. No shortcut exists; every element must be checked

<details>
<summary>Answer</summary>

**B — starts top-right; moves left if smaller, down if larger.** The top-right corner is the only cell where moving in **one** direction strictly decreases values (left) and moving in the **other** strictly increases them (down) — making every comparison eliminate either a whole row or a whole column. Example, searching for `target = 8`:

```
 1   4   7  [11]  ← start top-right: 11 > 8 → move left
 2   5  [8]  12   ← row1,col2: 8 = 8 → found!
 3   6   9   16
10  13  14   17
```

`11 > 8` → move left to `7`; `7 < 8` → move down to `8` → **match**, in just 3 comparisons (versus checking all 16 cells individually). Each comparison discards an entire row or column, giving O(m + n) total — far better than a brute-force O(m × n) scan.

</details>

**135.** Sort-then-search trade-off. An array has `n = 1000` elements, and you must run `q = 100` search queries on it. Compare: (i) sort once — O(n log n) — then do `q` binary searches at O(log n) each, versus (ii) skip sorting and do all `q` searches via linear search at O(n) each. Using `log₂(1000) ≈ 10`, which approach does fewer total elementary operations, and by roughly what factor?

A. Linear search directly is faster, by about 9×
B. Sort-then-binary-search is faster, by roughly 9×
C. Both approaches take almost exactly the same number of operations
D. Linear search is always faster, regardless of how large `q` is

<details>
<summary>Answer</summary>

**B — sort-then-search wins by roughly 9×.**

| Approach | Formula | Computation |
|---|---|---|
| (i) Sort once + q binary searches | `n log n + q · log n` | `1000×10 + 100×10 = 10,000 + 1,000 = 11,000` |
| (ii) q linear searches, unsorted | `q · n` | `100 × 1000 = 100,000` |

Ratio: `100,000 / 11,000 ≈ 9.1×` fewer operations for approach (i). **General rule:** paying a one-time `O(n log n)` sorting cost is worth it whenever the array will be searched **many** times afterward (`q` large) — the larger `q` grows, the more the fixed sorting cost is "amortized away," while repeated linear search keeps paying its full `O(n)` cost on every single query with no such discount.

</details>

## Complexity Analysis — Exact Operation Counts (Numerical Supplement)

> The existing Module 1 questions above (MCQs 58–75) mostly ask you to *pick a Big-O/Theta class* for an abstract `n`. The questions below instead plug in **concrete numbers** and ask for an **exact count**, matching the "numerical MCQ" format used throughout the rest of this file.

**136.** Doubling loop — exact iteration count. `i = 1`; `while i < n: i = i * 2`. For `n = 1024`, how many times does the loop body execute?

A. 9
B. 10
C. 11
D. 1024

<details>
<summary>Answer</summary>

**B — 10.** Trace the values of `i` that satisfy `i < 1024` just before doubling: `1, 2, 4, 8, 16, 32, 64, 128, 256, 512` — that's 10 values, each triggering one loop execution. After the 10th execution `i` becomes `1024`, and `1024 < 1024` is false, so the loop stops. Since `1024 = 2^10` is an exact power of two, the count is exactly `log₂(1024) = 10`, with no rounding needed.

</details>

**137.** Triangular nested loop — exact count. `for i in range(8): for j in range(i): count += 1`. What is the final value of `count`?

A. 21
B. 28
C. 36
D. 56

<details>
<summary>Answer</summary>

**B — 28.** The inner loop runs exactly `i` times for each outer value, so `count = 0 + 1 + 2 + 3 + 4 + 5 + 6 + 7 = 28`.

**Formula:** `Σ i` for `i = 0` to `n−1` `= n(n−1)/2`. For `n = 8`: `8 × 7 / 2 = 28`.

</details>

**138.** Recursion tree — total cost with an explicit base case. For `T(n) = 3·T(n/3) + n`, with base case `T(1) = 1`, use a recursion tree to find the exact total cost for `n = 27`.

A. 81
B. 108
C. 135
D. 216

<details>
<summary>Answer</summary>

**B — 108.**

| Level | Subproblem size | Number of subproblems | Cost per subproblem | Level total |
|---|---|---|---|---|
| 0 (root) | 27 | 1 | `f(27) = 27` | 27 |
| 1 | 9 | 3 | `f(9) = 9` | 27 |
| 2 | 3 | 9 | `f(3) = 3` | 27 |
| 3 (base case) | 1 | 27 | `T(1) = 1` | 27 |
| **Total** | | | | **108** |

Because `a = b = 3`, every level's total "combine" cost works out to exactly `n = 27` (this is the signature of Master theorem **Case 2**, `T(n) = Θ(n log_b n)`). There are `log₃(27) + 1 = 3 + 1 = 4` levels (root through base case), so total cost `= 27 × 4 = 108`. (If the question excluded the explicit base-case cost of 27, the "pure" `Θ(n log₃ n)` value would be `27 × 3 = 81` — option A — which is why the base-case assumption must be stated.)

</details>

**139.** Dynamic array doubling — total elements copied. An array starts at capacity 1 and doubles its capacity (copying every existing element into the new block) whenever a `push_back` arrives with the array already full. Starting empty, exactly 16 successful `push_back` calls are made, with no deletions. How many element-copies happen in total, across all resizes (not counting the 16 new elements being appended)?

A. 15
B. 16
C. 30
D. 31

<details>
<summary>Answer</summary>

**A — 15.**

| Resize happens before inserting # | Old capacity → new capacity | Elements copied |
|---|---|---|
| 2nd element | 1 → 2 | 1 |
| 3rd element | 2 → 4 | 2 |
| 5th element | 4 → 8 | 4 |
| 9th element | 8 → 16 | 8 |
| **Total** | | **15** |

Resizes happen only when the array is already exactly full, which — starting from capacity 1 and doubling — occurs right before inserting elements `2, 3, 5, 9, ...` (i.e., right after crossing each power of 2). Elements 10–16 fit inside capacity 16 with no further resize. Summing the copies: `1 + 2 + 4 + 8 = 15`, matching the identity `2⁰ + 2¹ + ... + 2^(k−1) = 2^k − 1` for `n = 16 = 2⁴`: `2⁴ − 1 = 15`.

</details>

**140.** Recursive call count. For `T(n) = T(n/2) + 1`, starting at `n = 64` and halving down to the base case `n = 1`, how many total recursive calls are made (including the initial call and the final base-case call)?

A. 6
B. 7
C. 8
D. 64

<details>
<summary>Answer</summary>

**B — 7.** The call chain is `64 → 32 → 16 → 8 → 4 → 2 → 1` — six halving steps, producing **7** distinct calls in total (count the stops, not just the steps between them: 7 numbers in that chain). This is the same off-by-one care needed in MCQ 5 (`factorial(5)`, 6 calls) and MCQ 4 (Tower of Hanoi stack depth) — "number of halvings" (`log₂ 64 = 6`) is one less than "number of calls" (7).

</details>

**141.** Loop trace — conditional counter. `count = 0`; `for i in range(1, 38): if i % 2 == 0: count += 1`. What is the final value of `count`? (`range(1, 38)` produces `i = 1, 2, ..., 37`.)

A. 17
B. 18
C. 19
D. 37

<details>
<summary>Answer</summary>

**B — 18.** The even values in `1..37` are `2, 4, 6, ..., 36` — that's `36 / 2 = 18` values. **Formula:** the count of even numbers in `1..n` is `⌊n/2⌋`. For `n = 37`: `⌊37/2⌋ = 18`.

</details>

## Arrays — Address Calculation (Column-Major) & String Tracing (Numerical Supplement)

**142.** Address calculation (column-major order). A 2D array `A[0..4][0..7]` (5 rows, 8 columns) is stored in **column-major** order, each element takes 8 bytes, and the base address is `2000`. What is the address of `A[2][5]`?

A. 2168
B. 2176
C. 2216
D. 2240

<details>
<summary>Answer</summary>

**C — 2216.**

**Formula (column-major, 0-indexed):** `Address(A[i][j]) = Base + (j × num_rows + i) × element_size`.

| Term | Value |
|---|---|
| `j × num_rows` | `5 × 5 = 25` |
| `+ i` | `25 + 2 = 27` |
| `× element_size` | `27 × 8 = 216` |
| `+ Base` | `2000 + 216 = 2216` |

Unlike row-major order (MCQ 104), column-major order stores all of column `j`'s elements contiguously before column `j+1` begins — so you first "skip past" `j` complete columns (`j × num_rows` elements), then move `i` more elements down within the target column.

</details>

**143.** Palindrome check — comparison count. A two-pointer palindrome check on a string of length 15 starts with `left = 0`, `right = 14`, compares `s[left]` with `s[right]`, and advances `left += 1`, `right -= 1` after each comparison, stopping once `left >= right`. If the string genuinely is a palindrome (so the check never exits early), how many character comparisons are performed in total?

A. 6
B. 7
C. 8
D. 15

<details>
<summary>Answer</summary>

**B — 7.** The compared index pairs are `(0,14), (1,13), (2,12), (3,11), (4,10), (5,9), (6,8)` — seven pairs — after which `left = 7` and `right = 7`, so `left >= right` and the loop stops (the single middle character at index 7 never needs to be compared against itself). **Formula:** for a string of length `n`, the two-pointer palindrome check makes exactly `⌊n/2⌋` comparisons. For `n = 15`: `⌊15/2⌋ = 7`.

</details>

## Loop Complexity with Conditionals (Big-O Supplement)

> MCQs 64–67 analyzed loops **without** any branching inside them. The three questions below add an `if` condition inside the loop body and ask for the overall time complexity — the recurring exam point is that **a conditional check inside a loop is still O(1) work per iteration**, so it never changes the loop's own complexity class by itself.

**144.** What is the time complexity of the following loop, which scans an array of `n` elements?

```
count = 0
for i in range(n):
    if arr[i] % 2 == 0:
        count += 1
```

A. O(1)
B. O(n)
C. O(n²)
D. O(log n)

<details>
<summary>Answer</summary>

**B — O(n).** The `for` loop still runs exactly `n` times, no matter how many (or how few) elements actually satisfy `arr[i] % 2 == 0`. The `if` check and the `count += 1` are both O(1) work done **inside** each iteration — they add a constant factor, not a new factor of `n`. A frequent exam trap is assuming a conditional "skips work" and therefore lowers the complexity — it doesn't, because the loop still has to **visit** every element to test the condition in the first place.

</details>

**145.** What is the time complexity of the following nested loop, which counts index pairs summing to a target value?

```
count = 0
for i in range(n):
    for j in range(n):
        if arr[i] + arr[j] == target:
            count += 1
```

A. O(n)
B. O(n log n)
C. O(n²)
D. O(n³)

<details>
<summary>Answer</summary>

**C — O(n²).** The two independent loops together run `n × n = n²` times (exactly as in MCQ 66's independent-loop reasoning), and the `if` comparison inside is still just O(1) work per pair — it doesn't add an extra loop or an extra factor of `n`. This is the classic brute-force "two-sum" pattern: O(n²) time with the nested-loop-plus-check approach, versus O(n) time if you instead used a hash set to check for the complement of `arr[i]` as you go (trading the inner loop for an O(1) average hash lookup — see the Hashing section, MCQ 100).

</details>

**146.** What is the **worst-case** time complexity of the following loop, which searches for a target value and stops early if found?

```
for i in range(n):
    if arr[i] == target:
        break
```

A. O(1)
B. O(n)
C. O(log n)
D. O(n²)

<details>
<summary>Answer</summary>

**B — O(n).** An `if` condition that triggers a `break` can make the **best case** O(1) (target found immediately at `i = 0`) — but worst-case analysis must assume the *least* favorable input: here, that the target is at the very last position, or missing entirely, forcing the loop to run all `n` iterations before stopping. This is exactly linear search's best/worst-case split from MCQ 62 — a conditional `break` changes the **best-case** complexity, but never improves the **worst-case** bound by itself; only a fundamentally different algorithm (like binary search on sorted data) can do that.

</details>

---

## Formula Quick-Reference Summary

A condensed cheat-sheet of the key closed-form results used across this file's recursion, stack, and sorting questions.

**Recursion**

| Problem | Formula | Notes |
|---|---|---|
| Factorial — total function calls | `n + 1` | `n` recursive calls down to `factorial(n)...factorial(1)` plus the base-case call `factorial(0)` |
| Fibonacci — total recursion-tree nodes (naive `fib(n)`) | `Calls(n) = 2·F(n+1) − 1` | `F` is the standard Fibonacci sequence; e.g. `fib(5)`: `F(6)=8 → Calls(5) = 2×8−1 = 15` |
| Fibonacci — time complexity | `O(2ⁿ)` | Each call branches into 2 more calls, with heavy repeated (overlapping) subproblems |
| Tower of Hanoi — minimum moves | `2ⁿ − 1` | From the recurrence `T(n) = 2·T(n−1) + 1` |
| Tower of Hanoi — time complexity | `O(2ⁿ)` | Exactly `2ⁿ − 1` moves required |
| Tower of Hanoi — max simultaneous stack calls (depth) | `n + 1` | The `n` nested calls `hanoi(n)…hanoi(1)` plus the base-case call `hanoi(0)` |

**Stack**

- Worked trace — `push(10), push(20), push(30), pop(), push(40), pop(), pop()`: the 3 popped values, in order, are **30, 40, 20**; `peek()` after the final `pop()` returns **10** (the one element left on the stack).
- Final `top` index after a sequence of successful pushes/pops (0-indexed array, `top` starts at `-1`): `top_final = −1 + (number of pushes) − (number of pops)`. After `n` successful pushes with no pops: `top = n − 1`.
- Elements currently held, given `top`: `count = top + 1`.
- Given `top` and `capacity`: free slots remaining `= capacity − (top + 1)`; once total push *attempts* exceed `capacity`, the excess attempts are overflows (`overflow count = attempts − capacity`, when positive).
- Overflow/underflow counting: simulate the operation sequence — an **overflow** is any `push` attempted while already full (`top == capacity − 1`); an **underflow** is any `pop` attempted while already empty (`top == −1`); both are failed ops that leave the stack unchanged, so count them as you trace through.

**Balanced Brackets (Stack Application)**

- Maximum number of opening brackets sitting in the stack at any one time = the deepest level of *unclosed* nesting reached during the scan (track a running stack size and take its max).
- First mismatch is detected the moment a **closing** bracket is scanned and either (a) the stack is empty (nothing to match it to), or (b) the top of the stack is an opening bracket of a **different** type than the closing one — whichever happens first, scanning left to right.

**Postfix / Prefix / Infix Evaluation**

- Postfix: evaluate by scanning **left to right** (operand → push; operator → pop two, compute, push result).
- Prefix: evaluate by scanning **right to left** (operand → push; operator → pop two, compute in the opposite pop order, push result).
- Infix: must follow operator **precedence** and **associativity** rules to evaluate or convert correctly (no fixed scan direction alone is enough).
- Precedence (high → low): `^` (power) → `*`, `/` (multiplication/division) → `+`, `-` (addition/subtraction). Associativity: `^` is right-to-left; `*`, `/`, `+`, `-` are left-to-right.

**Sorting**

- Bubble sort: each pass compares **adjacent pairs**, starting from the 1st element and moving rightward, swapping whenever out of order; total swaps/comparisons depend on the specific input (trace it to count exactly).
- Optimized (early-exit) bubble sort: once a full pass makes **zero swaps**, the array is sorted and it stops — but that confirming pass still needs `n − 1` comparisons before it can conclude this.
- Selection sort: repeatedly scan the remaining unsorted suffix to find its minimum, then swap it into place; number of comparisons on `n` elements = `n(n − 1) / 2`.
- Insertion sort: take each next element and insert it into its correct position within the already-sorted portion built up so far (shifting larger elements right to make room), rather than building a separate new array.
