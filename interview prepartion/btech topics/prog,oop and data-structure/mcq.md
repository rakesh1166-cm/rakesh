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

**C — 11.** `3 * 4 = 12`; `6 / 2 = 3`. Then `2 + 12 - 3 = 11`.

</details>

**M1.2.** Pre/post-increment trace. `int x = 5; int y = x++ + ++x;` (C/Java semantics). What are the final values of `x` and `y`?

A. x=7, y=12
B. x=7, y=13
C. x=6, y=11
D. x=7, y=11

<details>
<summary>Answer</summary>

**A.** `x++` evaluates to `5` (post-increment: use old value, then increment), leaving `x=6`. `++x` increments first to `7`, then evaluates to `7` (pre-increment: increment, then use new value). `y = 5 + 7 = 12`. Final `x = 7`.

</details>

**M1.3.** Integer division and modulo. Using C/Java-style truncating integer arithmetic, what are `17 / 5` and `17 % 5`?

A. 3, 2
B. 3, 3
C. 4, 2
D. 3, 1

<details>
<summary>Answer</summary>

**A.** `17 / 5 = 3` (truncated, since `5×3=15≤17<20=5×4`). `17 % 5 = 17 − 15 = 2`.

</details>

**M1.4.** Short-circuit evaluation. With `a = 0`, evaluating `(a != 0) && (10/a > 1)` using short-circuit `&&`: how many sub-expressions are actually evaluated, and does this throw a division-by-zero error?

A. 1 evaluated; no error
B. 2 evaluated; error thrown
C. 2 evaluated; no error
D. 1 evaluated; error thrown

<details>
<summary>Answer</summary>

**A.** `(a != 0)` evaluates to `false`. Short-circuit `&&` never evaluates the right operand once the left is `false` — so `10/a` is never reached, and no division-by-zero error occurs. Only 1 sub-expression is evaluated.

</details>

**M1.5.** For-loop trace with a step. `for (int i = 10; i > 0; i -= 3) { count++; }`, starting `count = 0`. What is the final value of `count`?

A. 3
B. 4
C. 5
D. 10

<details>
<summary>Answer</summary>

**B — 4.** `i` takes the values `10, 7, 4, 1` (all `> 0`, so the loop body runs for each), then `i` becomes `-2`, which fails the condition. 4 iterations → `count = 4`.

</details>

**M1.6.** Variable shadowing and scope. A global variable `x = 10`. A function `f()` declares its own local variable `x = 5` and returns `x + 1` (no `global`/`nonlocal` keyword used). What does `f()` return, and what is the global `x` afterward?

A. Returns 6; global x stays 10
B. Returns 6; global x becomes 6
C. Returns 11; global x stays 10
D. Returns 11; global x becomes 11

<details>
<summary>Answer</summary>

**A.** The local `x` **shadows** the global one inside `f()` — `f()` returns `5 + 1 = 6` using its own local copy, and never touches the global `x`, which remains `10`.

</details>

**M1.7.** Array indexing. `arr = [4, 8, 15, 16, 23, 42]` (0-indexed, length 6). What is `arr[2] + arr[len(arr)-1]`?

A. 38
B. 57
C. 65
D. 73

<details>
<summary>Answer</summary>

**B — 57.** `arr[2] = 15`. `len(arr)-1 = 5`, `arr[5] = 42`. `15 + 42 = 57`.

</details>

**M1.8.** String slicing. `s = "abcdefgh"` (length 8, 0-indexed). What does `s[2:6]` produce (Python-style: start inclusive, end exclusive), and what is its length?

A. "cdef", length 4
B. "cdefg", length 5
C. "bcde", length 4
D. "cdefgh", length 6

<details>
<summary>Answer</summary>

**A.** Indices `2,3,4,5` are `c,d,e,f` → `"cdef"`, length `6−2=4`.

</details>

**M1.9.** Recursive call count. `f(n)` calls itself as `f(n-1)` and `f(n-2)` whenever `n > 1`; it returns immediately (just 1 call, no further recursion) when `n ≤ 1`. How many total calls (including the initial one) does `f(4)` make?

A. 5
B. 7
C. 9
D. 15

<details>
<summary>Answer</summary>

**C — 9.** Let `C(n)` be the total call count. `C(0)=C(1)=1`; `C(n)=1+C(n-1)+C(n-2)` for `n>1`. `C(2)=1+1+1=3`. `C(3)=1+3+1=5`. `C(4)=1+5+3=9`.

</details>

**M1.10.** Type-cast truncation. Using C-style casting (truncation toward zero, not floor), what is `(int)7.9 + (int)(-7.9)`?

A. −1
B. 0
C. 1
D. 15

<details>
<summary>Answer</summary>

**B — 0.** `(int)7.9 = 7` and `(int)(-7.9) = -7` (truncation toward zero drops the fractional part without rounding down for negatives, unlike `floor()`, which would give `-8` and produce the wrong answer, `-1`, in option A). `7 + (-7) = 0`.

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

**B — 8,000.** `1,000 objects × 8 bytes/object = 8,000` bytes. Each object has its own independent copy of the instance fields — they are never shared across objects.

</details>

**M2.2.** Constructor overload resolution. A class defines `Box()`, `Box(int size)`, and `Box(int length, int width)`. How many of these 3 constructors could match a call `new Box(5)` (exactly 1 int argument)?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**B — 1.** Only `Box(int size)` has a matching parameter list (1 int argument); the other two require 0 or 2 arguments respectively.

</details>

**M2.3.** Diamond inheritance — no override. Class `D` inherits from both `B` and `C`, which both inherit from `A`. `A` defines `m()`; **neither** `B` nor `C` overrides it. How many distinct implementations of `m()` actually exist for `D` to use?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**A — 1.** With no overrides anywhere in `B` or `C`, there's only ever `A`'s single implementation — `D` inherits it unambiguously through either path. (Diamond inheritance only becomes ambiguous when multiple paths provide *conflicting* implementations — see the next question.)

</details>

**M2.4.** Diamond inheritance — conflicting overrides. Same diamond (`D` from `B, C`; both from `A`). This time, **both** `B` and `C` override `m()` with different implementations. How many candidate implementations of `m()` must `D` now choose between?

A. 1
B. 2
C. 3
D. 4

<details>
<summary>Answer</summary>

**B — 2.** `B`'s version and `C`'s version both reach `D` through separate inheritance paths, with no single, obvious "correct" one to use — this is exactly the classic diamond-inheritance ambiguity problem (which is why many languages either forbid multiple inheritance of implementation, like Java pre-default-methods, or require explicit disambiguation, like C++'s virtual inheritance or explicit scope resolution).

</details>

**M2.5.** Encapsulation — getter interface size. A class has 5 private fields, each exposed through exactly 1 public getter (no setters, read-only). How many public methods does the class's interface expose for these fields?

A. 0
B. 1
C. 5
D. 10

<details>
<summary>Answer</summary>

**C — 5.** One getter per field: `5` public accessor methods.

</details>

**M2.6.** Polymorphic dispatch count. A list holds 3 `Shape` objects — a `Circle`, a `Square`, and a `Triangle` — each overriding `area()` differently. A loop calls `shape.area()` once per object. How many *different* method implementations actually execute across the 3 calls?

A. 1
B. 2
C. 3
D. 9

<details>
<summary>Answer</summary>

**C — 3.** Runtime (dynamic) dispatch resolves each call to that specific object's own overridden `area()` — since all three override it differently, all three distinct implementations run, once each.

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

**A — A, by 4.** `6 − 2 = 4` more direct dependencies. Higher coupling means more classes must change in lockstep whenever `A`'s dependencies change.

</details>

**M3.2.** Access modifier visibility count. A class has 10 fields: 4 `private`, 3 `protected`, 2 `public`, 1 default/package-private. Using standard Java visibility rules, how many of these 10 are directly accessible from a **subclass in a different package**?

A. 2
B. 3
C. 5
D. 7

<details>
<summary>Answer</summary>

**C — 5.** `private` (4): accessible only within the declaring class — 0 accessible. Default/package-private (1): accessible only within the same package — 0 accessible (different package here). `protected` (3): accessible to subclasses even across packages — all 3 accessible. `public` (2): accessible everywhere — both accessible. Total: `3 + 2 = 5`.

</details>

**M3.3.** Single Responsibility Principle — split count. A class has 8 public methods: an audit finds 5 relate to "order processing" and 3 to an unrelated "email notification" responsibility. Splitting the class per SRP into 2 classes, how many methods go to each?

A. 5 and 3
B. 4 and 4
C. 6 and 2
D. 8 and 0

<details>
<summary>Answer</summary>

**A — 5 and 3.** The audit's own grouping (5 order-processing methods, 3 notification methods) directly determines the split along the single-responsibility boundary.

</details>

**M3.4.** Composition — object count. Using composition, a `Car` class *has-a* `Engine` object (1 per `Car`). Creating 50 `Car` objects (each with its own `Engine`) results in how many total `Engine` objects?

A. 1
B. 50
C. 51
D. 100

<details>
<summary>Answer</summary>

**B — 50.** Composition creates a genuinely separate contained object per owner: `50` cars → `50` independent `Engine` instances (contrast with inheritance, which shares a class definition rather than creating per-instance sub-objects).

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

**A.** Constructor chaining always runs from the **root ancestor down**: `A`'s constructor runs first, then `B`'s, then `C`'s own body — ensuring every level of the hierarchy is properly initialized before the subclass adds its own setup.

</details>

**M4.2.** Constructor + helper call count. Creating 10 instances of a class whose constructor calls 1 helper method once per construction. How many total constructor executions and helper-method calls occur?

A. 10 and 10
B. 10 and 1
C. 1 and 10
D. 20 and 20

<details>
<summary>Answer</summary>

**A — 10 and 10.** Each of the 10 constructions runs the constructor once, and each constructor execution calls the helper once: `10` and `10`.

</details>

**M4.3.** Static field shared state. A class has a static field `count = 0`, incremented by 1 in the constructor on every instantiation (nothing else modifies it). After creating 7 instances, what is `count`, and is this value the same when read via any of the 7 instances?

A. 7; same for all instances
B. 7; different per instance
C. 1; same for all instances
D. 0; same for all instances

<details>
<summary>Answer</summary>

**A.** A `static` field has exactly **one** shared copy at the class level — all 7 constructions increment the *same* counter to `7`, and every instance "sees" that identical shared value (there's no per-instance copy to differ).

</details>

**M4.4.** Instance vs. static field trace. A class has an **instance** field `id = ++staticCounter` (set at construction) and a **static** field `totalCreated`, incremented identically. After creating 5 objects in sequence, what are their `id` values (in creation order), and the final `totalCreated`?

A. ids 1–5; total = 5
B. ids 0–4; total = 5
C. ids 1–5; total = 1
D. all ids = 5; total = 5

<details>
<summary>Answer</summary>

**A.** The shared static counter starts at `0` and is pre-incremented before being assigned to each object's `id`, giving `1, 2, 3, 4, 5` in creation order. `totalCreated` ends at `5`, having been incremented once per construction, same as the counter.

</details>

**M4.5.** Destructor/cleanup call count. A function creates 100 local objects of a class with a destructor, none returned or stored elsewhere. In a language with deterministic destructors (C++-style stack semantics), how many destructor calls happen when the function returns?

A. 0
B. 1
C. 99
D. 100

<details>
<summary>Answer</summary>

**D — 100.** Every local object that goes out of scope gets its destructor called — all 100, since none escaped the function's scope.

</details>

**M4.6.** Copy constructor independence. `original.value = 42`. A (deep) copy constructor creates `copy` from `original`. `copy.value` is then changed to `99`. What is `original.value` afterward?

A. 42
B. 99
C. 0
D. 141

<details>
<summary>Answer</summary>

**A — 42, unchanged.** A true copy constructor produces an **independent** object — modifying the copy can never affect the original, unlike simply assigning a reference to the same object.

</details>

**M4.7.** Shallow copy — shared reference effect. A class has 3 primitive fields and 1 reference field pointing to a 10-element array. A **shallow** copy shares that same array reference. If the array's 3rd element is modified through the copy, how many objects are affected by this one change?

A. Only the copy
B. Only the original
C. Both (they share the same underlying array)
D. Neither

<details>
<summary>Answer</summary>

**C — both.** A shallow copy duplicates the reference *value* (the pointer), not the array it points to — both objects still point at the **same** underlying array object, so a mutation through either reference is visible through both. (A deep copy, by contrast, would clone the array itself, making the two fully independent — as in MCQ M4.6.)

</details>

**M4.8.** Static field shared across subclasses. A base class has static field `instanceCount`, incremented in its constructor. A subclass adds no static field of its own and inherits the same one; each subclass construction implicitly calls the base constructor too. After creating 3 base-class objects and 4 subclass objects, what is `instanceCount`?

A. 3
B. 4
C. 7
D. 12

<details>
<summary>Answer</summary>

**C — 7.** Both the 3 base-class constructions and the 4 subclass constructions (each running the inherited base constructor as part of chaining) increment the **same** shared static field: `3 + 4 = 7`.

</details>

**M4.9.** Reference counting — collection eligibility. An object is referenced by 3 different variables. 2 are reassigned elsewhere (or set to null), leaving 1. Under reference-counting garbage collection, is this object eligible for collection, and how many live references remain?

A. Not eligible; 1 reference remains
B. Eligible; 0 remain
C. Eligible; 1 remains
D. Not eligible; 3 remain

<details>
<summary>Answer</summary>

**A.** With `1` live reference still pointing to it, the object remains **reachable** and is therefore not eligible for collection — reference-counting GC only reclaims an object once its count drops to `0`.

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

**A.** The `try` block runs `print('A')`, then throws. The matching `catch` runs `print('B')`. `finally` **always** runs regardless of whether an exception was thrown or caught: `print('C')`. Output: `"ABC"`, all 3 statements execute.

</details>

**M5.2.** Finally overriding a return (classic gotcha). `try { return 1; } finally { return 2; }` — what value does this function actually return?

A. 1
B. 2
C. 3
D. This is a compile error

<details>
<summary>Answer</summary>

**B — 2.** A `return` inside `finally` **replaces** any pending return value (or even a pending exception!) from the `try` block — a well-known Java/C#/Python gotcha, and a strong reason style guides discourage `return` (or anything with a side effect that swallows control flow) inside `finally`.

</details>

**M5.3.** Multiple catch blocks — first match wins. `try { throw new NullPointerException(); } catch (ArithmeticException e) { print('A'); } catch (NullPointerException e) { print('B'); } catch (Exception e) { print('C'); }`. Catch blocks are checked in order; which prints, and how many are checked before the match is found?

A. 'B' printed; 2 checked
B. 'B' printed; 1 checked
C. 'C' printed; 3 checked
D. 'A' printed; 1 checked

<details>
<summary>Answer</summary>

**A.** The 1st catch (`ArithmeticException`) doesn't match `NullPointerException` — skipped (checked, no match). The 2nd catch matches exactly — executes, printing `'B'`. The 3rd catch is never reached. 2 catch blocks were checked in total before the match.

</details>

**M5.4.** Exception propagation — stack unwinding count. `f()` calls `g()` calls `h()`. `h()` throws with no try/catch in `h()` or `g()`; it's finally caught in `f()`. How many stack frames (`g` and `h`) are unwound before the exception is caught?

A. 1
B. 2
C. 3
D. 0

<details>
<summary>Answer</summary>

**B — 2.** `h()`'s frame and `g()`'s frame both unwind abnormally as the exception propagates upward, since neither has a matching catch; `f()`'s frame is where handling finally occurs (it doesn't "unwind" — it catches).

</details>

**M5.5.** Catching a base exception type. A custom hierarchy: `AppException` (base) ← `ValidationException` ← `FieldRequiredException` (3 levels). A single catch block catches `AppException`. How many of these 3 types would it successfully catch if thrown?

A. 1
B. 2
C. 3
D. 0

<details>
<summary>Answer</summary>

**C — 3.** Catching a type also catches **all of its subclasses**, due to polymorphic exception matching — so catching the base `AppException` handles instances of any of the 3 types in this hierarchy.

</details>

**M5.6.** Guaranteed resource cleanup count. A method opens 3 resources in sequence, each wrapped in its own try-with-resources (or try/finally). An exception occurs after all 3 are open but before any explicit close call. How many resources are still guaranteed to be closed properly?

A. 0
B. 1
C. 2
D. 3

<details>
<summary>Answer</summary>

**D — 3.** Try-with-resources (or an equivalent `finally`-based cleanup) guarantees closure **regardless** of whether an exception interrupts the normal flow — all 3 resources close properly.

</details>

**M5.7.** Nested try/catch — type mismatch. An outer try/catch wraps an inner try/catch. The inner `try` throws a type that only the **outer** catch matches (not the inner one). Does the inner catch run, and which catch ultimately handles it?

A. Inner doesn't run; outer handles it
B. Inner runs; outer also runs
C. Inner runs; outer doesn't
D. Neither runs; the program crashes

<details>
<summary>Answer</summary>

**A.** Since the thrown type doesn't match the inner catch's declared type, the inner catch is skipped entirely, and the exception propagates outward to the matching outer catch, which handles it.

</details>

**M5.8.** Finally runs unconditionally. `try { print('X'); } finally { print('Y'); }` — no exception is thrown, and there's no catch block at all. What is the output?

A. "XY"
B. "X" (Y is skipped since nothing was thrown)
C. "Y" (X is skipped)
D. "XY", but only if an exception occurs

<details>
<summary>Answer</summary>

**A — "XY".** `finally` runs **every time**, whether or not an exception occurred and whether or not a `catch` even exists — confirming it's unconditional cleanup, not exception-dependent cleanup.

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

**A.** Trace: `[5]` → `[5,10]` → `[5,10,15]` → remove value `10` → `[5,15]` → `[5,15,20]` → insert value `99` at index `1` → `[5,99,15,20]`. Length `4`.

</details>

**M6.2.** Set union and intersection size. `A = {1,2,3,4,5}` (size 5). `B = {4,5,6,7}` (size 4). What are `|A∪B|` and `|A∩B|`?

A. 7, 2
B. 9, 2
C. 7, 4
D. 5, 2

<details>
<summary>Answer</summary>

**A.** Intersection: `{4,5}`, size `2`. Union (inclusion-exclusion): `|A|+|B|-|A∩B| = 5+4-2 = 7`.

</details>

**M6.3.** Dictionary operation trace. Starting empty: `d['a']=1`, `d['b']=2`, `d['a']=3` (overwrite), `d['c']=4`, `del d['b']`. What is the final pair count, and `d['a']`?

A. 2 pairs; d['a']=3
B. 3 pairs; d['a']=3
C. 2 pairs; d['a']=1
D. 3 pairs; d['a']=1

<details>
<summary>Answer</summary>

**A.** Trace: `{a:1}` → `{a:1,b:2}` → `{a:3,b:2}` (overwrite) → `{a:3,b:2,c:4}` → delete `b` → `{a:3,c:4}`. Final: `2` pairs, `d['a']=3`.

</details>

**M6.4.** Iterator exhaustion. A list has 6 elements. An iterator's `next()` is called repeatedly until it signals exhaustion (e.g., `StopIteration`). How many successful `next()` calls return a value before the exhaustion signal?

A. 5
B. 6
C. 7
D. 12

<details>
<summary>Answer</summary>

**B — 6.** One successful call per element: `6`. The 7th call is the one that signals there are no more elements.

</details>

**M6.5.** Generic type erasure. A generic `Stack<T>` is instantiated as `Stack<Integer>` (5 elements pushed) and separately as `Stack<String>` (3 elements pushed). Under type erasure (Java-style — both compile to the same raw `Stack` class at runtime), how many elements does each actually hold, and are their type parameters distinguishable at runtime?

A. 5 and 3; not distinguishable at runtime
B. 5 and 3; distinguishable at runtime
C. 8 total, merged; not distinguishable
D. 0; erasure means the elements are lost

<details>
<summary>Answer</summary>

**A.** Each instance independently holds its own elements (`5` and `3` — generics don't share storage between distinct instances), but with type erasure, the compiled `Stack` class carries no runtime record of `<Integer>` vs. `<String>` — the type parameter only exists at compile time for type-checking.

</details>

**M6.6.** Dynamic array (ArrayList-style) resizing. A collection starts at capacity 4, doubling when full. After adding 10 elements one at a time, what is the final capacity?

A. 8
B. 10
C. 12
D. 16

<details>
<summary>Answer</summary>

**D — 16.** Capacity `4` holds elements 1–4 (full after the 4th); the 5th triggers a resize to `8`, which holds elements 5–8 (full after the 8th); the 9th triggers a resize to `16`, which comfortably holds elements 9 and 10. Final capacity: `16`.

</details>

**M6.7.** Queue (FIFO) operation trace. `enqueue(1)`, `enqueue(2)`, `enqueue(3)`, `dequeue()`, `enqueue(4)`, `dequeue()`. What are the two dequeued values (in order), and what remains in the queue?

A. 1, 2 dequeued; remaining [3, 4]
B. 3, 2 dequeued; remaining [1, 4]
C. 1, 2 dequeued; remaining [2, 3, 4]
D. 2, 1 dequeued; remaining [3, 4]

<details>
<summary>Answer</summary>

**A.** Trace: `[1]` → `[1,2]` → `[1,2,3]` → dequeue returns `1`, queue `[2,3]` → enqueue `4`, `[2,3,4]` → dequeue returns `2`, queue `[3,4]`. Dequeued in order: `1, 2`. Remaining: `[3,4]`.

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

**A.** Array: fixed `2`. Linked list: `50+1=51`. Difference: `51−2=49`.

</details>

**M7.2.** Stack trace (overview level). An empty stack: `push(A)`, `push(B)`, `pop()`, `push(C)`, `push(D)`, `pop()`, `pop()`. What are the 3 popped values, in order?

A. B, D, C
B. B, C, D
C. A, B, C
D. D, C, B

<details>
<summary>Answer</summary>

**A.** Trace: `[A]` → `[A,B]` → pop → `B`, `[A]` → `[A,C]` → `[A,C,D]` → pop → `D`, `[A,C]` → pop → `C`, `[A]`. Popped, in order: `B, D, C`.

</details>

**M7.3.** Hashing overview — collision detection. A hash table of size 5 uses `h(k) = k mod 5`. Keys `12, 7, 17` are inserted. Which collide, and at what index?

A. All three collide, at index 2
B. 12 and 7 collide at index 2; 17 is separate
C. No collisions occur
D. 7 and 17 collide at index 1

<details>
<summary>Answer</summary>

**A.** `12 mod 5 = 2`, `7 mod 5 = 2`, `17 mod 5 = 2` — all three are congruent mod 5 (each pair differs by a multiple of 5), so all three collide at the same index.

</details>

**M7.4.** Tree overview — node count. A perfect (completely filled) binary tree has 4 levels (root = level 1). How many total nodes does it have?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**C — 15.** A perfect binary tree with `L` levels has `2^0 + 2^1 + ... + 2^(L-1) = 2^L − 1` nodes. For `L=4`: `2⁴ − 1 = 15`.

</details>

**M7.5.** Choosing the right data structure — scale impact. A program must check membership 100,000 times in a collection of 10,000 items. Compare the worst-case total element-comparisons for an unsorted list (`O(n)` per lookup) versus a hash set (`O(1)` average per lookup).

A. ~1,000,000,000 (list) vs. ~100,000 (hash set)
B. ~10,000 (list) vs. ~100,000 (hash set)
C. ~1,000,000,000 (list) vs. ~10,000 (hash set)
D. ~100,000 (list) vs. ~100,000 (hash set)

<details>
<summary>Answer</summary>

**A.** List: `100,000 lookups × 10,000 comparisons each (worst case) = 1,000,000,000`. Hash set: roughly `1` comparison per lookup on average, so `~100,000` total. This billion-vs-hundred-thousand gap (roughly **10,000×**) is exactly why "choosing the right data structure" is one of the highest-leverage decisions in programming.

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

**A — 499,500.** `C(1000,2) = 1000×999/2 = 499,500`.

</details>

**M8.2.** Hash-set duplicate check. Using a hash set instead (insert-and-check each element, `O(1)` average per operation), how many total set operations does the same 1,000-element duplicate check need?

A. 500
B. 1,000
C. 499,500
D. 1,000,000

<details>
<summary>Answer</summary>

**B — 1,000.** One insert-and-check operation per element: `1,000` total — roughly **500× fewer** operations than the nested-loop approach in MCQ M8.1, for the identical task.

</details>

**M8.3.** Repeated linear search cost. A program looks up each of 200 search keys in an unsorted 5,000-item list, using linear search each time (no caching). What is the total worst-case comparison count across all 200 lookups?

A. 200,000
B. 1,000,000
C. 5,000,000
D. 1,000,200

<details>
<summary>Answer</summary>

**B — 1,000,000.** `200 lookups × 5,000 comparisons each (worst case) = 1,000,000`.

</details>

**M8.4.** Precomputed hash set for repeated lookups. The same 200 lookups instead first build a hash set from the 5,000 items once (5,000 inserts), then do 200 `O(1)`-average lookups. What is the new total operation count, and roughly how much better is this than MCQ M8.3's 1,000,000?

A. 5,200 ops; ~192× better
B. 5,200 ops; ~200× better
C. 5,000 ops; ~200× better
D. 5,200 ops; ~19× better

<details>
<summary>Answer</summary>

**A.** `5,000 (one-time inserts) + 200 (lookups) = 5,200` total operations. Improvement: `1,000,000 / 5,200 ≈ 192×`.

</details>

**M8.5.** Cost of not caching an expensive computation. A function recomputes a 50 ms calculation inside a loop that runs 1,000 times, instead of caching it once. How much time is wasted versus computing it once and caching?

A. 45 s
B. ≈49.95 s
C. 50 s
D. 55 s

<details>
<summary>Answer</summary>

**B — ≈49.95 s.** Without caching: `1,000 × 50 ms = 50,000 ms = 50 s`. With caching: `50 ms` (computed once) plus negligible lookup cost. Wasted time: `50,000 − 50 = 49,950 ms ≈ 49.95 s`.

</details>

**M8.6.** Naive string concatenation cost. Building a string by concatenating 1 character at a time, 10,000 times, where each concatenation on an immutable string copies the entire current string (length `i` at step `i`) plus 1 new character. What is the total number of characters copied across all 10,000 concatenations?

A. 10,000
B. 50,000,000
C. 50,005,000
D. 100,000,000

<details>
<summary>Answer</summary>

**C — 50,005,000.** Total copies `= Σ i` for `i = 1` to `10,000 = 10,000 × 10,001 / 2 = 50,005,000`. This `O(n²)` pattern is exactly why languages with immutable strings provide a mutable buffer type (`StringBuilder`, a list joined at the end, etc.) for building strings in a loop.

</details>

**M8.7.** Refactoring to linear time. Refactoring MCQ M8.6's O(n²) approach (50,005,000 character copies) into an O(n) buffer-based approach (~10,000 character copies total) — roughly how many times fewer character-copy operations does the new approach perform?

A. ~100×
B. ~1,000×
C. ~5,000×
D. ~10,000×

<details>
<summary>Answer</summary>

**C — ~5,000×.** `50,005,000 / 10,000 ≈ 5,000.5`, so roughly 5,000 times fewer operations — a dramatic, memorable illustration of why accidentally-quadratic code becomes catastrophically slow as input size grows, even though it "looks fine" on small inputs.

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

**A — 1.** The entire point of Singleton is to guarantee exactly one instance exists, regardless of how many times `getInstance()` is called — later calls just return the already-created instance.

</details>

**M9.2.** Factory pattern — creation count. `ShapeFactory.create(type)` is called 15 times: 6 for "circle", 5 for "square", 4 for "triangle". How many total objects are created, and how many distinct classes of object?

A. 15 objects; 3 classes
B. 15 objects; 15 classes
C. 3 objects; 3 classes
D. 15 objects; 1 class

<details>
<summary>Answer</summary>

**A.** Each call creates exactly 1 new object: `15` total. Across all calls, only 3 distinct classes (`Circle`, `Square`, `Triangle`) are ever instantiated.

</details>

**M9.3.** Observer pattern — single notification. A `Subject` has 8 registered `Observer`s. Its state changes once, triggering notification to all of them. How many total `update()` calls occur?

A. 1
B. 8
C. 9
D. 64

<details>
<summary>Answer</summary>

**B — 8.** One `update()` call per registered observer: `8`.

</details>

**M9.4.** Observer pattern — multiple events. Using the same 8 observers, the subject's state changes 5 separate times (each triggering a full notification). What is the total number of `update()` calls across all 5 changes?

A. 13
B. 40
C. 45
D. 64

<details>
<summary>Answer</summary>

**B — 40.** `8 observers × 5 state changes = 40` total `update()` calls.

</details>

**M9.5.** Decorator pattern — layered call count. A base `Coffee` object is wrapped by 3 decorators in sequence (`Milk → Sugar → Whip`, each wrapping the previous). Calling `cost()` on the outermost object triggers a chain down to the base. How many total `cost()` calls occur across this one chain?

A. 1
B. 3
C. 4
D. 7

<details>
<summary>Answer</summary>

**C — 4.** The chain has 4 layers total (the base `Coffee` plus its 3 decorators), and each layer's `cost()` calls the next one inward before adding its own contribution — 1 call per layer, `4` total.

</details>

**M9.6.** Strategy pattern — even call distribution. A `Sorter` context swaps its `SortStrategy` 3 times during a run of 20 total `sort()` calls, dividing the 20 calls into 4 equal-length segments (before the first swap, and after each of the 3 swaps). How many `sort()` calls does each segment get?

A. 4
B. 5
C. 6
D. 7

<details>
<summary>Answer</summary>

**B — 5.** `20 calls / 4 segments = 5` calls per segment.

</details>

**M9.7.** Adapter pattern — forwarding count. An `Adapter` wraps a legacy `OldPrinter.oldPrint()` method to expose a new `print()` method. A client calls `print()` 12 times on the adapter, which simply forwards each call 1-to-1 (no batching/caching). How many times does `oldPrint()` actually get invoked?

A. 1
B. 6
C. 12
D. 24

<details>
<summary>Answer</summary>

**C — 12.** A pure pass-through adapter forwards every call exactly once: `12` calls to `print()` → `12` calls to `oldPrint()`.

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

**A.** After: `15 (shared function) + 6×1 (call sites) = 21` lines. Saved: `90 − 21 = 69` lines.

</details>

**M10.2.** Cyclomatic complexity — independent branches. A function has 4 independent `if` statements (no nesting, no loops). Using the simplified formula `complexity = decision points + 1`, what is its cyclomatic complexity?

A. 4
B. 5
C. 8
D. 9

<details>
<summary>Answer</summary>

**B — 5.** `4 decision points + 1 = 5`.

</details>

**M10.3.** Cyclomatic complexity with a loop. A function has 2 `if` statements and 1 `for` loop (3 total decision points). What is its cyclomatic complexity?

A. 3
B. 4
C. 6
D. 7

<details>
<summary>Answer</summary>

**B — 4.** `3 decision points + 1 = 4`.

</details>

**M10.4.** Unit test coverage. A module has 12 functions; a test suite covers 9 of them. What is the coverage percentage, and how many remain untested?

A. 75%; 3 untested
B. 75%; 4 untested
C. 80%; 3 untested
D. 70%; 3 untested

<details>
<summary>Answer</summary>

**A.** Coverage: `9/12 = 75%`. Untested: `12 − 9 = 3`.

</details>

**M10.5.** YAGNI — wasted-effort percentage. A team builds 8 speculative "might need later" features; only 2 are ever used in production within a year. What percentage of the speculative work was wasted?

A. 25%
B. 50%
C. 75%
D. 80%

<details>
<summary>Answer</summary>

**C — 75%.** `(8 − 2) / 8 = 6/8 = 75%` of the speculative features went unused — exactly the risk YAGNI ("You Aren't Gonna Need It") warns against.

</details>

**M10.6.** Code reuse percentage. A new module uses 120 lines of brand-new code plus 480 lines reused (via calls) from an existing shared library — 600 total effective lines. What percentage comes from reuse?

A. 20%
B. 40%
C. 60%
D. 80%

<details>
<summary>Answer</summary>

**D — 80%.** `480 / 600 = 80%`.

</details>
