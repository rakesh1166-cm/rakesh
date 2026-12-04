# SUBJECT 2: ALGORITHMS AND COMPLEXITY

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

### Q7. Explain Big-O, Big-Omega, and Big-Theta. Derive the complexity of a nested loop in which the inner loop doubles its counter on every iteration.

#### Time complexity

**Definition:** How the running time of an algorithm grows as the input size (n) grows - counted in steps, not seconds.
**Example:** Searching a name in an unsorted list of 10 lakh students takes about 10 lakh checks in the worst case -> O(n).

#### Big-O (O) - upper bound

**Definition:** The algorithm takes AT MOST this much time (for large n). Usually used for the worst case.
**Example:** "Delivery within 5 days" - it may come earlier, never later. Linear search is O(n).

#### Big-Omega (Omega) - lower bound

**Definition:** The algorithm takes AT LEAST this much time. Usually linked to the best case.
**Example:** "Delivery takes at least 1 day." Linear search is Omega(1) (item found at the first position).

#### Big-Theta (Theta) - tight bound

**Definition:** Upper and lower bounds are the same - the time grows EXACTLY at this rate.
**Example:** Reading every page of a 300-page book always takes 300 page turns. Summing an array is Theta(n).

```text
   Notation | Meaning        | Bound   | Example (linear search)
   ---------+----------------+---------+------------------------
   O        | at most        | upper   | O(n)
   Omega    | at least       | lower   | Omega(1)
   Theta    | exactly        | tight   | merge sort Theta(n log n)
```

Nested loop where the inner counter doubles:

for (i = 0; i < n; i++) {          // outer loop: n times for (j = 1; j < n; j = j * 2) {  // inner loop: j = 1, 2, 4, 8 ... print(i, j);                 // O(1) work }
}

Derivation: Inner loop: j takes values 1, 2, 4, ..., 2^k while 2^k < n. 2^k < n  ->  k < log2(n)  ->  inner loop runs about log2(n) times. Outer loop: runs n times, and each time the inner loop runs log2(n) times. Total steps = n * log2(n) Complexity  = O(n log n)   (in fact Theta(n log n), since it ALWAYS runs the same number of times)

Check with n = 16: inner loop j = 1, 2, 4, 8 -> 4 times = log2(16). total = 16 * 4 = 64 steps.

Real-life link: doubling = halving the remaining distance, the same idea as
binary search -> that is where "log n" always comes from.

##### Q7 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 7.1** -- Why do we need to learn Big-O and Big-Omega? Why are they important from a programming perspective?

#### Why learn asymptotic notation (Big-O, Big-Omega, Big-Theta)

**Definition:** They let us measure how an algorithm's time (or memory) GROWS as the input grows, without depending on the computer, language, or compiler.
**Simple:** We learn Big-O and Big-Omega to know, BEFORE running the code, whether a program will still be fast when the data becomes huge.
**Example:** Two routes to college look the same at 6 a.m. (small data). At 9 a.m. rush hour (big data), one takes 20 minutes and the other 2 hours. Big-O tells you which route survives rush hour.

#### Why not just measure time in seconds?

Seconds change with the laptop, the language, and other programs running.
Big-O counts STEPS, so the comparison is fair everywhere. A slow algorithm
on a fast computer still loses to a fast algorithm on a slow computer once
n is large.

#### Why Big-O is important in programming

1. Predicts scalability - will the app still work with 1 crore users?
2. Helps choose the right algorithm / data structure (list search O(n) vs set lookup O(1); bubble sort O(n^2) vs merge sort O(n log n)).
3. Avoids timeouts - online judges (LeetCode, CodeChef) and real servers fail with "Time Limit Exceeded" when complexity is too high.
4. Saves money - fewer CPU steps = fewer servers and less cloud cost.
5. Common language - "this is O(n^2)" is understood by every developer and interviewer instantly.
6. Guarantees worst-case safety - Big-O promises "it will never be slower than this", which matters for banking, railways, and medical systems.

#### Why Big-Omega is important

1. Shows the BEST any input can do - linear search can finish in 1 step.
2. Proves limits - any comparison-based sort is Omega(n log n), so no one can write a comparison sort that is always faster; stop trying and pick a good O(n log n) sort.
3. Together with Big-O it gives Big-Theta - the exact growth rate.

Python - same problem, different complexity (1 million roll numbers):

def linear_steps(arr, target):          # O(n) steps = 0 for x in arr: steps += 1 if x == target: break return steps

def binary_steps(arr, target):          # O(log n), needs sorted data lo, hi, steps = 0, len(arr) - 1, 0 while lo <= hi: steps += 1 mid = (lo + hi) // 2 if arr[mid] == target: break if arr[mid] < target: lo = mid + 1 else: hi = mid - 1 return steps

roll_numbers = list(range(1, 1_000_001))
print(linear_steps(roll_numbers, 1_000_000))  # 1000000 steps (worst, O(n))
print(linear_steps(roll_numbers, 1))          # 1 step       (best, Omega(1))
print(binary_steps(roll_numbers, 1_000_000))  # 20 steps     (O(log n))

Python - checking duplicates in 10,000 numbers:

def has_duplicate_slow(nums):           # O(n^2) - compares every pair for i in range(len(nums)): for j in range(i + 1, len(nums)): if nums[i] == nums[j]: return True return False

def has_duplicate_fast(nums):           # O(n) - uses a hash set return len(set(nums)) != len(nums)

# On one laptop: slow ~1.3 seconds, fast ~0.0003 seconds (same answer).
# With 1 lakh numbers the slow one takes minutes; the fast one stays
# instant.

Interview one-liner: "Big-O tells me how my code will behave when data
grows, independent of hardware. It helps me pick the right algorithm before
writing code and avoid programs that work in testing but crash in
production."

**FAQ 7.2** -- What is the difference between Big-O, Big-Omega, and Big-Theta? (tabular)

```text
   Point            | Big-O (O)            | Big-Omega (Omega)    | Big-Theta (Theta)
   -----------------+----------------------+----------------------+----------------------
   Meaning          | At most              | At least             | Exactly (both)
   Bound type       | Upper bound          | Lower bound          | Tight bound
   Question it      | "How slow can it     | "How fast can it     | "What is its exact
   answers          | get?"                | possibly be?"        | growth rate?"
   Commonly used    | Worst case           | Best case            | When best and worst
   for              |                      |                      | grow the same
   Math idea        | f(n) <= c*g(n)       | f(n) >= c*g(n)       | c1*g(n) <= f(n)
                    | for large n          | for large n          | <= c2*g(n)
   Graph            | g(n) stays ABOVE     | g(n) stays BELOW     | f(n) stays BETWEEN
                    | f(n)                 | f(n)                 | two copies of g(n)
   Linear search    | O(n)                 | Omega(1)             | No single Theta for
                    |                      |                      | all cases
   Merge sort       | O(n log n)           | Omega(n log n)       | Theta(n log n)
   Insertion sort   | O(n^2)               | Omega(n)             | No single Theta for
                    |                      |                      | all cases
   Real life        | "Delivery within     | "Delivery takes at   | "Delivery in exactly
                    | 5 days"              | least 1 day"         | 3 days"
   Use in industry  | Most used - safety   | Proving limits       | Precise analysis
                    | guarantee            | (e.g. sorting)       | in research/papers
```

Common mistake (frequently asked):
"Big-O = worst case, Big-Omega = best case" is a SHORTCUT, not the exact
definition. Big-O is any upper bound and Big-Omega is any lower bound;
you can state Big-O of the best case or Big-Omega of the worst case too.
For example, the worst case of linear search is both O(n) and Omega(n),
so it is Theta(n).

**FAQ 7.3** -- What are the common time complexities, and how fast do they grow?

```text
   Complexity | Name         | n = 10 | n = 1,000 | n = 10 lakh  | Example
   -----------+--------------+--------+-----------+--------------+---------------------
   O(1)       | Constant     | 1      | 1         | 1            | Array index, dict
              |              |        |           |              | lookup
   O(log n)   | Logarithmic  | ~3     | ~10       | ~20          | Binary search
   O(n)       | Linear       | 10     | 1,000     | 10 lakh      | Linear search, sum
   O(n log n) | Linearithmic | ~33    | ~10,000   | ~2 crore     | Merge sort, heap sort
   O(n^2)     | Quadratic    | 100    | 10 lakh   | 10^12        | Bubble sort, nested
              |              |        |           |              | loops
   O(2^n)     | Exponential  | 1,024  | too large | too large    | All subsets,
              |              |        |           |              | naive Fibonacci
   O(n!)      | Factorial    | 36 lakh| too large | too large    | All permutations
              |              |        |           |              | (brute-force TSP)
```

Order (fastest to slowest):
O(1) < O(log n) < O(n) < O(n log n) < O(n^2) < O(2^n) < O(n!)

Rule of thumb: a computer does about 10^8 simple steps per second. With
n = 10 lakh, O(n log n) finishes in a fraction of a second, but O(n^2)
(10^12 steps) would take hours.

**FAQ 7.4** -- In Python we use lists, dictionaries, sets, list comprehensions, for loops, and many more. What is the time complexity of each common operation?

#### Why know the complexity of built-in operations

**Definition:** One line of Python can hide a full loop inside it. For example "x in my_list" looks like one step but actually checks every element - O(n).
**Simple:** Know what each built-in costs, so one innocent-looking line does not make your whole program slow.
**Example:** "Is Ravi in the class?" - checking a register page by page (list) vs looking up the roll-number index (set/dict).

(n = number of items, k = number of items involved in the operation. "avg" = average case; dict/set worst case is O(n) but very rare.)

#### list  (dynamic array)

```text
   Operation                       | Example               | Time
   --------------------------------+-----------------------+-----------------
   Access / update by index        | a[i], a[i] = x        | O(1)
   Append at end                   | a.append(x)           | O(1) amortized
   Remove from end                 | a.pop()               | O(1)
   Remove from front / middle      | a.pop(0), del a[i]    | O(n)  - shifts
   Insert at front / middle        | a.insert(0, x)        | O(n)  - shifts
   Search                          | x in a, a.index(x)    | O(n)
   Remove by value                 | a.remove(x)           | O(n)
   Count a value                   | a.count(x)            | O(n)
   Length                          | len(a)                | O(1)
   Min / max / sum                 | min(a), sum(a)        | O(n)
   Slice / copy                    | a[i:j], a.copy()      | O(k) / O(n)
   Extend / concatenate            | a.extend(b), a + b    | O(k) / O(n + k)
   Sort                            | a.sort(), sorted(a)   | O(n log n)
   Reverse                         | a.reverse()           | O(n)
```

#### dict  (hash table)

```text
   Operation                       | Example               | Time
   --------------------------------+-----------------------+-----------------
   Get / set / delete by key       | d[k], d[k] = v, del   | O(1) avg
   Check key exists                | k in d                | O(1) avg
   Get with default                | d.get(k, 0)           | O(1) avg
   Check a VALUE exists            | v in d.values()       | O(n)
   Loop over items                 | for k, v in d.items() | O(n)
   Length                          | len(d)                | O(1)
   Copy                            | d.copy()              | O(n)
```

#### set  (hash table, keys only)

```text
   Operation                       | Example               | Time
   --------------------------------+-----------------------+-----------------
   Add / remove / check            | s.add(x), x in s      | O(1) avg
   Union                           | s | t                 | O(len(s)+len(t))
   Intersection                    | s & t                 | O(min(len(s),
                                   |                       |   len(t)))
   Difference                      | s - t                 | O(len(s))
   Build from list                 | set(a)                | O(n)
```

#### tuple and str  (immutable sequences)

```text
   Operation                       | Example               | Time
   --------------------------------+-----------------------+-----------------
   Access by index                 | t[i], s[i]            | O(1)
   Search                          | x in t, "ab" in s     | O(n)
   Length                          | len(s)                | O(1)
   Slice                           | s[i:j]                | O(k)
   Join many strings               | "".join(parts)        | O(total length)
   Replace / split / upper         | s.replace(), s.split()| O(n)
   Concatenate in a loop           | s += "a" (repeated)   | can be O(n^2)
                                   |                       | - avoid
```

#### collections and other modules

```text
   Operation                       | Example               | Time
   --------------------------------+-----------------------+-----------------
   deque add/remove at BOTH ends   | q.append, q.popleft() | O(1)
   deque access in the middle      | q[i]                  | O(n)
   Counter build                   | Counter(words)        | O(n)
   heapq push / pop smallest       | heappush, heappop     | O(log n)
   heapq build from list           | heapify(a)            | O(n)
   heapq peek smallest             | a[0]                  | O(1)
   heapq top k items               | nlargest(k, a)        | O(n log k)
   bisect search in sorted list    | bisect_left(a, x)     | O(log n)
   bisect insert in sorted list    | insort(a, x)          | O(n) - shifts
```

#### Loops and comprehensions

```text
   Code pattern                              | Time
   ------------------------------------------+---------------------------------
   for x in a:  (O(1) work inside)           | O(n)
   [x * x for x in a]  (list comprehension)  | O(n) - same as loop, but faster
                                             | in practice (less overhead)
   {x: len(x) for x in a}  (dict comp.)      | O(n)
   for x in a: for y in b:  (nested)         | O(n * m) -> O(n^2) if same size
   [x for x in a if x in b]  (b is a list)   | O(n * m) - hidden inner loop!
   [x for x in a if x in s]  (s is a set)    | O(n)
   while n > 1: n //= 2                      | O(log n)
   for x in a: a.sort()  (sort inside loop)  | O(n * n log n) - avoid
   sum(), min(), max(), any(), all()         | O(n)
   Naive recursive Fibonacci                 | O(2^n)
   Fibonacci with @lru_cache                 | O(n)
```

Key line: "A list comprehension is NOT faster in Big-O than a for loop -
both are O(n). It is just a little faster in practice and cleaner to
read."

**FAQ 7.5** -- Which Python code should we USE and which should we AVOID while coding, from a time-complexity point of view? (tabular)

```text
   Task                     | AVOID (slow)               | USE (fast)
   -------------------------+----------------------------+---------------------------
   Check membership many    | if x in big_list           | s = set(big_list)
   times                    | -> O(n) each, O(n^2) total | if x in s -> O(1) each
   Remove from front        | lst.pop(0) / del lst[0]    | deque.popleft()
   (queue)                  | -> O(n)                    | -> O(1)
   Add at front             | lst.insert(0, x) -> O(n)   | deque.appendleft(x) -> O(1)
   Count frequencies        | {w: words.count(w) for w   | Counter(words) or dict
                            | in words} -> O(n^2)        | with .get() -> O(n)
   Build a long string      | s += part  in a loop       | "".join(parts) -> O(n)
                            | -> may be O(n^2)           |
   Find position of value   | lst.index(x) repeatedly    | pos = {v: i for i, v in
   many times               | -> O(n) each               | enumerate(lst)} -> O(1)
   Pair with given sum      | two nested loops -> O(n^2) | dict of seen values
   (two-sum)                |                            | -> O(n)
   Remove duplicates        | if x not in result_list    | set(a) or
                            | -> O(n^2)                  | list(dict.fromkeys(a))
                            |                            | (keeps order) -> O(n)
   Top k largest            | sorted(a)[-k:] -> O(n log n)| heapq.nlargest(k, a)
                            |                            | -> O(n log k)
   Repeated min/max of      | min(a) every time -> O(n)  | heapq -> O(log n) per op
   changing data            |                            |
   Search in sorted data    | x in sorted_list -> O(n)   | bisect -> O(log n)
   Recursion with repeated  | naive fib(n) -> O(2^n)     | @lru_cache / DP -> O(n)
   sub-problems             |                            |
   Sorting inside a loop    | sort() on every iteration  | sort once before the loop
   Copying in a loop        | new = old + [x] each time  | old.append(x) -> O(1)
                            | -> O(n) each               |
   Build a list from loop   | result = []; for ...:      | [f(x) for x in a]
                            | result.append(f(x))        | (same O(n), faster,
                            | (OK, but slower)           | cleaner)
```

Measured on one laptop (your numbers will differ, the gap will not):
```text
   Task                                  | Avoid version   | Use version
   --------------------------------------+-----------------+----------------
   20,000 membership checks              | list:  0.76 s   | set:   0.001 s
   Empty a 1 lakh-item queue from front  | pop(0): 8.5 s   | popleft: 0.003 s
   Count frequencies of 12,000 words     | count(): 0.62 s | Counter: 0.0003 s
   Two-sum in 5,000 numbers              | nested: 0.47 s  | dict:  0.0004 s
   fib(30)                               | naive: 0.08 s   | lru_cache: ~0 s
```

Python examples:

# 1. Membership - list vs set
blocked_users = ["u1", "u2", "u3"]           # imagine 1 lakh users
blocked_set = set(blocked_users)             # convert once: O(n)
print("u2" in blocked_set)                   # True, O(1) each time

# 2. Queue - deque instead of list
from collections import deque
queue = deque(["Ravi", "Sita", "Arun"])
queue.append("Priya")                        # join at back  O(1)
print(queue.popleft())                       # Ravi          O(1)

# 3. Frequency - Counter instead of count()
from collections import Counter
votes = ["Ravi", "Sita", "Ravi", "Arun", "Ravi"]   # class-rep election
print(Counter(votes).most_common(1))         # [('Ravi', 3)]

# 4. Two-sum - dict instead of nested loops
def two_sum(nums, target): seen = {}                                # value -> index for i, x in enumerate(nums): if target - x in seen:               # O(1) lookup return seen[target - x], i seen[x] = i

print(two_sum([2, 7, 11, 15], 9))            # (0, 1)

# 5. Top k - heapq instead of full sort
import heapq
print(heapq.nlargest(3, [45, 12, 98, 67, 23, 88]))   # [98, 88, 67]

# 6. Remove duplicates but keep order
print(list(dict.fromkeys([3, 1, 3, 2, 1])))  # [3, 1, 2]

# 7. Memoization - cache repeated recursive calls
from functools import lru_cache
@lru_cache(maxsize=None)
def fib(n): return n if n < 2 else fib(n - 1) + fib(n - 2)
print(fib(50))                               # 12586269025, instant

Note on s += in a loop: CPython often optimizes this internally, so it may
look fast in small tests, but that is not guaranteed (other Python
versions, or when the string is shared). "".join() is always O(n) and is
the recommended way.

Golden rules while coding:
1. If you search inside a loop, use a set or dict, not a list.
2. If you add/remove at the front, use deque, not list.
3. Never sort, copy, or call count()/index() inside a big loop.
4. Count with Counter/dict; build strings with join().
5. Cache repeated recursive work (lru_cache / dynamic programming).
6. Prefer comprehensions and built-ins (sum, min, any) - same Big-O, but written in C, so faster in practice.

Interview one-liner: "Most slow Python code comes from hidden O(n)
operations inside loops - 'in' on a list, pop(0), count(), index(). I
replace them with sets, dicts, deque, Counter, and heapq to bring O(n^2)
down to O(n) or O(n log n)."

**FAQ 7.6** -- In one table: which Python data structure / data type should we use to improve performance, and what is its time complexity?

#### Choosing the right data structure

**Definition:** Picking the data structure whose FAST operations match what your program does most (search, add at front, keep sorted, get smallest ...).
**Simple:** Choose the container based on the operation you do most often.
**Example:** For a phone book you need fast "find by name" (dict); for a ticket line you need fast "serve the first person" (deque).

(avg = average case; "-" = not supported / not meant for it)

```text
   Data type     | Access  | Search  | Add          | Remove        | Use it to improve      | Avoid when                | Real-life example
                 | by index| (x in)  |              |               | performance when       |                           |
   --------------+---------+---------+--------------+---------------+------------------------+---------------------------+--------------------
   list          | O(1)    | O(n)    | end: O(1)    | end: O(1)     | Ordered data, access   | Many searches, or add/    | Marks of 60 students
                 |         |         | front: O(n)  | front: O(n)   | by position, add/remove| remove at the front       | by roll no.
                 |         |         |              |               | at END                 |                           |
   tuple         | O(1)    | O(n)    | - (fixed)    | - (fixed)     | Fixed data that never  | Data must change          | (latitude, longitude),
                 |         |         |              |               | changes; less memory;  |                           | date of birth
                 |         |         |              |               | can be a dict key      |                           |
   dict          | by key: | key:    | O(1) avg     | O(1) avg      | Fast lookup by a KEY;  | You need sorted order     | Roll no. -> student
                 | O(1) avg| O(1) avg|              |               | mapping one thing to   | or search by value        | details, phone book
                 |         |         |              |               | another                |                           |
   set           | -       | O(1) avg| O(1) avg     | O(1) avg      | Fast "exists?" checks, | Need order, index, or     | Blocked users,
                 |         |         |              |               | remove duplicates,     | duplicates                | unique visitors
                 |         |         |              |               | union / intersection   |                           |
   frozenset     | -       | O(1) avg| - (fixed)    | - (fixed)     | Fixed set; can be a    | Items must change         | Fixed list of
                 |         |         |              |               | dict key / set item    |                           | weekend days
   str           | O(1)    | O(n)    | new string   | new string    | Text; use "".join() to | Building text with += in  | Names, messages
                 |         |         | O(n)         | O(n)          | build long strings     | a big loop                |
   deque         | ends:   | O(n)    | both ends:   | both ends:    | Queues, stacks, sliding| Random access in the      | Ticket line, printer
   (collections) | O(1)    |         | O(1)         | O(1)          | window, BFS            | middle                    | queue, BFS
                 | middle: |         |              |               |                        |                           |
                 | O(n)    |         |              |               |                        |                           |
   heapq         | smallest| O(n)    | O(log n)     | smallest:     | Always need the        | Need full sorted order    | Hospital emergency
   (min-heap)    | a[0]:   |         |              | O(log n)      | smallest/largest item  | or search by value        | queue, top-k scores,
                 | O(1)    |         |              |               | quickly (priority      |                           | Dijkstra
                 |         |         |              |               | queue)                 |                           |
   Counter       | by key: | O(1) avg| O(1) avg     | O(1) avg      | Counting frequencies,  | Data is not about         | Votes per candidate,
   (collections) | O(1) avg|         |              |               | most_common(k)         | counting                  | word count
   defaultdict   | by key: | O(1) avg| O(1) avg     | O(1) avg      | Grouping without "if   | Missing keys must raise   | Students grouped by
   (collections) | O(1) avg|         |              |               | key not in d" checks   | an error                  | branch
   sorted list + | O(1)    | O(log n)| O(n) (insort | O(n)          | Data stays sorted;     | Very frequent inserts     | Sorted exam scores,
   bisect        |         | (binary)| shifts)      |               | fast range / rank      | (use a balanced tree /    | rank lookup
                 |         |         |              |               | search                 | heap instead)             |
   array.array / | O(1)    | O(n)    | end: O(1)    | end: O(1)     | Large numeric data -   | Mixed data types          | Sensor readings,
   NumPy array   |         |         | (NumPy:      |               | less memory; NumPy     |                           | ML feature matrices
                 |         |         | O(n) copy)   |               | vector maths 10-100x   |                           |
                 |         |         |              |               | faster than loops      |                           |
```

```text
   Quick decision guide - "I mostly need to ..."
   Need to ...                                   | Use                    | Why
   ----------------------------------------------+------------------------+---------------------
   Access items by position                      | list / tuple           | O(1) index
   Check "is x present?" many times              | set                    | O(1) vs list O(n)
   Find details using a key (id, name)           | dict                   | O(1) lookup
   Add/remove at both ends (queue, BFS)          | deque                  | O(1) both ends
   Undo / back button (stack)                    | list (append/pop)      | O(1) at end
   Always get smallest/largest quickly           | heapq                  | O(log n) push/pop
   Count how many times each item appears        | Counter                | O(n) total
   Group items by a key                          | defaultdict(list)      | no key checks
   Remove duplicates                             | set / dict.fromkeys()  | O(n); fromkeys keeps
                                                 |                        | order
   Keep data sorted and binary search            | sorted list + bisect   | O(log n) search
   Store fixed data / use as dict key            | tuple / frozenset      | immutable, hashable
   Heavy numeric calculations                    | NumPy array            | vectorized, C speed
```

Python - same task, right data type:

from collections import deque, Counter, defaultdict
import heapq, bisect

marks    = [78, 85, 92]                     # list   - by position
location = (17.39, 78.32)                   # tuple  - fixed pair
student  = {"21CS001": "Ravi"}              # dict   - lookup by key
blocked  = {"u1", "u7"}                     # set    - fast "in" check
queue    = deque(["Ravi", "Sita"])          # deque  - ticket line
queue.popleft()                             #          O(1)
scores   = [40, 10, 30]
heapq.heapify(scores)                       # heapq  - smallest first
print(heapq.heappop(scores))                # 10
print(Counter("banana").most_common(1))     # [('a', 3)]
by_branch = defaultdict(list)               # defaultdict - grouping
by_branch["CSE"].append("Ravi")
sorted_scores = [35, 50, 72, 90]
print(bisect.bisect_left(sorted_scores, 72))   # 2 - binary search

Interview one-liner: "I choose the data structure by the operation I do
most: dict/set for lookups, deque for queues, heapq for priority, list for
position-based access, and NumPy for heavy numeric work."

### Q8. Trace merge sort on [8, 3, 5, 1, 4]. Write its recurrence and derive its time and auxiliary space complexity.

#### Merge sort

**Definition:** A divide-and-conquer sorting algorithm: split the list into two halves, sort each half recursively, then merge the two sorted halves.
**Example:** Two teachers each sort half of the answer sheets by roll number, then combine the two sorted piles by always picking the smaller roll number from the top.

#### Divide and conquer

**Definition:** Break a big problem into smaller sub-problems of the same type, solve them, and combine the answers.

Trace on [8, 3, 5, 1, 4]:

DIVIDE: [8, 3, 5, 1, 4] /               \ [8, 3, 5]             [1, 4] /       \             /    \ [8, 3]      [5]         [1]    [4] /    \ [8]    [3]

MERGE (combine back, smallest first): [8] + [3]          -> [3, 8] [3, 8] + [5]       -> [3, 5, 8] [1] + [4]          -> [1, 4] [3, 5, 8] + [1, 4] -> compare 3,1 -> 1 compare 3,4 -> 3 compare 5,4 -> 4 right side empty -> copy 5, 8 -> [1, 3, 4, 5, 8]   SORTED

Recurrence: T(n) = 2 T(n/2) + c*n        (2 halves + linear merge) T(1) = c

Time complexity derivation (recursion tree): Level 0 : 1 problem of size n        -> merge work c*n Level 1 : 2 problems of size n/2     -> merge work c*n Level 2 : 4 problems of size n/4     -> merge work c*n ... Number of levels = log2(n)   (keep halving until size 1) Total = c*n * log2(n)  ->  O(n log n) (Master theorem: a = 2, b = 2, f(n) = n = n^(log_2 2) -> Theta(n log n)) Best, average, and worst case are ALL O(n log n).

Auxiliary space:
- Merging needs a temporary array of size n      -> O(n)
- Recursion stack depth = log n                  -> O(log n)
- Total auxiliary space = O(n) + O(log n) = O(n)

### Q9. Compare quicksort and merge sort with respect to worst-case time, memory, and stability. State which you would choose for sorting a file larger than RAM and explain why.

#### Quicksort

**Definition:** Pick a pivot, put smaller elements to its left and larger to its right (partition), then sort both sides recursively.
**Example:** Arranging students by height: choose one student as the reference, shorter ones stand left, taller ones right, repeat in each group.

#### Stable sort

**Definition:** A sort that keeps equal items in their original order.
**Example:** Sorting students by marks; two students with 85 stay in roll-number order, as they were before sorting.

#### External sorting

**Definition:** Sorting data that is too large to fit in RAM, by sorting chunks in memory and merging them from disk.

```text
Comparison:
   Feature             | Quicksort                  | Merge sort
   --------------------+----------------------------+-------------------------
   Best / average time | O(n log n)                 | O(n log n)
   Worst-case time     | O(n^2) (bad pivot, e.g.    | O(n log n) always
                       | sorted input + first pivot)|
   Extra memory        | O(log n) stack, in-place   | O(n) extra array
   Stable?             | No                         | Yes
   Cache / practice    | Very fast in RAM           | Slower in RAM, but
                       |                            | sequential access
   Best for            | Arrays in memory           | Linked lists, external
                       |                            | sorting, stable needs
   Fix for worst case  | Random / median-of-three   | -
                       | pivot                      |
```

For a file LARGER than RAM -> choose MERGE SORT (external merge sort):
1. Read a chunk that fits in RAM (e.g. 1 GB of a 10 GB file), sort it in memory, write it to disk as a sorted "run". -> 10 sorted runs.
2. K-way merge: read the first part of every run, repeatedly take the smallest element, write it to the output file.
Why: merge sort reads and writes data SEQUENTIALLY, which is fast on disk;
quicksort needs random access to the whole array, which is extremely slow
on disk. Merge sort also guarantees O(n log n).
Real example: databases use external merge sort for ORDER BY on huge
tables; Hadoop sorts map outputs the same way.

### Q10. Compare BFS and DFS using a graph. Explain which finds a shortest path in an unweighted graph and how DFS can detect a cycle in a directed graph.

#### Graph

**Definition:** A set of nodes (vertices) connected by edges.
**Example:** Cities connected by roads; people connected as friends.

#### BFS (Breadth-First Search)

**Definition:** Visit the graph level by level - first all neighbours, then their neighbours - using a QUEUE.
**Example:** A ripple spreading in water; LinkedIn 1st, 2nd, 3rd-degree connections.

#### DFS (Depth-First Search)

**Definition:** Go as deep as possible along one path, then backtrack - using a STACK (or recursion).
**Example:** Solving a maze - keep walking one corridor until a dead end, then come back and try another.

Example graph: A / \ B   C / \   \ D   E   F

**BFS from A:** A B C D E F   (level by level)
**DFS from A:** A B D E C F   (deep first, then backtrack)

```text
   Feature            | BFS                        | DFS
   -------------------+----------------------------+--------------------------
   Data structure     | Queue (FIFO)               | Stack / recursion (LIFO)
   Order              | Level by level             | Deep first, backtrack
   Shortest path      | YES (unweighted graph)     | No guarantee
   Memory             | Can be high (whole level)  | Lower (one path)
   Time               | O(V + E)                   | O(V + E)
   Used for           | Shortest path, social      | Cycle detection,
                      | networks, web crawling     | topological sort, mazes
```

Shortest path in an unweighted graph -> BFS. Reason: BFS reaches all nodes at distance 1 before any node at distance 2, so the FIRST time BFS reaches a node, it has used the minimum number of edges. Example: fewest number of flight changes between two cities.

Cycle detection in a DIRECTED graph using DFS (three colours): WHITE = not visited, GRAY = in the current recursion path, BLACK = completely finished. If DFS finds an edge to a GRAY node (a "back edge"), there is a cycle.

def has_cycle(graph): color = {v: "WHITE" for v in graph} def dfs(u): color[u] = "GRAY" for v in graph[u]: if color[v] == "GRAY":            # back edge -> cycle return True if color[v] == "WHITE" and dfs(v): return True color[u] = "BLACK" return False return any(color[v] == "WHITE" and dfs(v) for v in graph)

Trace: A -> B -> C -> A dfs(A) GRAY, dfs(B) GRAY, dfs(C) GRAY, C sees A which is GRAY -> CYCLE found.
Real example: detecting circular dependencies between course
prerequisites, or deadlock in a wait-for graph.

### Q11. Explain Dijkstra's algorithm. Trace it from A using edges A->B=4, A->C=1, C->B=2, B->D=1, and C->D=5. Explain why negative edge weights can invalidate the method.

#### Dijkstra's algorithm

**Definition:** Finds the shortest distance from one source node to all other nodes in a graph with NON-NEGATIVE edge weights, by always finalising the unvisited node with the smallest distance (greedy method).
**Example:** Google Maps finding the shortest route from your home to all places in the city.

#### Relaxation

**Definition:** If going through node u gives a shorter path to v, update it: if dist[u] + w(u,v) < dist[v] then dist[v] = dist[u] + w(u,v)

```text
Graph:
          A ---4---> B ---1---> D
          |          ^          ^
          1          2          5
          |          |          |
          v          |          |
          C ---------+----------+
          (C has two outgoing edges: C->B = 2 and C->D = 5)
```

Edges: A->B=4, A->C=1, C->B=2, B->D=1, C->D=5

```text
Trace from A:
   Step | Pick (smallest) | A | B          | C | D          | Visited
   -----+-----------------+---+------------+---+------------+-------------
   0    | start           | 0 | inf        |inf| inf        | {}
   1    | A (0)           | 0 | 4          | 1 | inf        | {A}
   2    | C (1)           | 0 | 1+2 = 3    | 1 | 1+5 = 6    | {A,C}
   3    | B (3)           | 0 | 3          | 1 | 3+1 = 4    | {A,C,B}
   4    | D (4)           | 0 | 3          | 1 | 4          | {A,C,B,D}
```

Final shortest distances and paths: A = 0 C = 1   (A -> C) B = 3   (A -> C -> B)       better than direct A -> B = 4 D = 4   (A -> C -> B -> D)  better than A -> C -> D = 6

Complexity: O((V + E) log V) with a min-heap (priority queue).

Why negative edge weights break Dijkstra: Dijkstra assumes that once a node is finalised (picked as smallest), no later path can make it shorter. With a negative edge, a later path CAN become shorter.

Example: A->B = 2, A->C = 5, C->B = -4 Dijkstra picks B first with distance 2 and finalises it. Real shortest path: A -> C -> B = 5 + (-4) = 1   -> Dijkstra is WRONG.
Real-life link: a road that "pays you back" (cashback toll) can make a
longer-looking route cheaper, which the greedy choice never rechecks.
Solution: use Bellman-Ford, O(V*E), which handles negative weights and also
detects negative cycles.
