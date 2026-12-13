# Programming, OOP & Data Structures — MCQ Quiz
https://chatgpt.com/c/6b0b694c-69b4-83ee-8943-5063c9e76c93
Choose your answer before opening **Answer**. Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click the arrow.

## OOP Fundamentals

**1.** Which statement best defines object-oriented programming?

- A) It organizes programs only as a sequence of instructions.
- B) It organizes programs around objects that combine data and behavior.
- C) It divides a program into functions that all use global data.
- D) It organizes programs around how data is stored in a database.

<details>
<summary>Answer</summary>

**B.** OOP structures a program as a set of objects, each bundling its own data (state) with the behavior (methods) that operates on it — not as a flat instruction sequence, global-data functions, or a storage-layout concern. *(OOP: Definition)*

</details>

**2.** What is the difference between a class and an object?

- A) A class is an instance of an object.
- B) A class contains only data, while an object contains only methods.
- C) A class and an object are two names for the same thing.
- D) A class defines data and behavior, and an object is an instance of that class.

<details>
<summary>Answer</summary>

**D.** A class is the blueprint — it defines what data (fields) and behavior (methods) instances will have. An object is a concrete instance created from that blueprint, with its own data values. *(OOP: Class vs object)*

</details>

**3.** What is encapsulation?

- A) Bundling data with the methods that work on it and controlling access to that data.
- B) Reusing the behavior of a parent class in a child class.
- C) Giving the same operation different implementations.
- D) Showing only the essential operations of an object.

<details>
<summary>Answer</summary>

**A.** Encapsulation means keeping an object's data together with the methods that operate on it, and restricting direct access so the data can only be changed in controlled, valid ways. (B is inheritance, C is polymorphism, D is abstraction.) *(OOP: Encapsulation)*

</details>

**4.** What is the main purpose of abstraction?

- A) To let a child class reuse its parent's behavior.
- B) To support several methods with the same name.
- C) To show what an object can do while hiding how it does it.
- D) To create several objects from one class.

<details>
<summary>Answer</summary>

**C.** Abstraction exposes a simple, essential interface (what an object can do) while hiding the complexity of its internal implementation (how it does it). *(OOP: Abstraction)*

</details>

**5.** Which statement correctly distinguishes encapsulation from abstraction?

- A) Encapsulation and abstraction both mean making every field private.
- B) Encapsulation controls access to an object's data, while abstraction hides implementation details behind a simple interface.
- C) Encapsulation hides implementation details, while abstraction lets child classes reuse parent methods.
- D) Encapsulation is used during compilation, while abstraction is used during execution.

<details>
<summary>Answer</summary>

**B.** Encapsulation is about data access control (bundling + guarding state); abstraction is about interface design (hiding complexity behind essential operations). They're related but distinct — encapsulation is a mechanism, abstraction is a design goal. *(OOP: Encapsulation vs abstraction)*

</details>

**6.** Which OOP principle lets a child class reuse and extend a parent class's behavior?

- A) Abstraction
- B) Polymorphism
- C) Encapsulation
- D) Inheritance

<details>
<summary>Answer</summary>

**D.** Inheritance lets a subclass acquire the fields and methods of a parent class, and then add to or override them, avoiding duplicated code. *(OOP: Inheritance)*

</details>

**7.** Which relationship is represented by inheritance?

- A) Has-a, where one object contains another.
- B) Uses-a, where one object temporarily uses another.
- C) Is-a, where a child class is a specialized type of its parent class.
- D) Part-of, where one object is a component of another.

<details>
<summary>Answer</summary>

**C.** Inheritance models "is-a": a `SavingsAccount` *is a* `BankAccount`. "Has-a" and "part-of" describe composition; "uses-a" describes a dependency, not inheritance. *(OOP: Inheritance)*

</details>

**8.** What does "one name, many forms" mean in OOP?

- A) The same operation can behave differently depending on the object that performs it.
- B) Every object must have a method with a unique name.
- C) A class can create multiple objects with the same data.
- D) A method must always behave the same way across classes.

<details>
<summary>Answer</summary>

**A.** That phrase describes polymorphism ("poly" = many, "morph" = forms): one method name or call site, but different behavior depending on the actual object it runs on. *(OOP: Polymorphism)*

</details>

**9.** In Java, what is method overloading?

- A) Giving an inherited method a new implementation in a child class.
- B) Defining two methods that differ only in their return type.
- C) Calling the same method more than once.
- D) Defining methods with the same name but different parameter lists.

<details>
<summary>Answer</summary>

**D.** Overloading is having multiple methods share a name but differ in their parameter list (number, type, or order), resolved at compile time. Differing only by return type isn't allowed in Java; giving an inherited method a new body is overriding, not overloading. *(OOP: Method overloading)*

</details>

**10.** In Java, when an instance method is overridden, what determines which implementation runs?

- A) The order in which the methods were defined.
- B) The actual type of the object at runtime.
- C) Only the declared type of the variable holding the object.
- D) The method's return type.

<details>
<summary>Answer</summary>

**B.** Overridden instance methods use dynamic (runtime) dispatch: Java looks at the actual object's class at runtime, not the variable's declared/compile-time type, to decide which override to call. *(OOP: Method overriding / runtime polymorphism)*

</details>

**11.** Which option correctly matches all four pillars of OOP with their main purpose?

- A) Encapsulation hides implementation complexity, abstraction controls access to data, inheritance lets one interface work with many types, and polymorphism reuses parent class behavior.
- B) Encapsulation controls access to data, abstraction reuses parent class behavior, inheritance hides implementation complexity, and polymorphism lets one interface work with many types.
- C) Encapsulation controls access to data, abstraction hides implementation complexity, inheritance reuses parent class behavior, and polymorphism lets one interface work with many types.
- D) Encapsulation reuses parent class behavior, abstraction hides implementation complexity, inheritance lets one interface work with many types, and polymorphism controls access to data.

<details>
<summary>Answer</summary>

**C.** Encapsulation = controls access to data (bundling + guarding state); abstraction = hides implementation complexity (exposes only the essential interface); inheritance = reuses parent class behavior (is-a, extends/overrides); polymorphism = lets one interface work with many types (same call, different behavior per object). *(OOP: The four pillars)*

</details>

## OOP Concepts

**2.** `account1` and `account2` are two `BankAccount` objects. Each has its own balance. What happens when you call `account1.deposit(500)`?

- A) Both balances increase by ₹500
- B) Only account2's balance increases
- C) Only account1's balance increases
- D) Both accounts start sharing the same balance

<details>
<summary>Answer</summary>

**C.** Each object has its own independent copy of instance data, so a method call on `account1` only mutates `account1`'s state — `account2` is a separate object with its own balance. *(OOP: Objects and instance state)*

</details>

**3.** A bank keeps balance private and lets callers change it through `deposit()` and `withdraw()`. Which principle does this demonstrate?

- A) Encapsulation
- B) Inheritance
- C) Polymorphism
- D) Method overloading

<details>
<summary>Answer</summary>

**A.** Hiding internal state (the balance) behind a controlled public interface (`deposit`/`withdraw`) so it can't be changed directly or inconsistently is the definition of encapsulation. *(OOP: Encapsulation)*

</details>

**4.** An ATM lets you select "Withdraw ₹500" while it handles PIN verification and transaction updates internally. Which principle does this mainly demonstrate?

- A) Inheritance
- B) Method overriding
- C) Composition
- D) Abstraction

<details>
<summary>Answer</summary>

**D.** The user is shown only the essential operation ("withdraw ₹500") while the complex internal steps (PIN checks, ledger updates) are hidden — exposing what to do, not how it's done, is abstraction. *(OOP: Abstraction)*

</details>

**5.** Which relationship is the best fit for inheritance?

- A) A bank account has a transaction history
- B) A savings account is a type of bank account
- C) A customer owns a bank account
- D) A bank branch employs a manager

<details>
<summary>Answer</summary>

**B.** Inheritance models an "is-a" relationship — a savings account *is a* bank account with extra behavior. The others are "has-a" / association relationships, better modeled with composition or references. *(OOP: Inheritance)*

</details>

**6.** Checkout calls `payment.pay(500)`. A `UPIPayment` object processes UPI, and a `CardPayment` object processes a card payment. Which principle does this demonstrate?

- A) Encapsulation
- B) Composition
- C) Polymorphism
- D) Inheritance alone

<details>
<summary>Answer</summary>

**C.** The same call — `payment.pay(500)` — produces different behavior depending on the actual runtime object (`UPIPayment` vs `CardPayment`). One interface, many implementations, is polymorphism (inheritance alone only sets up the shared interface; it doesn't explain the differing behavior at the same call site). *(OOP: Polymorphism)*

</details>

**7.** In Java, a class defines `withdraw(int amount)` and `withdraw(int amount, String note)`. What is this called?

- A) Method overriding
- B) Method overloading
- C) Data hiding
- D) Runtime polymorphism

<details>
<summary>Answer</summary>

**B.** Same method name, different parameter lists, resolved at compile time — this is method overloading (compile-time/static polymorphism), not overriding (which needs the same signature in a subclass) or runtime polymorphism. *(OOP: Method overloading)*

</details>

## Polymorphism

**1.** When is it useful for the same operation to behave differently across objects?

- A) Whenever the objects belong to different classes.
- B) When the operation has a shared purpose, but different objects need different steps or rules to fulfill it.
- C) Whenever the objects store different values, even if they all follow the same rules.
- D) When the caller needs to decide every step of the operation.

<details>
<summary>Answer</summary>

**B.** Polymorphism earns its keep when the *intent* is shared (e.g. "pay", "open", "render") but the *how* genuinely differs per object. Merely belonging to different classes (A) or holding different data (C) isn't enough reason on its own — and if the caller must decide every step (D), there's no real polymorphism, just a disguised if/else. *(Polymorphism: When it's useful)*

</details>

**2.** Why is polymorphism useful when processing a collection of different object types?

- A) The caller can request the same operation from every object, and each object handles it using its own rules.
- B) All objects are converted to the first object's type.
- C) Every object uses the first object's implementation.
- D) The collection automatically creates an implementation for each missing method.

<details>
<summary>Answer</summary>

**A.** With polymorphism, code can loop over a mixed collection and call the same method name on each item — `for p in payments: p.pay(amount)` — while each object's own class supplies the correct behavior. Nothing is converted, coerced to one implementation, or auto-generated. *(Polymorphism: Processing mixed collections)*

</details>

**3.** How does polymorphism help when unit testing code that depends on an external service?

- A) It makes the real service return the same result every time.
- B) It lets a test object provide the same operation and simulate outcomes such as success or a timeout.
- C) It automatically tests every implementation of the operation.
- D) It requires the test to connect to the real service for every outcome.

<details>
<summary>Answer</summary>

**B.** Because the calling code only depends on the shared interface (e.g. `pay()` or `fetch()`), a test double that implements the same method can stand in for the real service and simulate success, failure, or a timeout — without touching the real service or its side effects. *(Polymorphism: Testing with fakes/stubs)*

</details>

**4.** Why should card and UPI payments be able to implement the same `pay()` operation differently?

- A) Because each payment method needs a different name for checkout to identify it.
- B) Because both serve the same purpose, but each may have different fees, validation rules, or processing steps.
- C) Because checkout must calculate each payment method's fees itself.
- D) Because Python requires every child class to override all inherited methods.

<details>
<summary>Answer</summary>

**B.** Card and UPI payments share the same goal ("pay this amount") but differ in mechanics — card payments may add a fee, UPI may not, each may validate differently. Letting each subclass override `pay()` keeps that logic inside the class it belongs to, instead of checkout branching on payment type. *(Polymorphism: Payment example)*

</details>

**5.** When is it reasonable for a payment subclass to inherit `pay()` without overriding it?

- A) When the subclass needs a different payment flow and Python will infer it from the class name.
- B) When the inherited implementation already provides the behavior that the subclass needs.
- C) When checkout passes a different amount to the subclass.
- D) When another subclass already overrides `pay()`.

<details>
<summary>Answer</summary>

**B.** Overriding is only needed when a subclass's behavior must differ from the parent's. If the parent's `pay()` already does exactly what the subclass needs — as with `CashPayment`, which has no fee or extra validation — it can simply inherit the parent's method unchanged; Python never infers behavior from a class name, and other subclasses' overrides don't affect this one. *(Polymorphism: Payment example — inheriting unchanged)*

</details>

---

# Numerical MCQs (by Syllabus Module)

> Everything above this point is the original conceptual quiz (OOP definitions, polymorphism reasoning, etc.) and is left untouched. The questions below are **new, original, numerical** MCQs — concrete code traces, counts, and calculations — added to cover every module of this subject's `syllabus.txt`, since the conceptual questions above don't count toward a "numerical MCQ" target. As with the other subjects in this set, these are original exam-style questions, not drawn from a citable past-paper archive. Module 7 (data structures overview) is intentionally kept light here — the dedicated `data structure/mcq.md` file in this repo already covers that ground in depth.

## Module 1: Programming Fundamentals

**M1.1.** Operator precedence. What is the value of `x` after `x = 2 + 3 * 4 - 6 / 2;` (standard precedence: `*`/`/` before `+`/`-`, left-to-right among equal precedence; `6/2` divides evenly)?

A. 7
B. 9
C. 11
D. 13

<details>
<summary>Answer</summary>

**C — 11.** Operator precedence determines the order sub-expressions are evaluated in a mixed arithmetic expression: multiplication/division bind tighter than addition/subtraction, and operators of equal precedence group left-to-right.

Formula: evaluate `*`/`/` terms first, then combine with `+`/`-` left to right.

| Step | Sub-expression | Result |
|---|---|---|
| 1 | `3 * 4` | 12 |
| 2 | `6 / 2` | 3 |
| 3 | `2 + 12 - 3` | 11 |

Final answer: `x = 11`.

</details>

**M1.2.** Pre/post-increment trace. `int x = 5; int y = x++ + ++x;` (C/Java semantics). What are the final values of `x` and `y`?

A. x=7, y=12
B. x=7, y=13
C. x=6, y=11
D. x=7, y=11

<details>
<summary>Answer</summary>

**A.** Pre- and post-increment differ in *when* the increment happens relative to the value used in the expression: post-increment (`x++`) yields the old value then increments; pre-increment (`++x`) increments first then yields the new value.

Formula: `y = (x++) + (++x)`, tracking `x` after each step.

| Step | Expression | Value used | x after |
|---|---|---|---|
| 1 | `x++` | 5 (old value) | 6 |
| 2 | `++x` | 7 (new value) | 7 |
| 3 | `y = 5 + 7` | 12 | 7 |

Final answer: `x = 7`, `y = 12`.

</details>

**M1.3.** Integer division and modulo. Using C/Java-style truncating integer arithmetic, what are `17 / 5` and `17 % 5`?

A. 3, 2
B. 3, 3
C. 4, 2
D. 3, 1

<details>
<summary>Answer</summary>

**A.** Integer division in C/Java-style languages truncates toward zero (drops the fractional part), and `%` returns the remainder consistent with that truncated quotient, satisfying `a = (a/b)*b + (a%b)`.

Formula: `17 / 5` (truncated) and `17 % 5 = 17 − 5×(17/5)`.

| Step | Calculation | Result |
|---|---|---|
| 1 | `17 / 5` (truncated) | 3 |
| 2 | `5 × 3` | 15 |
| 3 | `17 − 15` | 2 |

Final answer: `17 / 5 = 3`, `17 % 5 = 2`.

</details>

**M1.4.** Short-circuit evaluation. With `a = 0`, evaluating `(a != 0) && (10/a > 1)` using short-circuit `&&`: how many sub-expressions are actually evaluated, and does this throw a division-by-zero error?

A. 1 evaluated; no error
B. 2 evaluated; error thrown
C. 2 evaluated; no error
D. 1 evaluated; error thrown

<details>
<summary>Answer</summary>

**A.** Short-circuit evaluation means `&&` stops as soon as the left operand is `false`, since the overall result is already determined — the right operand is never evaluated, which is exactly the idiom used to guard risky operations (like division) behind a safety check.

Formula: `(a != 0) && (10/a > 1)`, left operand decides whether the right one runs.

Step 1 → Step 2 → Result: Evaluate `a != 0` → `false` (since `a = 0`) → `&&` short-circuits, `10/a` is skipped, no error, 1 sub-expression evaluated.

Final answer: 1 sub-expression evaluated; no error thrown.

</details>

**M1.5.** For-loop trace with a step. `for (int i = 10; i > 0; i -= 3) { count++; }`, starting `count = 0`. What is the final value of `count`?

A. 3
B. 4
C. 5
D. 10

<details>
<summary>Answer</summary>

**B — 4.** A `for` loop with a step runs its body once for every value the loop variable takes while the condition holds, so counting iterations means tracing the variable through each step until the condition fails.

Formula: `i = 10; i > 0; i -= 3` — list the values of `i` that satisfy `i > 0`.

| Iteration | i (before check) | i > 0? | count after |
|---|---|---|---|
| 1 | 10 | yes | 1 |
| 2 | 7 | yes | 2 |
| 3 | 4 | yes | 3 |
| 4 | 1 | yes | 4 |
| 5 | −2 | no — loop ends | 4 |

Final answer: `count = 4`.

</details>

**M1.6.** Variable shadowing and scope. A global variable `x = 10`. A function `f()` declares its own local variable `x = 5` and returns `x + 1` (no `global`/`nonlocal` keyword used). What does `f()` return, and what is the global `x` afterward?

A. Returns 6; global x stays 10
B. Returns 6; global x becomes 6
C. Returns 11; global x stays 10
D. Returns 11; global x becomes 11

<details>
<summary>Answer</summary>

**A.** Variable shadowing: when a function declares a local variable with the same name as a global one, every reference to that name inside the function resolves to the local copy, and the global variable is left completely untouched unless explicitly declared `global`/`nonlocal`.

Formula: `f()` returns its local `x + 1`; the global `x` is a separate variable.

Step 1 → Step 2 → Result: Local `x = 5` (shadows global) → `f()` returns `5 + 1 = 6` → global `x` never referenced, stays `10`.

Final answer: `f()` returns `6`; global `x` stays `10`.

</details>

**M1.7.** Array indexing. `arr = [4, 8, 15, 16, 23, 42]` (0-indexed, length 6). What is `arr[2] + arr[len(arr)-1]`?

A. 38
B. 57
C. 65
D. 73

<details>
<summary>Answer</summary>

**B — 57.** Array indexing retrieves an element by its position; with 0-based indexing, the last valid index of an array of length `n` is `n−1`, which is the standard way to reach the final element.

Formula: `arr[2] + arr[len(arr)-1]`.

| Step | Expression | Value |
|---|---|---|
| 1 | `arr[2]` | 15 |
| 2 | `len(arr)-1 = 6-1 = 5` → `arr[5]` | 42 |
| 3 | `15 + 42` | 57 |

Final answer: `57`.

</details>

**M1.8.** String slicing. `s = "abcdefgh"` (length 8, 0-indexed). What does `s[2:6]` produce (Python-style: start inclusive, end exclusive), and what is its length?

A. "cdef", length 4
B. "cdefg", length 5
C. "bcde", length 4
D. "cdefgh", length 6

<details>
<summary>Answer</summary>

**A.** String slicing extracts a sub-range of characters; with Python-style `[start:end]` semantics, the start index is included and the end index is excluded, so the slice contains `end − start` characters.

Formula: `s[2:6]` on `s = "abcdefgh"`.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Char | a | b | c | d | e | f | g | h |

Selected range (indices 2–5): `c, d, e, f` → `"cdef"`, length `6 − 2 = 4`.

Final answer: `"cdef"`, length 4.

</details>

**M1.9.** Recursive call count. `f(n)` calls itself as `f(n-1)` and `f(n-2)` whenever `n > 1`; it returns immediately (just 1 call, no further recursion) when `n ≤ 1`. How many total calls (including the initial one) does `f(4)` make?

A. 5
B. 7
C. 9
D. 15

<details>
<summary>Answer</summary>

**C — 9.** This is a tree-recursion branching pattern (like a simplified Fibonacci call tree): each call that doesn't hit the base case spawns 2 more calls, so the total call count satisfies a recurrence built from smaller sub-calls, plus 1 for itself.

Formula: `C(n) = 1 + C(n-1) + C(n-2)` for `n > 1`, with `C(0) = C(1) = 1`.

| n | C(n) calculation | C(n) |
|---|---|---|
| 0 | base case | 1 |
| 1 | base case | 1 |
| 2 | `1 + C(1) + C(0) = 1+1+1` | 3 |
| 3 | `1 + C(2) + C(1) = 1+3+1` | 5 |
| 4 | `1 + C(3) + C(2) = 1+5+3` | 9 |

Final answer: `f(4)` makes `9` total calls.

</details>

**M1.10.** Type-cast truncation. Using C-style casting (truncation toward zero, not floor), what is `(int)7.9 + (int)(-7.9)`?

A. −1
B. 0
C. 1
D. 15

<details>
<summary>Answer</summary>

**B — 0.** Truncating casts (C-style) convert a float to an int by discarding the fractional part toward zero — not rounding, and not flooring — so a negative value truncates up toward zero while a positive value truncates down toward zero.

Formula: `(int)7.9 + (int)(-7.9)` under truncation-toward-zero.

| Step | Expression | Truncation rule | Result |
|---|---|---|---|
| 1 | `(int)7.9` | drop `.9` | 7 |
| 2 | `(int)(-7.9)` | drop `.9` toward zero (not floor, which would give −8) | −7 |
| 3 | `7 + (-7)` | sum | 0 |

Final answer: `0`.

</details>

---

## Module 2: Object-Oriented Programming (OOP) Core Concepts

**M2.1.** Field memory across objects. A `Point` class has 2 instance fields (`x`, `y`), each a 4-byte int — 8 bytes of field data per object (ignoring header/padding overhead). Creating 1,000 `Point` objects consumes how many total bytes of field data?

A. 2,000
B. 8,000
C. 16,000
D. 1,000

<details>
<summary>Answer</summary>

**B — 8,000.** Each object instance gets its own independent copy of every instance field — fields are never shared between objects — so total memory scales linearly with the number of objects created.

Formula: `total bytes = number of objects × bytes per object`.

| Quantity | Value |
|---|---|
| Fields per object | 2 (`x`, `y`) |
| Bytes per field | 4 |
| Bytes per object | 2 × 4 = 8 |
| Objects created | 1,000 |
| Total bytes | 1,000 × 8 = 8,000 |

Final answer: `8,000` bytes.

</details>

**M2.2.** Constructor overload resolution. A class defines `Box()`, `Box(int size)`, and `Box(int length, int width)`. How many of these 3 constructors could match a call `new Box(5)` (exactly 1 int argument)?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**B — 1.** Constructor overload resolution picks the constructor whose parameter list matches the number (and type) of arguments supplied at the call site; a call binds to exactly one overload, chosen at compile time.

Formula: match argument count/types of `new Box(5)` against each constructor's signature.

| Constructor | Parameters | Matches `Box(5)`? |
|---|---|---|
| `Box()` | none | No (0 args needed, 1 given) |
| `Box(int size)` | 1 int | Yes |
| `Box(int length, int width)` | 2 ints | No (2 args needed, 1 given) |

Final answer: `1` constructor matches.

</details>

**M2.3.** Diamond inheritance — no override. Class `D` inherits from both `B` and `C`, which both inherit from `A`. `A` defines `m()`; **neither** `B` nor `C` overrides it. How many distinct implementations of `m()` actually exist for `D` to use?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**A — 1.** In diamond inheritance, if no subclass along either path overrides the inherited method, there is only ever the original base-class implementation to find — both inheritance paths lead back to the same single method body, so there's no ambiguity. (Diamond inheritance only becomes ambiguous when multiple paths provide *conflicting* implementations — see the next question.)

Formula: count distinct method bodies reachable by `D`.

| Class | Overrides `m()`? | Implementation available |
|---|---|---|
| A | defines `m()` | A's version |
| B | no | (uses A's version) |
| C | no | (uses A's version) |
| D | — | only A's version exists |

Final answer: `1` distinct implementation.

</details>

**M2.4.** Diamond inheritance — conflicting overrides. Same diamond (`D` from `B, C`; both from `A`). This time, **both** `B` and `C` override `m()` with different implementations. How many candidate implementations of `m()` must `D` now choose between?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** When multiple intermediate classes in a diamond hierarchy each override the same method differently, both overridden versions reach the bottom class through separate inheritance paths with no inherent priority between them — this is the classic diamond-inheritance ambiguity problem (which is why many languages either forbid multiple inheritance of implementation, like Java pre-default-methods, or require explicit disambiguation, like C++'s virtual inheritance or explicit scope resolution).

Formula: count distinct overriding implementations reachable by `D`.

| Class | Overrides `m()`? | Implementation |
|---|---|---|
| B | yes | B's version |
| C | yes | C's version |
| D | inherits both paths | 2 candidates, ambiguous |

Final answer: `2` candidate implementations (ambiguous).

</details>

**M2.5.** Encapsulation — getter interface size. A class has 5 private fields, each exposed through exactly 1 public getter (no setters, read-only). How many public methods does the class's interface expose for these fields?

A. 0
B. 1
C. 5
D. 10

<details>
<summary>Answer</summary>

**C — 5.** Encapsulation exposes controlled access to private data through accessor methods; a read-only design (getters only, no setters) still adds one public method per field to the class's public interface.

Formula: `public methods = getters per field × number of fields`.

| Field | Getter | Setter |
|---|---|---|
| Field 1–5 (private) | 1 each | 0 (read-only) |
| Total | 5 | 0 |

Final answer: `5` public methods.

</details>

**M2.6.** Polymorphic dispatch count. A list holds 3 `Shape` objects — a `Circle`, a `Square`, and a `Triangle` — each overriding `area()` differently. A loop calls `shape.area()` once per object. How many *different* method implementations actually execute across the 3 calls?

A. 1
B. 2
C. 3
D. 9

<details>
<summary>Answer</summary>

**C — 3.** Runtime (dynamic) polymorphism resolves each method call to the *actual* object's own class at the moment of the call, not a shared/compile-time type — so a loop over mixed subtypes executes each one's distinct override.

Formula: count distinct `area()` bodies invoked across the loop.

| Object | Overrides `area()`? | Implementation run |
|---|---|---|
| Circle | yes | Circle's `area()` |
| Square | yes | Square's `area()` |
| Triangle | yes | Triangle's `area()` |

Final answer: `3` different implementations execute, once each.

</details>

---

## Module 3: OOP Design Principles

**M3.1.** Coupling comparison. Class `A` directly references (calls methods on) 6 other classes. Class `B` directly references only 2 (via dependency injection/interfaces). Which has higher coupling, and by how many direct dependencies?

A. A, by 4
B. B, by 4
C. A, by 6
D. They are equal

<details>
<summary>Answer</summary>

**A — A, by 4.** Coupling measures how many other classes a given class directly depends on; higher coupling means more classes must be understood and updated together whenever a dependency changes, which is why design principles favor reducing direct dependencies (e.g., via interfaces/DI).

Formula: `difference = dependencies(A) − dependencies(B)`.

| Class | Direct dependencies |
|---|---|
| A | 6 |
| B | 2 |
| Difference | 6 − 2 = 4 |

Final answer: `A` has higher coupling, by `4` dependencies.

</details>

**M3.2.** Access modifier visibility count. A class has 10 fields: 4 `private`, 3 `protected`, 2 `public`, 1 default/package-private. Using standard Java visibility rules, how many of these 10 are directly accessible from a **subclass in a different package**?

A. 2
B. 3
C. 5
D. 7

<details>
<summary>Answer</summary>

**C — 5.** Java's access modifiers define a hierarchy of visibility: `private` (same class only), default/package-private (same package only), `protected` (same package + subclasses anywhere), and `public` (everywhere) — a subclass in a different package only gets through on `protected` and `public`.

Formula: sum fields visible to a subclass in a different package.

| Modifier | Count | Visible to subclass in different package? | Contributes |
|---|---|---|---|
| private | 4 | No | 0 |
| default/package-private | 1 | No (different package) | 0 |
| protected | 3 | Yes | 3 |
| public | 2 | Yes | 2 |
| **Total** | 10 | — | **5** |

Final answer: `5` fields accessible.

</details>

**M3.3.** Single Responsibility Principle — split count. A class has 8 public methods: an audit finds 5 relate to "order processing" and 3 to an unrelated "email notification" responsibility. Splitting the class per SRP into 2 classes, how many methods go to each?

A. 5 and 3
B. 4 and 4
C. 6 and 2
D. 8 and 0

<details>
<summary>Answer</summary>

**A — 5 and 3.** The Single Responsibility Principle says a class should have only one reason to change; splitting a class means grouping its methods by the responsibility (reason to change) they serve, so the audit's grouping directly becomes the split.

Formula: methods per responsibility, as identified by the audit.

| Responsibility | Methods |
|---|---|
| Order processing | 5 |
| Email notification | 3 |
| **Total** | 8 |

Final answer: `5` methods to one class, `3` to the other.

</details>

**M3.4.** Composition — object count. Using composition, a `Car` class *has-a* `Engine` object (1 per `Car`). Creating 50 `Car` objects (each with its own `Engine`) results in how many total `Engine` objects?

A. 1
B. 50
C. 51
D. 100

<details>
<summary>Answer</summary>

**B — 50.** Composition ("has-a") creates a genuinely separate, owned sub-object per container instance — unlike inheritance, which shares a class *definition* rather than allocating a new object — so each container gets its own independent contained object.

Formula: `total Engine objects = number of Car objects × Engines per Car`.

| Quantity | Value |
|---|---|
| Cars created | 50 |
| Engines per Car | 1 |
| Total Engines | 50 × 1 = 50 |

Final answer: `50` `Engine` objects.

</details>

---

## Module 4: Constructors, Destructors, and Object Lifecycle

**M4.1.** Constructor chaining count. Class `C extends B extends A`. Each subclass constructor implicitly calls its parent's constructor first. Instantiating `new C()` runs how many constructors in total, and in what order?

A. 3; A → B → C
B. 3; C → B → A
C. 1; just C
D. 2; A → C (skipping B)

<details>
<summary>Answer</summary>

**A.** Constructor chaining guarantees that a subclass's parent is fully initialized before the subclass's own constructor body runs, since the implicit (or explicit `super()`) call to the parent constructor always executes first — this propagates all the way up to the root of the hierarchy.

Formula: chain order runs root-to-leaf: `A → B → C`.

| Step | Constructor running | Why |
|---|---|---|
| 1 | `A()` | Root ancestor, no further parent |
| 2 | `B()` | Calls `A()` first, then runs own body |
| 3 | `C()` | Calls `B()` first, then runs own body |

Final answer: `3` constructors run, in order `A → B → C`.

</details>

**M4.2.** Constructor + helper call count. Creating 10 instances of a class whose constructor calls 1 helper method once per construction. How many total constructor executions and helper-method calls occur?

A. 10 and 10
B. 10 and 1
C. 1 and 10
D. 20 and 20

<details>
<summary>Answer</summary>

**A — 10 and 10.** Each object creation triggers exactly one execution of its class's constructor; any method that constructor calls internally — like a helper — runs once per construction too, since nothing here loops or batches calls.

Formula: `total calls = number of objects × calls per construction`.

| Quantity | Per object | × 10 objects |
|---|---|---|
| Constructor executions | 1 | 10 |
| Helper-method calls | 1 | 10 |

Final answer: `10` constructor executions, `10` helper calls.

</details>

**M4.3.** Static field shared state. A class has a static field `count = 0`, incremented by 1 in the constructor on every instantiation (nothing else modifies it). After creating 7 instances, what is `count`, and is this value the same when read via any of the 7 instances?

A. 7; same for all instances
B. 7; different per instance
C. 1; same for all instances
D. 0; same for all instances

<details>
<summary>Answer</summary>

**A.** A `static` field belongs to the class itself, not to any individual instance — there is exactly one shared copy in memory, so every construction that modifies it (and every instance that reads it) is operating on that same single value.

Formula: `count` after `n` constructions, each incrementing the one shared field by 1.

| Construction # | Shared `count` after |
|---|---|
| 1 | 1 |
| 2 | 2 |
| ... | ... |
| 7 | 7 |

Final answer: `count = 7`, identical when read from any of the 7 instances.

</details>

**M4.4.** Instance vs. static field trace. A class has an **instance** field `id = ++staticCounter` (set at construction) and a **static** field `totalCreated`, incremented identically. After creating 5 objects in sequence, what are their `id` values (in creation order), and the final `totalCreated`?

A. ids 1–5; total = 5
B. ids 0–4; total = 5
C. ids 1–5; total = 1
D. all ids = 5; total = 5

<details>
<summary>Answer</summary>

**A.** This mixes a static field (one shared copy, used here to generate sequential IDs) with an instance field (`id`, one independent copy per object that captures the counter's value *at the time of construction*) — pre-increment means the counter is bumped before being read/assigned.

Formula: `id = ++staticCounter` (pre-increment: increment, then use), applied at each construction.

| Object # | staticCounter before | ++staticCounter (new value) | id assigned | totalCreated after |
|---|---|---|---|---|
| 1 | 0 | 1 | 1 | 1 |
| 2 | 1 | 2 | 2 | 2 |
| 3 | 2 | 3 | 3 | 3 |
| 4 | 3 | 4 | 4 | 4 |
| 5 | 4 | 5 | 5 | 5 |

Final answer: ids `1–5` in creation order; `totalCreated = 5`.

</details>

**M4.5.** Destructor/cleanup call count. A function creates 100 local objects of a class with a destructor, none returned or stored elsewhere. In a language with deterministic destructors (C++-style stack semantics), how many destructor calls happen when the function returns?

A. 0
B. 1
C. 99
D. 100

<details>
<summary>Answer</summary>

**D — 100.** In languages with deterministic (stack-based, non-GC) destruction, every local object's destructor runs automatically when that object goes out of scope — there's no "escape hatch" for an object that was never returned or stored elsewhere.

Formula: `destructor calls = number of local objects that go out of scope`.

| Quantity | Value |
|---|---|
| Local objects created | 100 |
| Objects returned/stored (escaped scope) | 0 |
| Objects destroyed on function return | 100 |

Final answer: `100` destructor calls.

</details>

**M4.6.** Copy constructor independence. `original.value = 42`. A (deep) copy constructor creates `copy` from `original`. `copy.value` is then changed to `99`. What is `original.value` afterward?

A. 42
B. 99
C. 0
D. 141

<details>
<summary>Answer</summary>

**A — 42, unchanged.** A (deep) copy constructor builds a fully independent object with its own copies of the data — not a reference to the same object — so mutating the copy afterward cannot possibly reach back and change the original.

Formula: independence check — does a write to `copy.value` alias `original.value`?

Step 1 → Step 2 → Result: `original.value = 42` → deep copy constructor creates `copy` as an independent object → `copy.value` set to `99` affects only `copy`; `original.value` remains `42`.

Final answer: `original.value = 42` (unaffected).

</details>

**M4.7.** Shallow copy — shared reference effect. A class has 3 primitive fields and 1 reference field pointing to a 10-element array. A **shallow** copy shares that same array reference. If the array's 3rd element is modified through the copy, how many objects are affected by this one change?

A. Only the copy
B. Only the original
C. Both (they share the same underlying array)
D. Neither

<details>
<summary>Answer</summary>

**C — both.** A shallow copy duplicates only the reference *value* (the pointer/address) stored in the field — it does not clone the object that reference points to — so both the original and the copy end up pointing at the exact same underlying array in memory.

Formula: shallow copy duplicates the pointer, not the pointee.

| Field copied | What's duplicated | Shared after copy? |
|---|---|---|
| 3 primitive fields | the actual values | No — independent copies |
| 1 reference field (array) | only the pointer | Yes — both point to same array |

Final answer: both objects are affected, since they share the same underlying array (contrast with the deep copy in M4.6).

</details>

**M4.8.** Static field shared across subclasses. A base class has static field `instanceCount`, incremented in its constructor. A subclass adds no static field of its own and inherits the same one; each subclass construction implicitly calls the base constructor too. After creating 3 base-class objects and 4 subclass objects, what is `instanceCount`?

A. 3
B. 4
C. 7
D. 12

<details>
<summary>Answer</summary>

**C — 7.** A `static` field has one copy shared across the base class *and every subclass that inherits it* — and since constructor chaining means every subclass construction also runs the base constructor, both base-class and subclass instantiations increment that same single counter.

Formula: `instanceCount = (base-class constructions) + (subclass constructions)`.

| Source | Constructions | Increments to shared field |
|---|---|---|
| Base-class objects | 3 | 3 |
| Subclass objects (each also runs base constructor) | 4 | 4 |
| **Total** | 7 | **7** |

Final answer: `instanceCount = 7`.

</details>

**M4.9.** Reference counting — collection eligibility. An object is referenced by 3 different variables. 2 are reassigned elsewhere (or set to null), leaving 1. Under reference-counting garbage collection, is this object eligible for collection, and how many live references remain?

A. Not eligible; 1 reference remains
B. Eligible; 0 remain
C. Eligible; 1 remains
D. Not eligible; 3 remain

<details>
<summary>Answer</summary>

**A.** Reference-counting garbage collection tracks how many live references point to an object and only reclaims it once that count reaches exactly zero — as long as at least one reference remains, the object is still reachable and must be kept alive.

Formula: `eligible for collection ⟺ reference count == 0`.

| Step | References | Count |
|---|---|---|
| Start | 3 variables reference the object | 3 |
| 2 reassigned/nulled | 2 removed | 3 − 2 = 1 |
| Eligibility check | count ≠ 0 | Not eligible |

Final answer: not eligible; `1` reference remains.

</details>

---

## Module 5: Exception Handling

**M5.1.** Try/catch/finally execution trace. `try { print('A'); throw new Exception(); } catch (Exception e) { print('B'); } finally { print('C'); }`. What is the output, and how many of the 3 print statements execute?

A. "ABC"; all 3 execute
B. "AC"; 2 execute
C. "AB"; 2 execute
D. "A"; 1 executes

<details>
<summary>Answer</summary>

**A.** `try`/`catch`/`finally` guarantees two things: a matching `catch` runs when an exception is thrown inside `try`, and `finally` runs *unconditionally* afterward — whether or not an exception occurred, and whether or not it was caught — making it the standard place for cleanup code.

Formula: trace execution order through `try → catch → finally`.

| Step | Block | Action | Output so far |
|---|---|---|---|
| 1 | try | `print('A')`, then throws | "A" |
| 2 | catch (matches) | `print('B')` | "AB" |
| 3 | finally (always runs) | `print('C')` | "ABC" |

Final answer: output `"ABC"`; all 3 print statements execute.

</details>

**M5.2.** Finally overriding a return (classic gotcha). `try { return 1; } finally { return 2; }` — what value does this function actually return?

A. 1
B. 2
C. 3
D. This is a compile error

<details>
<summary>Answer</summary>

**B — 2.** A `return` statement inside `finally` unconditionally overrides any pending return value (or even a pending, uncaught exception!) from the `try`/`catch` blocks, because `finally` always gets the last word on how the method actually exits — this is a well-documented gotcha across Java/C#/Python.

Formula: whichever `return` executes *last*, in `finally`, wins.

Step 1 → Step 2 → Result: `try` sets up a pending return of `1` → `finally` executes its own `return 2`, which discards the pending value → method returns `2`.

Final answer: the function returns `2` (not `1`).

</details>

**M5.3.** Multiple catch blocks — first match wins. `try { throw new NullPointerException(); } catch (ArithmeticException e) { print('A'); } catch (NullPointerException e) { print('B'); } catch (Exception e) { print('C'); }`. Catch blocks are checked in order; which prints, and how many are checked before the match is found?

A. 'B' printed; 2 checked
B. 'B' printed; 1 checked
C. 'C' printed; 3 checked
D. 'A' printed; 1 checked

<details>
<summary>Answer</summary>

**A.** Multiple `catch` blocks are checked top-to-bottom in source order; the first block whose declared exception type matches the thrown object's actual type (or a supertype of it) runs, and the rest are skipped — matching requires an exact or supertype match, not just "being an exception."

Formula: check each `catch` in order until a type match is found.

| Catch block checked | Declared type | Matches `NullPointerException`? | Outcome |
|---|---|---|---|
| 1st | `ArithmeticException` | No | Skipped |
| 2nd | `NullPointerException` | Yes | Runs — prints `'B'` |
| 3rd | `Exception` | (never reached) | Not checked |

Final answer: `'B'` is printed; `2` catch blocks were checked before the match.

</details>

**M5.4.** Exception propagation — stack unwinding count. `f()` calls `g()` calls `h()`. `h()` throws with no try/catch in `h()` or `g()`; it's finally caught in `f()`. How many stack frames (`g` and `h`) are unwound before the exception is caught?

A. 1
B. 2
C. 3
D. 0

<details>
<summary>Answer</summary>

**B — 2.** When an exception has no matching handler in the current function, the runtime "unwinds" that function's stack frame (discarding it) and re-raises the exception in the caller — this repeats up the call chain until a frame with a matching `catch` is found, which does not itself unwind.

Formula: count frames between the throw site and the catching frame, exclusive of the catcher.

| Frame | Has try/catch for this exception? | Outcome |
|---|---|---|
| `h()` (throws) | No | Unwound |
| `g()` (calls h) | No | Unwound |
| `f()` (calls g) | Yes | Catches — does not unwind |

Final answer: `2` stack frames (`g` and `h`) are unwound before `f()` catches it.

</details>

**M5.5.** Catching a base exception type. A custom hierarchy: `AppException` (base) ← `ValidationException` ← `FieldRequiredException` (3 levels). A single catch block catches `AppException`. How many of these 3 types would it successfully catch if thrown?

A. 1
B. 2
C. 3
D. 0

<details>
<summary>Answer</summary>

**C — 3.** Exception handling matches polymorphically: a `catch` block declared for a base exception type also matches any object whose actual class is a *subclass* of that type, because a subclass instance "is-a" instance of its ancestor types too.

Formula: a `catch(AppException e)` matches any type `T` where `T` is `AppException` or a subclass of it.

| Thrown type | Is it `AppException` or a subclass? | Caught by `catch(AppException)`? |
|---|---|---|
| `AppException` | itself | Yes |
| `ValidationException` | subclass of `AppException` | Yes |
| `FieldRequiredException` | subclass of `ValidationException`, which is a subclass of `AppException` | Yes |

Final answer: all `3` types would be caught.

</details>

**M5.6.** Guaranteed resource cleanup count. A method opens 3 resources in sequence, each wrapped in its own try-with-resources (or try/finally). An exception occurs after all 3 are open but before any explicit close call. How many resources are still guaranteed to be closed properly?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**D — 3.** Try-with-resources (or an equivalent `finally`-based pattern) ties a resource's cleanup to the enclosing block's exit, *regardless* of whether that exit is normal or triggered by an exception — so every resource that was successfully opened is guaranteed to be closed.

Formula: cleanup guarantee applies independently to each of the `n` opened resources.

| Resource | Opened? | Exception interrupts before explicit close? | Still closed by try-with-resources? |
|---|---|---|---|
| 1 | Yes | Yes | Yes |
| 2 | Yes | Yes | Yes |
| 3 | Yes | Yes | Yes |

Final answer: all `3` resources are still guaranteed to be closed.

</details>

**M5.7.** Nested try/catch — type mismatch. An outer try/catch wraps an inner try/catch. The inner `try` throws a type that only the **outer** catch matches (not the inner one). Does the inner catch run, and which catch ultimately handles it?

A. Inner doesn't run; outer handles it
B. Inner runs; outer also runs
C. Inner runs; outer doesn't
D. Neither runs; the program crashes

<details>
<summary>Answer</summary>

**A.** A `catch` block only intercepts exceptions whose type matches (or is a supertype of) its declared type — if the thrown type doesn't match the inner catch, the inner catch is skipped entirely and the exception keeps propagating outward until it finds a matching handler, here the outer one.

Formula: match thrown type against each enclosing `catch`, innermost first.

| Handler checked | Declared type matches thrown type? | Runs? |
|---|---|---|
| Inner catch | No | Skipped |
| Outer catch | Yes | Runs — handles it |

Final answer: the inner catch does not run; the outer catch handles it.

</details>

**M5.8.** Finally runs unconditionally. `try { print('X'); } finally { print('Y'); }` — no exception is thrown, and there's no catch block at all. What is the output?

A. "XY"
B. "X" (Y is skipped since nothing was thrown)
C. "Y" (X is skipped)
D. "XY", but only if an exception occurs

<details>
<summary>Answer</summary>

**A — "XY".** `finally` is unconditional cleanup: it executes after the `try` block finishes, whether that happens normally or via an exception, and *even if there is no `catch` block at all* — its execution is tied to the `try`, not to whether an exception occurred.

Formula: trace execution order through `try → finally` (no exception, no catch).

| Step | Block | Action | Output so far |
|---|---|---|---|
| 1 | try | `print('X')`, completes normally | "X" |
| 2 | finally (always runs) | `print('Y')` | "XY" |

Final answer: output `"XY"`.

</details>

---

## Module 6: Generics/Templates and Collections

**M6.1.** List operation trace. Starting empty: `append(5)`, `append(10)`, `append(15)`, `remove(10)`, `append(20)`, `insert(1, 99)`. What is the final list and its length?

A. [5, 99, 15, 20], length 4
B. [5, 15, 20, 99], length 4
C. [5, 99, 15, 20], length 5
D. [99, 5, 15, 20], length 4

<details>
<summary>Answer</summary>

**A.** List operations like `append`, `remove` (by value), and `insert` (at index) each mutate the list's contents and length in a well-defined, order-sensitive way — tracing them step by step through the sequence of operations is the reliable way to get the final state right.

Formula: apply each operation in order, updating the list.

| Step | Operation | List after |
|---|---|---|
| 1 | `append(5)` | [5] |
| 2 | `append(10)` | [5, 10] |
| 3 | `append(15)` | [5, 10, 15] |
| 4 | `remove(10)` | [5, 15] |
| 5 | `append(20)` | [5, 15, 20] |
| 6 | `insert(1, 99)` | [5, 99, 15, 20] |

Final answer: `[5, 99, 15, 20]`, length `4`.

</details>

**M6.2.** Set union and intersection size. `A = {1,2,3,4,5}` (size 5). `B = {4,5,6,7}` (size 4). What are `|A∪B|` and `|A∩B|`?

A. 7, 2
B. 9, 2
C. 7, 4
D. 5, 2

<details>
<summary>Answer</summary>

**A.** Set union (`A∪B`) collects every element in either set with no duplicates, while intersection (`A∩B`) collects only elements common to both; the inclusion-exclusion formula relates their sizes by subtracting the double-counted overlap.

Formula: `|A∪B| = |A| + |B| − |A∩B|`.

| Quantity | Value |
|---|---|
| `A∩B` (common elements) | {4, 5} → size 2 |
| `|A|` | 5 |
| `|B|` | 4 |
| `|A∪B| = 5 + 4 − 2` | 7 |

Final answer: `|A∪B| = 7`, `|A∩B| = 2`.

</details>

**M6.3.** Dictionary operation trace. Starting empty: `d['a']=1`, `d['b']=2`, `d['a']=3` (overwrite), `d['c']=4`, `del d['b']`. What is the final pair count, and `d['a']`?

A. 2 pairs; d['a']=3
B. 3 pairs; d['a']=3
C. 2 pairs; d['a']=1
D. 3 pairs; d['a']=1

<details>
<summary>Answer</summary>

**A.** A dictionary (hash map) stores key-value pairs; assigning to an existing key *overwrites* its value without changing the pair count, while assigning a new key adds a pair and `del` removes one — tracing these operations in order gives the final state.

Formula: apply each operation in order, updating the dictionary.

| Step | Operation | Dictionary after |
|---|---|---|
| 1 | `d['a']=1` | {a:1} |
| 2 | `d['b']=2` | {a:1, b:2} |
| 3 | `d['a']=3` (overwrite) | {a:3, b:2} |
| 4 | `d['c']=4` | {a:3, b:2, c:4} |
| 5 | `del d['b']` | {a:3, c:4} |

Final answer: `2` pairs remain; `d['a'] = 3`.

</details>

**M6.4.** Iterator exhaustion. A list has 6 elements. An iterator's `next()` is called repeatedly until it signals exhaustion (e.g., `StopIteration`). How many successful `next()` calls return a value before the exhaustion signal?

A. 5
B. 6
C. 7
D. 12

<details>
<summary>Answer</summary>

**B — 6.** An iterator produces one value per successful `next()` call, for each element in the underlying collection, and then signals exhaustion (e.g., raises `StopIteration`) on the call *after* the last element — the signal itself doesn't return a value.

Formula: `successful calls = number of elements`; the next call after that signals exhaustion.

| Call # | Element returned | Outcome |
|---|---|---|
| 1–6 | elements 1 through 6 | success |
| 7 | none | exhaustion signal |

Final answer: `6` successful `next()` calls before exhaustion.

</details>

**M6.5.** Generic type erasure. A generic `Stack<T>` is instantiated as `Stack<Integer>` (5 elements pushed) and separately as `Stack<String>` (3 elements pushed). Under type erasure (Java-style — both compile to the same raw `Stack` class at runtime), how many elements does each actually hold, and are their type parameters distinguishable at runtime?

A. 5 and 3; not distinguishable at runtime
B. 5 and 3; distinguishable at runtime
C. 8 total, merged; not distinguishable
D. 0; erasure means the elements are lost

<details>
<summary>Answer</summary>

**A.** Generic type erasure (Java-style) means the compiler uses type parameters like `<Integer>`/`<String>` only to type-check code at compile time; at runtime, all instantiations of a generic class compile down to the same raw class with no stored record of which type parameter was used — but each *instance* still independently manages its own stored elements.

Formula: elements stored ≠ type-parameter information retained.

| Instance | Elements pushed | Elements held at runtime | `<T>` visible at runtime? |
|---|---|---|---|
| `Stack<Integer>` | 5 | 5 | No |
| `Stack<String>` | 3 | 3 | No |

Final answer: `5` and `3` elements respectively; not distinguishable at runtime.

</details>

**M6.6.** Dynamic array (ArrayList-style) resizing. A collection starts at capacity 4, doubling when full. After adding 10 elements one at a time, what is the final capacity?

A. 8
B. 10
C. 12
D. 16

<details>
<summary>Answer</summary>

**D — 16.** A dynamic array (like Java's `ArrayList`) starts with a fixed capacity and, once full, allocates a new backing array at double the size (amortized O(1) doubling) — each resize happens only when an insert would otherwise overflow the current capacity.

Formula: capacity doubles whenever the next insert would exceed it.

| Elements added | Capacity in effect | Resize triggered? |
|---|---|---|
| 1–4 | 4 | — (fills capacity 4) |
| 5th | resize → 8 | Yes, before inserting |
| 5–8 | 8 | — (fills capacity 8) |
| 9th | resize → 16 | Yes, before inserting |
| 9–10 | 16 | — (comfortably fits) |

Final answer: final capacity `16`.

</details>

**M6.7.** Queue (FIFO) operation trace. `enqueue(1)`, `enqueue(2)`, `enqueue(3)`, `dequeue()`, `enqueue(4)`, `dequeue()`. What are the two dequeued values (in order), and what remains in the queue?

A. 1, 2 dequeued; remaining [3, 4]
B. 3, 2 dequeued; remaining [1, 4]
C. 1, 2 dequeued; remaining [2, 3, 4]
D. 2, 1 dequeued; remaining [3, 4]

<details>
<summary>Answer</summary>

**A.** A queue is FIFO (first-in, first-out): `enqueue` adds to the back, `dequeue` removes and returns from the front — so the order values come out matches the order they went in, regardless of other enqueues happening in between.

Formula: apply each operation in order, updating the queue (front on the left).

| Step | Operation | Queue after | Dequeued value |
|---|---|---|---|
| 1 | `enqueue(1)` | [1] | — |
| 2 | `enqueue(2)` | [1, 2] | — |
| 3 | `enqueue(3)` | [1, 2, 3] | — |
| 4 | `dequeue()` | [2, 3] | 1 |
| 5 | `enqueue(4)` | [2, 3, 4] | — |
| 6 | `dequeue()` | [3, 4] | 2 |

Final answer: dequeued in order `1, 2`; remaining `[3, 4]`.

</details>

---

## Module 7: Data Structures Overview

> This module overlaps with the dedicated `data structure/mcq.md` file in this repo, which covers arrays, linked lists, trees, graphs, and hashing in much greater numerical depth. The questions here stay at an introductory "overview" level.

**M7.1.** Array vs. linked-list access cost. An array index access costs a fixed 2 operations (address computation + fetch). A linked-list index access costs `(k+1)` operations for index `k` (k pointer hops + 1 fetch). For `k = 50`, what does each cost, and by how much does the array win?

A. 2 vs. 51; array wins by 49
B. 2 vs. 50; array wins by 48
C. 1 vs. 50; array wins by 49
D. 2 vs. 51; array wins by 51

<details>
<summary>Answer</summary>

**A.** Arrays offer constant-time (`O(1)`) indexed access because the address of any element can be computed directly from the base address and index, while a singly-linked list must walk pointer-by-pointer from the head to reach index `k`, making access cost grow linearly with `k`.

Formula: array cost is fixed; linked-list cost is `k + 1` operations for index `k`.

| Structure | Cost formula | For k=50 |
|---|---|---|
| Array | fixed | 2 |
| Linked list | `k + 1` | 50 + 1 = 51 |
| Difference (array's advantage) | — | 51 − 2 = 49 |

Final answer: array costs `2`, linked list costs `51`; array wins by `49`.

</details>

**M7.2.** Stack trace (overview level). An empty stack: `push(A)`, `push(B)`, `pop()`, `push(C)`, `push(D)`, `pop()`, `pop()`. What are the 3 popped values, in order?

A. B, D, C
B. B, C, D
C. A, B, C
D. D, C, B

<details>
<summary>Answer</summary>

**A.** A stack is LIFO (last-in, first-out): `push` adds to the top, `pop` removes and returns the top element — so the most recently pushed value is always the next one popped, making order tracking essential to get right.

Formula: apply each operation in order, updating the stack (top on the right).

| Step | Operation | Stack after | Popped value |
|---|---|---|---|
| 1 | `push(A)` | [A] | — |
| 2 | `push(B)` | [A, B] | — |
| 3 | `pop()` | [A] | B |
| 4 | `push(C)` | [A, C] | — |
| 5 | `push(D)` | [A, C, D] | — |
| 6 | `pop()` | [A, C] | D |
| 7 | `pop()` | [A] | C |

Final answer: popped in order `B, D, C`.

</details>

**M7.3.** Hashing overview — collision detection. A hash table of size 5 uses `h(k) = k mod 5`. Keys `12, 7, 17` are inserted. Which collide, and at what index?

A. All three collide, at index 2
B. 12 and 7 collide at index 2; 17 is separate
C. No collisions occur
D. 7 and 17 collide at index 1

<details>
<summary>Answer</summary>

**A.** Hashing maps keys to table slots via a hash function; two keys *collide* when the function maps them to the same index, which under modulo hashing happens whenever the keys are congruent modulo the table size (i.e., differ by a multiple of the table size).

Formula: `h(k) = k mod 5` for each key, then group by resulting index.

| Key | h(k) = k mod 5 | Index |
|---|---|---|
| 12 | 12 mod 5 | 2 |
| 7 | 7 mod 5 | 2 |
| 17 | 17 mod 5 | 2 |

Final answer: all three keys collide, at index `2`.

</details>

**M7.4.** Tree overview — node count. A perfect (completely filled) binary tree has 4 levels (root = level 1). How many total nodes does it have?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**C — 15.** A "perfect" binary tree is completely filled at every level; level `i` (root = level 1) holds `2^(i-1)` nodes, so the total node count across `L` levels is a geometric series that sums to `2^L − 1`.

Formula: `total nodes = 2^0 + 2^1 + ... + 2^(L-1) = 2^L − 1`.

| Level | Nodes at this level |
|---|---|
| 1 | 2^0 = 1 |
| 2 | 2^1 = 2 |
| 3 | 2^2 = 4 |
| 4 | 2^3 = 8 |
| **Total** | 1+2+4+8 = **15** (= 2^4 − 1) |

Final answer: `15` total nodes.

</details>

**M7.5.** Choosing the right data structure — scale impact. A program must check membership 100,000 times in a collection of 10,000 items. Compare the worst-case total element-comparisons for an unsorted list (`O(n)` per lookup) versus a hash set (`O(1)` average per lookup).

A. ~1,000,000,000 (list) vs. ~100,000 (hash set)
B. ~10,000 (list) vs. ~100,000 (hash set)
C. ~1,000,000,000 (list) vs. ~10,000 (hash set)
D. ~100,000 (list) vs. ~100,000 (hash set)

<details>
<summary>Answer</summary>

**A.** The choice of data structure directly determines the asymptotic cost of core operations: an unsorted list requires scanning up to every element per membership check (`O(n)`), while a hash set computes a slot directly from the key and checks it in roughly constant time (`O(1)` average) — a gap that compounds dramatically as the number of lookups and items both grow.

Formula: `total comparisons = lookups × cost per lookup`.

| Structure | Cost per lookup (worst case) | Lookups | Total comparisons |
|---|---|---|---|
| Unsorted list | O(n) = 10,000 | 100,000 | 100,000 × 10,000 = 1,000,000,000 |
| Hash set | O(1) ≈ 1 | 100,000 | ≈ 100,000 |

Final answer: `~1,000,000,000` (list) vs. `~100,000` (hash set) — roughly a `10,000×` gap, exactly why "choosing the right data structure" is one of the highest-leverage decisions in programming.

</details>

---

## Module 8: Complexity Awareness While Coding

**M8.1.** Nested-loop duplicate check. Checking for duplicates in a 1,000-element array via a nested loop (`for i: for j>i: if arr[i]==arr[j]`). How many pairwise comparisons does this make in the worst case (no duplicates, loop runs fully)?

A. 499,500
B. 500,000
C. 999,000
D. 1,000,000

<details>
<summary>Answer</summary>

**A — 499,500.** A nested loop that compares every element to every element *after* it (not to itself, and not double-counting pairs) performs exactly `C(n,2)` comparisons — the number of unique pairs choosable from `n` items — regardless of whether any duplicates are actually found.

Formula: `C(n,2) = n(n-1)/2`.

| Quantity | Value |
|---|---|
| n | 1,000 |
| n × (n−1) | 1,000 × 999 = 999,000 |
| ÷ 2 | 999,000 / 2 = 499,500 |

Final answer: `499,500` comparisons.

</details>

**M8.2.** Hash-set duplicate check. Using a hash set instead (insert-and-check each element, `O(1)` average per operation), how many total set operations does the same 1,000-element duplicate check need?

A. 500
B. 1,000
C. 499,500
D. 1,000,000

<details>
<summary>Answer</summary>

**B — 1,000.** A hash set reduces duplicate detection from pairwise comparison to a single insert-and-check per element — since each element is checked against the set (not against every other element individually) and the set itself provides near-constant-time lookup.

Formula: `total operations = 1 insert-and-check per element × number of elements`.

| Quantity | Value |
|---|---|
| Elements | 1,000 |
| Operations per element | 1 |
| Total operations | 1,000 |
| vs. M8.1's nested-loop count (499,500) | ≈ 500× fewer |

Final answer: `1,000` total set operations.

</details>

**M8.3.** Repeated linear search cost. A program looks up each of 200 search keys in an unsorted 5,000-item list, using linear search each time (no caching). What is the total worst-case comparison count across all 200 lookups?

A. 200,000
B. 1,000,000
C. 5,000,000
D. 1,000,200

<details>
<summary>Answer</summary>

**B — 1,000,000.** Repeating a linear search for each of several lookup keys multiplies the per-search worst-case cost by the number of searches, since nothing is cached or indexed between calls — this is the "repeated linear search" anti-pattern that precomputed structures (like M8.4) are designed to avoid.

Formula: `total comparisons = lookups × list size (worst case per lookup)`.

| Quantity | Value |
|---|---|
| Lookups | 200 |
| List size (worst case per lookup) | 5,000 |
| Total comparisons | 200 × 5,000 = 1,000,000 |

Final answer: `1,000,000` total comparisons.

</details>

**M8.4.** Precomputed hash set for repeated lookups. The same 200 lookups instead first build a hash set from the 5,000 items once (5,000 inserts), then do 200 `O(1)`-average lookups. What is the new total operation count, and roughly how much better is this than MCQ M8.3's 1,000,000?

A. 5,200 ops; ~192× better
B. 5,200 ops; ~200× better
C. 5,000 ops; ~200× better
D. 5,200 ops; ~19× better

<details>
<summary>Answer</summary>

**A.** Paying a one-time upfront cost to build a hash set converts each subsequent lookup from `O(n)` (scan the whole list) to `O(1)` average (direct computed access) — amortizing the one-time build cost across all the lookups that follow makes it dramatically cheaper overall when there are many repeated lookups.

Formula: `total ops = one-time inserts + (lookups × O(1) each)`; improvement `= old total / new total`.

| Step | Operation | Count |
|---|---|---|
| 1 | Build hash set (inserts) | 5,000 |
| 2 | Perform lookups | 200 |
| **Total** | — | **5,200** |
| Improvement vs. M8.3 (1,000,000) | 1,000,000 / 5,200 | ≈ 192× |

Final answer: `5,200` total operations; roughly `192×` better than M8.3.

</details>

**M8.5.** Cost of not caching an expensive computation. A function recomputes a 50 ms calculation inside a loop that runs 1,000 times, instead of caching it once. How much time is wasted versus computing it once and caching?

A. 45 s
B. ≈49.95 s
C. 50 s
D. 55 s

<details>
<summary>Answer</summary>

**B — ≈49.95 s.** Recomputing an expensive, side-effect-free result inside a loop instead of caching it once wastes time proportional to `(iterations − 1) × cost per computation` — the first computation is unavoidable either way, but every repeat after that is pure waste.

Formula: `wasted time = (without caching) − (with caching)`.

| Approach | Calculation | Time |
|---|---|---|
| Without caching | 1,000 × 50 ms | 50,000 ms = 50 s |
| With caching | computed once | 50 ms (≈0 s) |
| Wasted | 50,000 − 50 | 49,950 ms ≈ 49.95 s |

Final answer: `≈49.95 s` wasted.

</details>

**M8.6.** Naive string concatenation cost. Building a string by concatenating 1 character at a time, 10,000 times, where each concatenation on an immutable string copies the entire current string (length `i` at step `i`) plus 1 new character. What is the total number of characters copied across all 10,000 concatenations?

A. 10,000
B. 50,000,000
C. 50,005,000
D. 100,000,000

<details>
<summary>Answer</summary>

**C — 50,005,000.** Repeated concatenation onto an immutable string is a classic `O(n²)` trap: each concatenation step must copy the *entire* string built so far (which keeps growing) plus the one new character, so the total copying work across `n` steps is the sum of an arithmetic series, not a simple multiple of `n`.

Formula: `total characters copied = Σ i` for `i = 1` to `n = n(n+1)/2`.

| Quantity | Value |
|---|---|
| n | 10,000 |
| n + 1 | 10,001 |
| n × (n+1) | 10,000 × 10,001 = 100,010,000 |
| ÷ 2 | 100,010,000 / 2 = 50,005,000 |

Final answer: `50,005,000` characters copied in total. This `O(n²)` pattern is exactly why languages with immutable strings provide a mutable buffer type (`StringBuilder`, a list joined at the end, etc.) for building strings in a loop.

</details>

**M8.7.** Refactoring to linear time. Refactoring MCQ M8.6's O(n²) approach (50,005,000 character copies) into an O(n) buffer-based approach (~10,000 character copies total) — roughly how many times fewer character-copy operations does the new approach perform?

A. ~100×
B. ~1,000×
C. ~5,000×
D. ~10,000×

<details>
<summary>Answer</summary>

**C — ~5,000×.** Replacing an `O(n²)` pattern (like M8.6's naive concatenation) with an `O(n)` mutable-buffer approach doesn't just save a constant factor — the speedup itself grows with `n`, because the quadratic approach's cost scales with `n²` while the linear one scales with `n`, so their ratio scales with `n` too.

Formula: `speedup ≈ old operation count / new operation count`.

| Approach | Character copies |
|---|---|
| O(n²) (M8.6) | 50,005,000 |
| O(n) buffer-based | ≈10,000 |
| Ratio | 50,005,000 / 10,000 ≈ 5,000.5 |

Final answer: roughly `~5,000×` fewer operations — a dramatic, memorable illustration of why accidentally-quadratic code becomes catastrophically slow as input size grows, even though it "looks fine" on small inputs.

</details>

---

## Module 9: Design Patterns (Introductory)

**M9.1.** Singleton instance count. A `Singleton` class's `getInstance()` is called 10 times (single-threaded). How many actual instances are ever created?

A. 1
B. 2
C. 9
D. 10

<details>
<summary>Answer</summary>

**A — 1.** The Singleton pattern's defining guarantee is that a class has exactly one instance for the lifetime of the program; `getInstance()` creates that instance only on the first call and returns the same cached instance on every subsequent call, no matter how many times it's invoked.

Formula: `instances created = 1`, regardless of call count (single-threaded, no reset).

| Call # | Instance exists already? | Action |
|---|---|---|
| 1 | No | Create instance |
| 2–10 | Yes | Return existing instance |

Final answer: `1` instance ever created.

</details>

**M9.2.** Factory pattern — creation count. `ShapeFactory.create(type)` is called 15 times: 6 for "circle", 5 for "square", 4 for "triangle". How many total objects are created, and how many distinct classes of object?

A. 15 objects; 3 classes
B. 15 objects; 15 classes
C. 3 objects; 3 classes
D. 15 objects; 1 class

<details>
<summary>Answer</summary>

**A.** The Factory pattern centralizes object creation behind a single creation method; each call still produces exactly one new object (factories don't share or pool instances by default here), but the *variety* of classes produced depends only on how many distinct types were requested.

Formula: `objects created = total factory calls`; `distinct classes = distinct types requested`.

| Type requested | Calls | Class instantiated |
|---|---|---|
| "circle" | 6 | Circle |
| "square" | 5 | Square |
| "triangle" | 4 | Triangle |
| **Total** | **15** | **3 distinct classes** |

Final answer: `15` objects created, across `3` distinct classes.

</details>

**M9.3.** Observer pattern — single notification. A `Subject` has 8 registered `Observer`s. Its state changes once, triggering notification to all of them. How many total `update()` calls occur?

A. 1
B. 8
C. 9
D. 64

<details>
<summary>Answer</summary>

**B — 8.** The Observer pattern notifies every registered observer whenever the subject's state changes — a single state change triggers exactly one `update()` call per observer, not per pair or per combination of observers.

Formula: `update() calls per notification = number of registered observers`.

| Quantity | Value |
|---|---|
| Registered observers | 8 |
| State changes | 1 |
| `update()` calls | 8 × 1 = 8 |

Final answer: `8` total `update()` calls.

</details>

**M9.4.** Observer pattern — multiple events. Using the same 8 observers, the subject's state changes 5 separate times (each triggering a full notification). What is the total number of `update()` calls across all 5 changes?

A. 13
B. 40
C. 45
D. 64

<details>
<summary>Answer</summary>

**B — 40.** Since each state change independently triggers a full notification round to every registered observer, the total call count across multiple changes is simply the per-change cost multiplied by the number of changes — observers don't get "skipped" or batched across separate notifications.

Formula: `total calls = observers × state changes`.

| Quantity | Value |
|---|---|
| Observers | 8 |
| State changes | 5 |
| Total `update()` calls | 8 × 5 = 40 |

Final answer: `40` total `update()` calls.

</details>

**M9.5.** Decorator pattern — layered call count. A base `Coffee` object is wrapped by 3 decorators in sequence (`Milk → Sugar → Whip`, each wrapping the previous). Calling `cost()` on the outermost object triggers a chain down to the base. How many total `cost()` calls occur across this one chain?

A. 1
B. 3
C. 4
D. 7

<details>
<summary>Answer</summary>

**C — 4.** The Decorator pattern wraps an object in layers, where each decorator's method implementation calls the *wrapped* object's same method before (or after) adding its own behavior — so calling the method on the outermost layer triggers a chain of calls, one per layer, down to the innermost base object.

Formula: `total calls in the chain = base object + number of decorators`.

| Layer (outermost to innermost) | Calls `cost()` on |
|---|---|
| Whip (outermost) | Sugar |
| Sugar | Milk |
| Milk | Coffee (base) |
| Coffee (base) | — (returns its own cost) |

Final answer: `4` total `cost()` calls (1 base + 3 decorators).

</details>

**M9.6.** Strategy pattern — even call distribution. A `Sorter` context swaps its `SortStrategy` 3 times during a run of 20 total `sort()` calls, dividing the 20 calls into 4 equal-length segments (before the first swap, and after each of the 3 swaps). How many `sort()` calls does each segment get?

A. 4
B. 5
C. 6
D. 7

<details>
<summary>Answer</summary>

**B — 5.** The Strategy pattern lets a context swap its algorithm at runtime; if a fixed total number of calls is evenly divided across the segments between swaps, each segment's call count is just the total divided by the number of segments.

Formula: `calls per segment = total calls / number of segments`.

| Quantity | Value |
|---|---|
| Total `sort()` calls | 20 |
| Segments (before 1st swap + after each of 3 swaps) | 4 |
| Calls per segment | 20 / 4 = 5 |

Final answer: `5` calls per segment.

</details>

**M9.7.** Adapter pattern — forwarding count. An `Adapter` wraps a legacy `OldPrinter.oldPrint()` method to expose a new `print()` method. A client calls `print()` 12 times on the adapter, which simply forwards each call 1-to-1 (no batching/caching). How many times does `oldPrint()` actually get invoked?

A. 1
B. 6
C. 12
D. 24

<details>
<summary>Answer</summary>

**C — 12.** The Adapter pattern translates calls from a new interface to an old (incompatible) one; a pure pass-through adapter forwards every single call 1-to-1 with no batching, caching, or deduplication, so the number of calls to the wrapped legacy method exactly equals the number of calls made to the adapter.

Formula: `oldPrint() calls = print() calls` (1-to-1 forwarding, no batching).

| Quantity | Value |
|---|---|
| Client calls to `print()` | 12 |
| Forwarding ratio | 1 : 1 |
| Calls to `oldPrint()` | 12 |

Final answer: `12` calls to `oldPrint()`.

</details>

---

## Module 10: Clean Code and Software Craftsmanship

**M10.1.** DRY refactor — lines saved. The same 15-line validation logic is duplicated across 6 functions (90 total duplicated lines). Refactoring into 1 shared 15-line function (with each of the 6 call sites reduced to a 1-line call) — what is the new total line count, and how many lines are saved?

A. 21 lines after; 69 saved
B. 15 lines after; 75 saved
C. 21 lines after; 75 saved
D. 90 lines after; 0 saved

<details>
<summary>Answer</summary>

**A.** DRY ("Don't Repeat Yourself") refactoring extracts duplicated logic into a single shared function; the savings come from replacing every duplicated full copy with a short call site, so the new total is the shared function's size plus one small call per former duplicate.

Formula: `lines after = shared function size + (call sites × lines per call)`; `saved = lines before − lines after`.

| Quantity | Value |
|---|---|
| Lines before (6 × 15) | 90 |
| Shared function (written once) | 15 |
| Call sites (6 × 1 line) | 6 |
| Lines after (15 + 6) | 21 |
| Lines saved (90 − 21) | 69 |

Final answer: `21` lines after refactoring; `69` lines saved.

</details>

**M10.2.** Cyclomatic complexity — independent branches. A function has 4 independent `if` statements (no nesting, no loops). Using the simplified formula `complexity = decision points + 1`, what is its cyclomatic complexity?

A. 4
B. 5
C. 8
D. 9

<details>
<summary>Answer</summary>

**B — 5.** Cyclomatic complexity approximates how many independent paths exist through a function's control flow; the simplified formula counts each decision point (branch) as adding one more possible path beyond the single straight-line path that exists with zero branches.

Formula: `complexity = decision points + 1`.

| Quantity | Value |
|---|---|
| Independent `if` statements (decision points) | 4 |
| Base path (no branches) | 1 |
| Complexity (4 + 1) | 5 |

Final answer: cyclomatic complexity `5`.

</details>

**M10.3.** Cyclomatic complexity with a loop. A function has 2 `if` statements and 1 `for` loop (3 total decision points). What is its cyclomatic complexity?

A. 3
B. 4
C. 6
D. 7

<details>
<summary>Answer</summary>

**B — 4.** Loops count as decision points too (each represents a branch between "continue looping" and "exit the loop"), so the same `decision points + 1` formula applies regardless of whether the branching comes from conditionals or loop constructs.

Formula: `complexity = decision points + 1`.

| Decision point | Count |
|---|---|
| `if` statements | 2 |
| `for` loop | 1 |
| Total decision points | 3 |
| Complexity (3 + 1) | 4 |

Final answer: cyclomatic complexity `4`.

</details>

**M10.4.** Unit test coverage. A module has 12 functions; a test suite covers 9 of them. What is the coverage percentage, and how many remain untested?

A. 75%; 3 untested
B. 75%; 4 untested
C. 80%; 3 untested
D. 70%; 3 untested

<details>
<summary>Answer</summary>

**A.** Test coverage measures what fraction of a codebase's units (here, functions) are exercised by at least one test; it's expressed as a simple ratio of tested units to total units, with the untested count being the complement.

Formula: `coverage % = (tested functions / total functions) × 100`; `untested = total − tested`.

| Quantity | Value |
|---|---|
| Total functions | 12 |
| Functions covered | 9 |
| Coverage (9/12 × 100) | 75% |
| Untested (12 − 9) | 3 |

Final answer: `75%` coverage; `3` functions untested.

</details>

**M10.5.** YAGNI — wasted-effort percentage. A team builds 8 speculative "might need later" features; only 2 are ever used in production within a year. What percentage of the speculative work was wasted?

A. 25%
B. 50%
C. 75%
D. 80%

<details>
<summary>Answer</summary>

**C — 75%.** YAGNI ("You Aren't Gonna Need It") warns against building speculative functionality before it's actually needed, because speculative features that never get used represent pure wasted effort — this question quantifies that risk as a simple percentage of unused-to-built features.

Formula: `wasted % = (built − used) / built × 100`.

| Quantity | Value |
|---|---|
| Speculative features built | 8 |
| Features actually used | 2 |
| Unused (8 − 2) | 6 |
| Wasted % (6/8 × 100) | 75% |

Final answer: `75%` of the speculative work was wasted.

</details>

**M10.6.** Code reuse percentage. A new module uses 120 lines of brand-new code plus 480 lines reused (via calls) from an existing shared library — 600 total effective lines. What percentage comes from reuse?

A. 20%
B. 40%
C. 60%
D. 80%

<details>
<summary>Answer</summary>

**D — 80%.** Code reuse measures how much of a module's effective functionality comes from calling existing shared code versus writing new code from scratch; higher reuse percentages generally indicate less duplicated effort and lower long-term maintenance burden.

Formula: `reuse % = reused lines / total effective lines × 100`.

| Quantity | Value |
|---|---|
| New code | 120 |
| Reused code (from shared library) | 480 |
| Total effective lines (120 + 480) | 600 |
| Reuse % (480/600 × 100) | 80% |

Final answer: `80%` of the module comes from reuse.

</details>
