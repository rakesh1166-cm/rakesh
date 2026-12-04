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
