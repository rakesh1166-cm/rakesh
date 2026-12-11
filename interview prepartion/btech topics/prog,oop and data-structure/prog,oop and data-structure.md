# prog,oop and data-structure

## Index of All Questions

**Q1.** Explain encapsulation, abstraction, inheritance, and polymorphism using a bank account or payment system. Show a short code example of runtime polymorphism.
- FAQ 1.1 — Polymorphism means the same method performs differently on different objects. On what basis does it behave differently, and why do we need it to behave differently?
- FAQ 1.2 — What are method overloading and method overriding? How does each one behave differently? Give real-life examples.
- FAQ 1.3 — What are the advantages of encapsulation, abstraction, inheritance, and polymorphism? Connect each with a real-life example.
- FAQ 1.4 — What is the difference between a class and an object? What is a constructor?
- FAQ 1.5 — What is the difference between an abstract class and an interface?
- FAQ 1.6 — Why does Python not support method overloading directly? How do you achieve it?

**Q2.** Differentiate compile-time errors, runtime exceptions, and logical errors. Give a code example of each and explain how you would diagnose it.
- FAQ 2.1 — What is exception handling? Explain try, except, else, and finally with an example.

> Data-structure questions (arrays & linked lists, stacks & queues, hashing, BST) have moved to the dedicated Data Structure files — see [`question.txt`](<../data structure/question.txt>) and [`question_answer.md`](<../data structure/question_answer.md>).

**Q3.** Explain Python's core data types and collections — mutability vs immutability, `is` vs `==`, and list/dict/set comprehensions with slicing. Give examples.
- FAQ 3.1 — What is the difference between mutable and immutable data types (with examples), and why are `int`, `float`, and `str` considered immutable?

**Q4.** Explain how functions, scope, and closures work in Python — `*args`/`**kwargs`, the LEGB scope rule, lambda functions, and closures with `nonlocal`.

**Q5.** Beyond basic OOP (encapsulation/abstraction/inheritance/polymorphism), explain dunder methods, static vs class methods, dataclasses, and the Method Resolution Order (MRO) in Python. Briefly cover common design patterns too.
- FAQ 5.1 — Can you show full working code for the Singleton, Factory, Strategy, and Observer design patterns in Python?
- FAQ 5.2 — What are metaclasses and descriptors in Python, conceptually?
- FAQ 5.3 — What are the sliding window and two-pointer patterns, and how do you write them idiomatically in Python?
- FAQ 5.4 — What does "writing clean, Pythonic code" mean in practice — PEP 8, the "Zen of Python," and idiomatic constructs?
- FAQ 5.5 — How do you choose between Python's built-in `list`/`dict`/`set`/`tuple`/`deque` for a given problem, and how does that map to real systems and ML pipelines?

**Q6.** Explain iterators, generators, and decorators in Python — the iterator protocol, `yield`, and how to write and use decorators (including `functools`).

**Q7.** Explain Python's module/package/import system, virtual environments, and file handling (text, CSV, JSON, `pathlib`).

**Q8.** Explain Python's memory management — reference counting, garbage collection, the GIL, the mutable default argument pitfall, and shallow vs deep copy.

**Q9.** Explain concurrency and parallelism in Python — threading vs multiprocessing vs `asyncio`, and when to use each.
- FAQ 9.1 — What's the difference between threading and multiprocessing, and exactly when does the GIL matter?
- FAQ 9.2 — What is the asyncio event loop, and how do `async`/`await`, coroutines, and tasks fit together?
- FAQ 9.3 — What are `concurrent.futures`' `ThreadPoolExecutor` and `ProcessPoolExecutor`, and how do they simplify threading/multiprocessing?
- FAQ 9.4 — How do you choose the right concurrency model for I/O-bound vs CPU-bound work?

**Q10.** Explain testing and type checking in Python — `pytest` basics (fixtures, mocking, parametrization), type hints, and static type checking with `mypy`.

**Q11.** Explain how Python is used for AI/ML and agentic applications — the NumPy/Pandas/scikit-learn workflow, and how Python handles LLM tool/function calling in agent frameworks.
- FAQ 11.1 — What is broadcasting in NumPy, and how does it let you perform operations on arrays of different shapes without explicit loops?
- FAQ 11.2 — How do you filter, group, and merge data in Pandas, and how do you handle missing values?
- FAQ 11.3 — How do you perform basic exploratory data analysis (EDA) using matplotlib/seaborn, and why is visualization important before modeling?
- FAQ 11.4 — What is the difference between PyTorch/TensorFlow tensors and NumPy arrays, and why do deep learning frameworks need their own tensor type?
- FAQ 11.5 — What are prompt templates and orchestration in agentic AI (LangChain/LangGraph-style), and why does reproducibility (requirements, seeds) matter when moving from a Jupyter notebook to production scripts?

---

SUBJECT 1: PROGRAMMING, OOP AND DATA STRUCTURES

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

### Q1. Explain encapsulation, abstraction, inheritance, and polymorphism using a bank account or payment system. Show a short code example of runtime polymorphism.

#### OOP (Object-Oriented Programming)

**Definition:** A way of writing programs by organising code into objects, where each object holds its own data and the functions that work on that data.
**Example:** In a banking app, every customer's account is an object with data (account no, balance) and actions (deposit, withdraw).

#### Encapsulation

**Definition:** Wrapping data and the methods that use it into one unit (class), and hiding the data so it can be changed only through those methods.
**Example:** The balance of a bank account is private. You cannot set balance = 1,00,000 directly; you must call deposit() or withdraw(), which check the rules (no negative amount, no withdrawal above balance).

#### Abstraction

**Definition:** Showing only WHAT an object does and hiding HOW it does it.
**Example:** At an ATM you press "Withdraw Rs.500". You don't see the PIN check, server call, or ledger update happening inside.

#### Inheritance

**Definition:** A new class (child) reuses the properties and methods of an existing class (parent) and can add its own. It is an "is-a" relationship.
**Example:** SavingsAccount and CurrentAccount both inherit from Account (account no, balance, deposit). Savings adds interest; Current adds overdraft.

#### Polymorphism

**Definition:** "One name, many forms" - the same method call behaves differently depending on the object. Compile-time = method overloading (decided by compiler). Runtime      = method overriding (decided while running).
**Example:** At checkout, the app just calls pay(). If the user chose UPI, UPI's pay() runs; if Card, the card's pay() runs. Checkout code does not change when a new payment method is added.

Code - all four concepts + runtime polymorphism (Python):

from abc import ABC, abstractmethod

class Wallet:                                   # ENCAPSULATION def __init__(self, balance): self._balance = balance                 # internal data

def withdraw(self, amount):                 # only way to change it if amount <= 0 or amount > self._balance: raise ValueError("Invalid withdrawal amount") self._balance -= amount return self._balance

class PaymentMethod(ABC):                       # ABSTRACTION @abstractmethod def pay(self, amount): pass

class CardPayment(PaymentMethod):               # INHERITANCE def pay(self, amount):                      # overriding return f"Card payment of Rs. {amount}"

class UPIPayment(PaymentMethod): def pay(self, amount): return f"UPI payment of Rs. {amount}"

def checkout(payment, amount):                  # POLYMORPHISM print(payment.pay(amount))                  # decided at runtime

checkout(CardPayment(), 500)    # Card payment of Rs. 500
checkout(UPIPayment(), 500)     # UPI payment of Rs. 500

Summary table:

```text
   OOP concept   | Simple meaning                  | Payment example
   --------------+---------------------------------+------------------------------
   Encapsulation | Keep data and the rules for     | A wallet's withdraw() method
                 | changing it together.           | checks the balance before
                 |                                 | deducting money.
   Abstraction   | Give callers a simple interface | Checkout calls pay(amount).
                 | and keep implementation details | Each payment method handles
                 | behind it.                      | its own steps.
   Inheritance   | Define a child class based on a | CardPayment and UPIPayment
                 | parent class.                   | inherit from PaymentMethod.
   Polymorphism  | The same method call can behave | payment.pay(500) uses the
                 | differently depending on the    | card or UPI implementation
                 | object.                         | at runtime.
```

Key line for interview: "Encapsulation protects data, abstraction hides
complexity, inheritance reuses code, polymorphism lets one interface work with
many types."

##### Q1 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 1.1** -- Polymorphism means the same method performs differently on different objects. On what basis does it behave differently, and why do we need it to behave differently?

#### On what basis does it behave differently?

**Definition:** It depends on WHICH object receives the call. Every class writes its own version of the method, and Python runs the version from the object's own class. If that class has none, Python uses the parent class's version. (For overloading, the basis is the ARGUMENTS passed - see
**FAQ 1.2.** -- )

**Example:** The word "open" - you open a door by pushing, a bottle by twisting, a laptop by lifting the lid. The action name is the same; the OBJECT decides how it is done.

Python - same call, behaviour decided by the object's class:

class Payment: def pay(self, amount): return f"Rs. {amount} paid"

class CardPayment(Payment): def pay(self, amount): return f"Rs. {amount} paid by card (2% fee, total Rs. {amount * 1.02:.0f})"

class UPIPayment(Payment): def pay(self, amount): return f"Rs. {amount} paid by UPI (no fee)"

class CashPayment(Payment): pass                        # no own pay() -> parent's pay() is used

for p in [CardPayment(), UPIPayment(), CashPayment()]: print(type(p).__name__, "->", p.pay(500))

Output: CardPayment -> Rs. 500 paid by card (2% fee, total Rs. 510) UPIPayment -> Rs. 500 paid by UPI (no fee) CashPayment -> Rs. 500 paid

How Python decides: for p.pay(500) it checks type(p) at RUNTIME, looks for
pay() in that class first, then in its parent (this search order is called
the MRO - Method Resolution Order).

#### Why do we need it to behave differently?

**Definition:** Because different objects do the same job in different ways. Polymorphism lets the calling code stay the SAME while each object handles the job in its own way. Without it, we would write long if-elif chains and edit old code for every new type.
**Example:** A TV remote's power button - Samsung, LG, and Sony TVs each switch on differently inside, but you press the same button. A teacher says "submit your assignment" - one student uploads a PDF, another hands in paper; the instruction does not change.

Without polymorphism (bad - must edit this function for every new method):

def checkout(method, amount): if method == "card": print("card logic ...") elif method == "upi": print("upi logic ...") elif method == "netbanking":        # new type -> edit old code again print("netbanking logic ...")

With polymorphism (good - checkout never changes):

def checkout(payment, amount): print(payment.pay(amount))          # add NetBankingPayment class only

Key line: "The object decides the behaviour, so the caller does not need
to know the type. New types can be added without touching existing code
(Open/Closed principle)."

**FAQ 1.2** -- What are method overloading and method overriding? How does each one behave differently? Give real-life examples.

#### Method overloading (compile-time / static polymorphism)

**Definition:** The same method name in the SAME class with DIFFERENT parameters (number or type). The version that runs is chosen by the ARGUMENTS you pass - in Java/C++ this is decided at compile time.
**Basis:** What you pass (number / type of arguments).
**Example:** A bank deposit counter - you can deposit by cash (amount) or by cheque (cheque number). Same counter, same "deposit" action, the INPUT decides what happens.

Important Python point: Python does NOT support classic overloading. If
you write two methods with the same name, the last one replaces the first:

class Demo: def show(self, a): return "one argument" def show(self, a, b):             # this replaces the first show() return "two arguments"

Demo().show(1)
# TypeError: Demo.show() missing 1 required positional argument: 'b'

In Python we get the same effect in two ways:

(a) Default arguments - different NUMBER of arguments:

class Calculator: def add(self, a, b, c=0): return a + b + c

calc = Calculator()
print(calc.add(2, 3))       # 5
print(calc.add(2, 3, 4))    # 9

(b) singledispatchmethod - different TYPE of argument:

from functools import singledispatchmethod

class Bank: @singledispatchmethod def deposit(self, value): raise TypeError("Unsupported deposit type")

@deposit.register
def _(self, value: int):                   # int -> cash return f"Cash deposit of Rs. {value}"

@deposit.register
def _(self, value: str):                   # str -> cheque number return f"Cheque no. {value} sent for clearing"

b = Bank()
print(b.deposit(5000))       # Cash deposit of Rs. 5000
print(b.deposit("458712"))   # Cheque no. 458712 sent for clearing

#### Method overriding (runtime / dynamic polymorphism)

**Definition:** A CHILD class writes its own version of a method that already exists in the PARENT class - same name, same parameters. The version that runs is chosen at RUNTIME by the actual object.
**Basis:** Which object (child class) calls the method.
**Example:** The bank's head office says "every account earns interest", but a savings account gives 4% and a fixed deposit gives 7%. Same rule name, each account type applies it its own way.

class Account: def __init__(self, balance): self.balance = balance def interest(self): return 0

class SavingsAccount(Account): def interest(self):                        # overrides parent return self.balance * 4 / 100

class FixedDeposit(Account): def interest(self):                        # overrides parent return self.balance * 7 / 100

class PremiumSavings(SavingsAccount): def interest(self): return super().interest() + 500        # reuse parent + Rs.500 bonus

for acc in [Account(10000), SavingsAccount(10000), FixedDeposit(10000), PremiumSavings(10000)]: print(type(acc).__name__, "->", acc.interest())

Output: Account -> 0 SavingsAccount -> 400.0 FixedDeposit -> 700.0 PremiumSavings -> 900.0

super() lets the child EXTEND the parent's method instead of fully
replacing it.

```text
Overloading vs Overriding:
   Point              | Method overloading         | Method overriding
   -------------------+----------------------------+----------------------------
   Where              | Same class                 | Parent and child classes
   Method name        | Same                       | Same
   Parameters         | Must be different          | Must be the same
   Decided by         | Arguments passed           | Actual object type
   When decided       | Compile time (Java/C++)    | Runtime
   Inheritance needed | No                         | Yes
   Python support     | Not directly - use default | Yes, fully supported
                      | args, *args, singledispatch|
   Real life          | One deposit counter takes  | Each account type applies
                      | cash or cheque             | its own interest rule
```

**FAQ 1.3** -- What are the advantages of encapsulation, abstraction, inheritance, and polymorphism? Connect each with a real-life example.

#### Encapsulation - advantages

**Definition:** Data is kept inside the class and changed only through its methods, so every change is checked.
**Advantages:** 1. Data protection - no one can set an invalid value directly.
2. Validation in one place (e.g. no negative deposit).
3. Internal code can change without breaking users of the class.
4. Easier debugging - only a few methods can change the data.
**Example:** A medicine capsule protects the medicine inside (that is where the word comes from). An ATM never lets you open the cash vault; you get money only through PIN check and limits.

class BankAccount: def __init__(self, balance): self.__balance = balance          # "private" (name mangling)

@property
def balance(self):                    # read-only access return self.__balance

def deposit(self, amount): if amount <= 0: raise ValueError("Deposit must be positive") self.__balance += amount

acc = BankAccount(1000)
acc.deposit(500)
print(acc.balance)          # 1500
acc.balance = 1000000       # AttributeError - no setter, cannot change
acc.deposit(-200)           # ValueError: Deposit must be positive

#### Abstraction - advantages

**Definition:** The user sees only WHAT an object does, not HOW it does it.
**Advantages:** 1. Reduces complexity - users learn only a simple interface.
2. Internal implementation can change without affecting users.
3. An abstract class forces every child to follow the same rules (contract).
**Example:** Driving a car - you use the steering, accelerator, and brake without knowing how the engine works. If you switch from a petrol car to an electric car, you still drive the same way.

from abc import ABC, abstractmethod

class Notification(ABC): @abstractmethod def send(self, message): pass

class SMS(Notification): def send(self, message): return f"SMS sent: {message}"

class Email(Notification): pass                                  # forgot to write send()

print(SMS().send("OTP is 4821"))   # SMS sent: OTP is 4821
Notification()   # TypeError - cannot create an object of abstract class
Email()          # TypeError - send() not implemented, rule enforced

#### Inheritance - advantages

**Definition:** A child class reuses the code of a parent class and adds its own features.
**Advantages:** 1. Code reuse - common code is written once.
2. Less duplication - fix a bug in the parent, all children get the fix.
3. Clear hierarchy - easy to understand and organise.
4. Extend features without changing the parent class.
**Example:** A child inherits the family surname and features from parents, but also has their own talents. In a bank, every account type shares account number and deposit() - written once in Account.

class Account: def __init__(self, acc_no, balance): self.acc_no = acc_no self.balance = balance def deposit(self, amount):            # written once, used by all self.balance += amount

class Savings(Account): def add_interest(self):               # extra feature self.balance += self.balance * 4 / 100

class Current(Account): overdraft_limit = 50000               # extra feature

s = Savings(101, 10000)
s.deposit(1000)              # inherited from Account
s.add_interest()
print(s.balance)             # 11440.0

#### Polymorphism - advantages

**Definition:** One interface, many forms - the same method call works with many different object types.
**Advantages:** 1. Flexibility - one function works with many types.
2. Easy to extend - add a new class without changing old code.
3. Removes long if-elif chains - cleaner code.
4. Easier testing - a fake (mock) object can replace a real one.
5. Maintainability - a change for one type is made only in that class, so fixing one does not break the others.
6. Reusability - the same function (e.g. notify_all) is reused for every current and future type that has the method.
7. Supports abstraction - the caller only knows WHAT to call (send/pay), not HOW each object does it internally.
**Example:** A USB-C port - the same port charges your phone, laptop, and earbuds. Each device handles the power its own way.

class SMSAlert: def send(self, msg): return f"SMS: {msg}"

class EmailAlert: def send(self, msg): return f"Email: {msg}"

class WhatsAppAlert: def send(self, msg): return f"WhatsApp: {msg}"

def notify_all(channels, msg):            # works for ANY object with send() for ch in channels: print(ch.send(msg))

notify_all([SMSAlert(), EmailAlert(), WhatsAppAlert()], "Fee due on 30th")
# SMS: Fee due on 30th
# Email: Fee due on 30th
# WhatsApp: Fee due on 30th

Python also has built-in polymorphism ("duck typing" - if it has the
method, it works, no common parent needed): print(len("CBIT"), len([10, 20, 30]), len({"a": 1}))   # 4 3 1 print(2 + 3, "Data" + "Science", [1, 2] + [3])        # 5 DataScience [1, 2, 3]

```text
Summary of advantages:
   Concept       | Main advantage                     | Real-life example
   --------------+------------------------------------+-----------------------
   Encapsulation | Protects data; only valid changes  | Capsule, ATM cash vault
   Abstraction   | Hides complexity; simple interface | Driving a car
   Inheritance   | Reuse code; less duplication       | Child inherits from
                 |                                    | parents
   Polymorphism  | One interface, many forms; easy to | USB-C port, TV remote
                 | add new types                      |
```

**FAQ 1.4** -- What is the difference between a class and an object? What is a constructor?

#### Class

**Definition:** A blueprint or template that defines what data (attributes) and actions (methods) its objects will have. It takes no memory for data by itself.
**Simple:** A class is the DESIGN.
**Example:** The architect's plan of a house - you cannot live in the plan.

#### Object

**Definition:** A real instance created from a class, with its own values, stored in memory.
**Simple:** An object is the real THING built from the design.
**Example:** The actual houses built from that plan - each has its own owner, colour, and address.

#### Constructor

**Definition:** A special method that runs AUTOMATICALLY when an object is created, to give the object its starting values. In Python it is __init__; in Java/C++ it has the same name as the class.
**Simple:** A constructor sets up a new object the moment it is born.
**Example:** When you join college, the admission process immediately gives you a roll number, branch, and ID card - you don't ask for them later.

class Student:                       # class = blueprint college = "CBIT"                 # shared by all objects

def __init__(self, name, roll_no):   # constructor self.name = name                 # each object's own data self.roll_no = roll_no

def introduce(self): return f"I am {self.name}, roll no {self.roll_no}, {self.college}"

s1 = Student("Ravi", 101)            # object 1 - constructor runs
s2 = Student("Sita", 102)            # object 2 - constructor runs again
print(s1.introduce())                # I am Ravi, roll no 101, CBIT
print(s2.introduce())                # I am Sita, roll no 102, CBIT
print(s1 is s2)                      # False - two separate objects

```text
   Point        | Class                         | Object
   -------------+-------------------------------+-------------------------------
   What it is   | Blueprint / template          | Real instance of the class
   Memory       | No memory for object data     | Gets memory for its own data
   How many     | Defined once                  | Many objects from one class
   Created by   | class keyword                 | Calling the class: Student()
   Real life    | House plan, cookie cutter     | Actual houses, actual cookies
```

Types of constructors (frequently asked):
- Default constructor        : takes no arguments (only self).
- Parameterized constructor  : takes values, like Student("Ravi", 101).
- Copy constructor (C++/Java): creates an object from another object. Python has no separate copy constructor; we use copy.copy() / copy.deepcopy().

**FAQ 1.5** -- What is the difference between an abstract class and an interface?

#### Abstract class

**Definition:** A class that cannot be used to create objects directly. It can have BOTH normal methods (with code) and abstract methods (without code) that child classes must write.
**Simple:** An abstract class is a PARTLY finished design - some parts are ready, some must be completed by the child.
**Example:** A bank's account rulebook - deposit() is the same for all accounts (already written), but interest() differs, so each account type must define it.

#### Interface

**Definition:** A pure contract that lists only WHAT methods a class must have, with no implementation (in Java: interface keyword; Python has no interface keyword - we use an ABC with only abstract methods, or typing.Protocol).
**Simple:** An interface is a list of "must-do" rules with no code.
**Example:** A driving licence test - it says you MUST know how to start, steer, and brake, but does not care which car you drive.

from abc import ABC, abstractmethod

# Abstract class - mix of ready code and abstract method
class Account(ABC): def __init__(self, balance): self.balance = balance def deposit(self, amount):            # ready-made, shared self.balance += amount @abstractmethod def interest(self):                   # child MUST write this pass

class Savings(Account): def interest(self): return self.balance * 4 / 100

s = Savings(10000)
s.deposit(1000)
print(s.interest())                       # 440.0

# Interface-style - only abstract methods; a class can follow many
class Payable(ABC): @abstractmethod def pay(self, amount): pass

class Refundable(ABC): @abstractmethod def refund(self, amount): pass

class UPIPayment(Payable, Refundable):    # implements TWO interfaces def pay(self, amount): return f"Paid Rs. {amount}" def refund(self, amount): return f"Refunded Rs. {amount}"

u = UPIPayment()
print(u.pay(500), "|", u.refund(200))     # Paid Rs. 500 | Refunded Rs. 200

```text
   Point              | Abstract class                | Interface
   -------------------+-------------------------------+-------------------------------
   Methods            | Abstract + normal (with code) | Only abstract (Java 8+ also
                      |                               | allows default methods)
   Variables          | Can have instance variables   | Only constants (Java)
   Constructor        | Yes                           | No
   Inheritance        | A class extends only ONE      | A class can implement MANY
                      | abstract class (Java)         | interfaces
   Relationship       | "is-a" (Savings IS an Account)| "can-do" (UPI CAN pay, CAN
                      |                               | refund)
   Use when           | Classes share common code     | Unrelated classes must follow
                      |                               | the same rules
   Python             | ABC with some abstract methods| ABC with only abstract methods
                      |                               | or typing.Protocol
   Real life          | Account rulebook (partly      | Driving licence rules (only
                      | written)                      | the must-dos)
```

**FAQ 1.6** -- Why does Python not support method overloading directly? How do you achieve it?

#### Why Python does not support it

**Definition:** In Python, a method name is just a variable inside the class. Writing a second method with the same name simply REPLACES the first, so only the last one exists. Also, Python does not check argument types at compile time, so it cannot choose a version by type like Java/C++ do.
**Simple:** In Python the newest definition overwrites the old one - like saving a contact with the same name twice; only the latest number stays.
**Example:** (shown in FAQ 1.2)  two show() methods -> calling show(1) gives "TypeError: missing 1 required positional argument".

#### How to achieve overloading in Python

**Definition:** Write ONE method that accepts different numbers or types of arguments, using default values, *args, or functools.singledispatchmethod.
**Example:** A single "Area" button on a calculator that works for a circle (1 value) or a rectangle (2 values).

1. Default arguments - optional parameters

class Area: def area(self, a, b=None): if b is None: return 3.14 * a * a            # circle: radius only return a * b                       # rectangle: length, breadth

ar = Area()
print(ar.area(5))        # 78.5
print(ar.area(4, 6))     # 24

2. *args - any number of arguments

class Calculator: def add(self, *numbers): return sum(numbers)

c = Calculator()
print(c.add(2, 3), c.add(2, 3, 4), c.add(1, 2, 3, 4, 5))   # 5 9 15

3. singledispatchmethod - different behaviour by argument TYPE (see the Bank.deposit cash/cheque example in FAQ 1.2)

Interview one-liner: "Python keeps only the last method with a given name,
so true overloading is not supported. We get the same effect with default
arguments, *args/**kwargs, or singledispatch. Overriding, however, is fully
supported."

### Q2. Differentiate compile-time errors, runtime exceptions, and logical errors. Give a code example of each and explain how you would diagnose it.

#### Compile-time (syntax) error

**Definition:** A mistake in the rules (grammar) of the language, caught BEFORE the program runs. The program does not start at all.
**Example:** Like a form rejected at the counter because a field is missing - it is never processed.
**Code:** Java:   int x = 10        // missing semicolon Python: print("hello"     # SyntaxError: '(' was never closed
**Diagnose:** Read the compiler/interpreter message and the line number; IDE red underlines show it immediately.

#### Runtime exception

**Definition:** The program starts fine but crashes WHILE running because an operation is impossible at that moment.
**Example:** A car starts fine but stops midway because the fuel ran out.
**Code:** marks = [80, 90] print(marks[5])        # IndexError print(10 / 0)          # ZeroDivisionError int("abc")             # ValueError
**Diagnose:** Read the stack trace (it shows the exact line), check the input values, and handle expected cases with try/except.

#### Logical error

**Definition:** The program runs without crashing but gives a WRONG answer because the logic or formula is wrong.
**Example:** A GPS that works perfectly but takes you to the wrong address.
**Code:** a, b = 80, 90 avg = a + b / 2        # gives 125.0, correct is (a+b)/2 = 85
**Diagnose:** Hardest to find - test with inputs whose answer you already know, use print statements / debugger breakpoints, and write unit tests.

Summary table: Type          | When found          | Program crashes? | Tool to find it --------------+---------------------+------------------+------------------ Compile-time  | Before running      | Never starts     | Compiler message Runtime       | While running       | Yes              | Stack trace Logical       | After seeing output | No (wrong result)| Tests, debugger

##### Q2 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 2.1** -- What is exception handling? Explain try, except, else, and finally with an example.

#### Exception

**Definition:** An error that happens WHILE the program is running (division by zero, file not found, invalid input), which stops the program if not handled.
**Example:** A car tyre puncture during a journey - the trip stops unless you have a spare tyre.

#### Exception handling

**Definition:** Catching runtime errors and responding to them properly, so the program does not crash and the user gets a clear message.
**Simple:** Exception handling is a "Plan B" for when something goes wrong while the program runs.
**Example:** An ATM shows "Insufficient balance" and returns your card instead of shutting down.

Blocks:
try     -> the risky code that might fail. (Example: entering the withdrawal amount.)
except  -> runs ONLY if an error happens in try; handles that error. (Example: "Invalid amount" / "Insufficient balance".)
else    -> runs ONLY if NO error happened in try. (Example: "Withdrawal successful".)
finally -> runs ALWAYS, error or not - used for clean-up (close file, close database connection, return card). (Example: "Thank you for using the ATM", card returned.)

def withdraw(balance, amount_text): try: amount = int(amount_text)                  # may raise ValueError if amount > balance: raise ValueError("Insufficient balance") balance -= amount except ValueError as e: print("Error:", e) else: print("Withdrawal successful. New balance:", balance) finally: print("Thank you for using the ATM") return balance

withdraw(5000, "2000")
# Withdrawal successful. New balance: 3000
# Thank you for using the ATM

withdraw(5000, "abc")
# Error: invalid literal for int() with base 10: 'abc'
# Thank you for using the ATM

withdraw(5000, "9000")
# Error: Insufficient balance
# Thank you for using the ATM

Custom exception (frequently asked):

class InsufficientBalanceError(Exception): pass

try: raise InsufficientBalanceError("Balance Rs. 500, requested Rs. 2000")
except InsufficientBalanceError as e: print("Custom error:", e)
# Custom error: Balance Rs. 500, requested Rs. 2000

Good practices:
- Catch SPECIFIC exceptions (ValueError, FileNotFoundError), not a bare "except:" that hides real bugs.
- Use finally (or "with open(...)") to always release files and connections.
- Do not use exceptions for normal flow; check simple conditions with if.

Interview one-liner: "try holds risky code, except handles the error, else
runs only on success, and finally always runs for clean-up."

### Q3. Explain Python's core data types and collections — mutability vs immutability, `is` vs `==`, and list/dict/set comprehensions with slicing. Give examples.

#### Mutability vs Immutability

**Definition:** A mutable object's contents can change after creation (list, dict, set); an immutable object's contents cannot (int, float, str, tuple, frozenset). This matters because mutable objects can be changed "in place," while immutable ones must be replaced entirely.
**Example:** A whiteboard (mutable — erase and rewrite) versus a printed photo (immutable — to "change" it you print a new one).

```python
a = [1, 2, 3]
b = a            # b points to the SAME list object
b.append(4)
print(a)         # [1, 2, 3, 4]  <- a changed too! (mutable, shared reference)

s1 = "hello"
s2 = s1
s2 += " world"   # creates a NEW string object
print(s1)        # "hello"  <- unchanged (immutable)
```

#### `is` vs `==`

**Definition:** `==` checks VALUE equality (do these objects hold the same data?). `is` checks IDENTITY — are these literally the SAME object in memory?
**Example:** Two identical twins (`==` true) are still two different people (`is` false).

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)    # True  -> same values
print(a is b)    # False -> different objects in memory

c = a
print(a is c)    # True  -> c is literally the same object as a
```

#### Comprehensions and Slicing

**Definition:** Comprehensions build a new list/dict/set in one concise expression instead of a manual loop + append. Slicing (`seq[start:stop:step]`) extracts a sub-sequence without a loop at all.
**Example:** Instead of writing a loop to filter and square even numbers, a list comprehension does it in one readable line.

```python
nums = [1, 2, 3, 4, 5, 6]

squares_of_evens = [n * n for n in nums if n % 2 == 0]   # [4, 16, 36]
square_map       = {n: n * n for n in nums}               # {1:1, 2:4, ...}
unique_remainders = {n % 3 for n in nums}                  # {0, 1, 2}

print(nums[1:4])      # [2, 3, 4]    start=1, stop=4
print(nums[::2])      # [1, 3, 5]    every 2nd element
print(nums[::-1])      # [6, 5, 4, 3, 2, 1]  reversed, via negative step
```

```text
Summary table:
   Type        | Mutable? | Example
   ------------+----------+------------------------
   int/float   | No       | 5, 3.14
   str         | No       | "hello"
   tuple       | No       | (1, 2, 3)
   frozenset   | No       | frozenset({1,2,3})
   list        | Yes      | [1, 2, 3]
   dict        | Yes      | {"a": 1}
   set         | Yes      | {1, 2, 3}
```

Interview one-liner: "`==` compares VALUES, `is` compares IDENTITY — always
use `is` only for `None`/singleton checks, never for value comparison.
Comprehensions and slicing exist to replace manual loops with concise,
Pythonic, often faster expressions."

##### Q3 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 3.1** -- What is the difference between mutable and immutable data types (with examples), and why are `int`, `float`, and `str` considered immutable?

#### Mutable vs Immutable — The Difference

**Definition:** A **mutable** object can have its CONTENTS changed after creation, while its identity (memory address / `id()`) stays the same. An **immutable** object can NEVER have its contents changed after creation — any operation that looks like it's "modifying" it is secretly creating and returning a brand-new object instead.
**Simple:** Mutable = a whiteboard — erase and rewrite the SAME board. Immutable = a printed photo — to "change" it, you don't edit the photo, you print an entirely new one and throw the old one away (or keep both).
**Example:** `list.append()` changes the same list in place; but `x = x + 1` on an int doesn't change the int 5 into 6 — it makes a brand-new int object 6 and reassigns the name `x` to point at it.

```python
# MUTABLE — same object, contents change, id() stays the same
lst = [1, 2, 3]
print(id(lst))
lst.append(4)
print(lst, id(lst))     # [1, 2, 3, 4]  <- SAME id as before, object was modified in place

# IMMUTABLE — "changing" it actually creates a NEW object, id() changes
x = 5
print(id(x))
x = x + 1
print(x, id(x))          # 6  <- DIFFERENT id — this is a brand-new int object

s = "cat"
print(id(s))
s = s + "s"
print(s, id(s))          # "cats"  <- DIFFERENT id — original "cat" string is untouched
```

```text
Quick comparison:
   Aspect              | Mutable (list/dict/set)      | Immutable (int/float/str/tuple)
   ---------------------+-------------------------------+----------------------------------
   Contents change?     | Yes, in place                 | No — a new object is created
   id() after "change"? | Stays the SAME                | Changes to a NEW object's id
   Usable as dict key?  | No (unhashable)                | Yes (hashable)
   Shared-reference risk| Yes — two names can see the    | No — each name safely holds its
                         | SAME mutated object            | own independent value
```

#### Why `int`, `float`, and `str` Are Considered Immutable

**Definition:** `int`, `float`, and `str` are immutable BY DESIGN in CPython — there is no method or operator that modifies their internal value in place. Every arithmetic operation, string concatenation, or case-conversion returns a NEW object, leaving the original untouched. This is a deliberate language design choice, not an accident, for several concrete reasons:
1. **Hashability (usable as dict keys / set members):** Python's `dict`/`set` rely on an object's hash staying CONSTANT for its whole lifetime. If an `int` or `str` could change value in place, its hash would change too, silently corrupting any dict/set it was used as a key in. Immutability guarantees the hash never changes.
2. **Safety when shared/passed around:** Since numbers and strings are passed by reference internally, if they were mutable, passing `5` or `"hello"` into a function could let that function secretly change the value everywhere else it's used. Immutability guarantees a value you hold can never be changed out from under you by other code.
3. **Caching/interning for performance:** CPython pre-creates and reuses small integers (-5 to 256) and some strings (identifiers, short literals) as shared singleton objects to save memory. This optimization is only safe BECAUSE they're immutable — if one "shared" `5` could be mutated, every variable holding `5` anywhere in the program would break.
4. **Thread-safety:** An immutable object can be freely shared across threads with zero risk of one thread corrupting it while another reads it — no locks needed.

**Example:** Because `str` is immutable and hashable, you can safely use a student's name as a dictionary key (`grades["Ravi"] = 90`); if strings were mutable, editing that name in place elsewhere could silently corrupt the dictionary's internal hash table.

```python
# Immutability enables safe dict keys — hash never changes
grades = {}
name = "Ravi"
grades[name] = 90
print(grades)              # {'Ravi': 90}  — safe because "Ravi" can never mutate

# CPython integer caching — only safe because ints are immutable
a = 100
b = 100
print(a is b)               # True — both point to the SAME cached int object (-5..256 range)

a = 1000
b = 1000
print(a is b)               # False (often) — outside the cached range, separate objects,
                             # but == still True since VALUES are equal either way
```

#### Full Program Example with Output

```python
def describe(name, before_id, after_id):
    status = "SAME object (mutated in place)" if before_id == after_id else "NEW object (original untouched)"
    print(f"{name}: {status}")

# Mutable: list
lst = [1, 2, 3]
before = id(lst)
lst.append(4)
describe("list.append()", before, id(lst))

# Immutable: int
n = 10
before = id(n)
n += 1
describe("int += 1", before, id(n))

# Immutable: str
s = "hi"
before = id(s)
s += "!"
describe("str += '!'", before, id(s))

# Why immutability matters: safe dict keys
grades = {"Ravi": 90}
print("Ravi's grade:", grades["Ravi"])

# Why immutability matters: integer caching
a, b = 50, 50
print("a is b (cached small int):", a is b)
```

Output:
```
list.append(): SAME object (mutated in place)
int += 1: NEW object (original untouched)
str += '!': NEW object (original untouched)
Ravi's grade: 90
a is b (cached small int): True
```

Interview one-liner: "Mutable objects can be changed in place (`id()`
stays the same); immutable objects can't — any 'change' actually
creates a brand-new object (`id()` changes). `int`/`float`/`str` are
immutable by design so they stay safely hashable (usable as dict keys),
safe to share across functions and threads without side effects, and
safe for CPython to cache/intern for performance — none of that would
be safe if their values could silently change in place."

### Q4. Explain how functions, scope, and closures work in Python — `*args`/`**kwargs`, the LEGB scope rule, lambda functions, and closures with `nonlocal`.

#### `*args` and `**kwargs`

**Definition:** `*args` collects any extra POSITIONAL arguments into a tuple; `**kwargs` collects any extra KEYWORD arguments into a dict. They let a function accept a flexible, unknown number of arguments.
**Example:** A pizza order form that takes a flexible list of toppings (`*args`) plus optional named extras like `size="large"` (`**kwargs`).

```python
def order_pizza(*toppings, **options):
    print("Toppings:", toppings)
    print("Options:", options)

order_pizza("cheese", "olives", size="large", extra_cheese=True)
# Toppings: ('cheese', 'olives')
# Options: {'size': 'large', 'extra_cheese': True}
```

#### LEGB Scope Rule

**Definition:** When Python looks up a name, it searches in this order: **L**ocal (current function) -> **E**nclosing (any outer function) -> **G**lobal (module level) -> **B**uilt-in (Python's own names like `len`, `print`). The first match wins.
**Example:** Looking for a word's meaning — first check your own notes (Local), then your notebook (Enclosing), then the class dictionary (Global), then a full dictionary (Built-in).

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)       # "local"  <- found immediately in Local scope
    inner()
    print(x)           # "enclosing"

outer()
print(x)               # "global"
```

#### Lambda Functions

**Definition:** A lambda is a small, anonymous, single-expression function — used for short throwaway logic, often passed to `sorted()`, `map()`, `filter()`.
**Example:** `lambda x: x * 2` is the quick, unnamed version of `def double(x): return x * 2`.

```python
people = [("Ravi", 23), ("Sita", 19), ("Arun", 31)]
people.sort(key=lambda p: p[1])     # sort by age
print(people)   # [('Sita', 19), ('Ravi', 23), ('Arun', 31)]
```

#### Closures and `nonlocal`

**Definition:** A closure is an inner function that "remembers" variables from its enclosing function's scope, even after the outer function has finished running. `nonlocal` lets the inner function MODIFY (not just read) that enclosing variable.
**Example:** A bank counter with its own private running total that only its own `deposit` function can update — the counter "remembers" the total between calls.

```python
def make_counter():
    count = 0
    def increment():
        nonlocal count     # without this, count += 1 would raise an error
        count += 1
        return count
    return increment

counter = make_counter()
print(counter())   # 1
print(counter())   # 2   <- "count" is remembered between calls
```

Interview one-liner: "`*args`/`**kwargs` give flexible function signatures.
LEGB is the order Python searches for a name. A closure is a function that
carries its enclosing scope's variables with it; `nonlocal` is required
only when the inner function needs to REASSIGN (not just read) one of
them."

### Q5. Beyond basic OOP (encapsulation/abstraction/inheritance/polymorphism), explain dunder methods, static vs class methods, dataclasses, and the Method Resolution Order (MRO) in Python. Briefly cover common design patterns too.

#### Dunder (Magic) Methods

**Definition:** Methods with double underscores (`__init__`, `__str__`, `__eq__`, `__add__`, etc.) that let a custom class plug into Python's built-in syntax and functions (`print()`, `+`, `==`, `len()`, `for ... in`).
**Example:** Defining `__add__` on a `Money` class lets you write `price1 + price2` instead of `price1.add(price2)`.

```python
class Money:
    def __init__(self, amount):
        self.amount = amount
    def __add__(self, other):          # enables price1 + price2
        return Money(self.amount + other.amount)
    def __repr__(self):                 # enables print(price1)
        return f"Rs.{self.amount}"

print(Money(100) + Money(50))   # Rs.150
```

#### Static Methods vs Class Methods vs Instance Methods

**Definition:** An **instance method** (`self`) operates on one object's data. A **class method** (`@classmethod`, `cls`) operates on the CLASS itself (e.g., alternative constructors) and is inherited correctly by subclasses. A **static method** (`@staticmethod`) is just a regular function placed inside a class for organization — it needs neither `self` nor `cls`.
**Example:** `Pizza.from_size("large")` (classmethod — builds a Pizza differently) versus `Pizza.is_valid_size("large")` (staticmethod — a plain utility check unrelated to any specific object).

```python
class Pizza:
    def __init__(self, size):
        self.size = size
    @classmethod
    def from_size_name(cls, name):              # alternative constructor
        sizes = {"small": 8, "medium": 12, "large": 16}
        return cls(sizes[name])
    @staticmethod
    def is_valid_size(inches):                  # no self/cls needed
        return 6 <= inches <= 20

p = Pizza.from_size_name("large")
print(p.size, Pizza.is_valid_size(16))   # 16 True
```

#### Dataclasses

**Definition:** `@dataclass` auto-generates boilerplate (`__init__`, `__repr__`, `__eq__`) for classes that are mainly containers for data, saving you from writing it by hand.
**Example:** A `Point(x, y)` class — normally needs `__init__`, `__repr__`, `__eq__` written manually; a dataclass generates all three automatically.

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p1, p2 = Point(1, 2), Point(1, 2)
print(p1)          # Point(x=1, y=2)   <- auto __repr__
print(p1 == p2)    # True              <- auto __eq__ (by value, not identity)
```

#### Method Resolution Order (MRO)

**Definition:** When a class inherits from multiple parents, MRO is the specific ORDER Python searches through classes to find a method — computed using the C3 linearization algorithm. `ClassName.__mro__` shows this order.
**Example:** A diamond inheritance (`D` inherits `B` and `C`, both inherit `A`) — MRO decides whether `B`'s or `C`'s version of a shared method wins.

```python
class A:
    def greet(self): return "A"
class B(A):
    def greet(self): return "B"
class C(A):
    def greet(self): return "C"
class D(B, C):
    pass

print(D().greet())        # "B"  <- B comes before C in D's MRO
print(D.__mro__)          # (D, B, C, A, object)
```

#### Common Design Patterns (brief)

```text
   Pattern   | Idea                                  | Python example
   ----------+---------------------------------------+---------------------------
   Singleton | Only ONE instance of a class ever      | A single shared DB
             | exists                                 | connection object
   Factory   | A method decides WHICH class to        | Pizza.from_size_name()
             | instantiate                            | above
   Strategy  | Swap an algorithm/behavior at runtime  | sorted(key=...) — the key
             | by passing in a function/object        | function IS the strategy
   Observer  | Objects subscribe to be notified of    | Event listeners, pub-sub
             | changes in another object              | systems
```

Interview one-liner: "Dunder methods let your objects behave like built-in
types. Use `@staticmethod` for a utility function, `@classmethod` for an
alternative constructor, and plain methods when you need `self`.
Dataclasses remove boilerplate for data-holding classes. MRO (via C3
linearization) decides which parent's method wins in multiple
inheritance — `ClassName.__mro__` always shows you the exact order."

##### Q5 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 5.1** -- Can you show full working code for the Singleton, Factory, Strategy, and Observer design patterns in Python?

#### Design Patterns — Full Code

**Definition:** A design pattern is a reusable, named SOLUTION to a common software design problem — not a library, just a proven way of structuring code. The table in the main answer gave the idea; here's runnable code for each.
**Simple:** Singleton = "only one," Factory = "a method that builds the right object for you," Strategy = "swap the algorithm without changing the caller," Observer = "subscribers get notified automatically."

```python
# SINGLETON — only one instance ever exists
class DBConnection:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

a, b = DBConnection(), DBConnection()
print(a is b)   # True — same object both times

# FACTORY — a function/method decides WHICH class to build
class Dog:
    def speak(self): return "Woof"
class Cat:
    def speak(self): return "Meow"

def animal_factory(kind):
    return {"dog": Dog, "cat": Cat}[kind]()

print(animal_factory("cat").speak())   # Meow

# STRATEGY — swap the algorithm at runtime via a passed-in function
def pay_with_card(amount): print(f"Paid {amount} by card")
def pay_with_upi(amount): print(f"Paid {amount} by UPI")

def checkout(amount, strategy):
    strategy(amount)                   # strategy IS the swappable algorithm

checkout(500, pay_with_upi)            # Paid 500 by UPI

# OBSERVER — subscribers get notified when something changes
class Publisher:
    def __init__(self):
        self._subscribers = []
    def subscribe(self, fn):
        self._subscribers.append(fn)
    def notify(self, event):
        for fn in self._subscribers:
            fn(event)

pub = Publisher()
pub.subscribe(lambda e: print(f"Logger saw: {e}"))
pub.subscribe(lambda e: print(f"Emailer saw: {e}"))
pub.notify("order_placed")             # both subscribers fire
```

Output:
```
True
Meow
Paid 500 by UPI
Logger saw: order_placed
Emailer saw: order_placed
```

**FAQ 5.2** -- What are metaclasses and descriptors in Python, conceptually?

#### Metaclasses and Descriptors

**Definition:** A **metaclass** is "the class of a class" — just as an object is created from a class, a class itself is created from its metaclass (`type` by default). Overriding a metaclass lets you control HOW classes themselves get built (e.g., auto-registering every subclass). A **descriptor** is an object that customizes attribute access (`__get__`/`__set__`) when placed as a CLASS attribute — it's the mechanism underneath `@property`.
**Simple:** A metaclass controls class CREATION ("how are classes built?"). A descriptor controls attribute ACCESS ("what happens when you read/write `obj.x`?"). Both are advanced, rarely hand-written, but explain a lot of "magic" in frameworks (Django models, `@property`).
**Example:** `@property` quietly uses a descriptor behind the scenes to turn `obj.value` into a method call; Django's `ModelBase` metaclass is why defining a model class automatically registers it and builds database fields.

```python
# DESCRIPTOR — customizes what happens on get/set
class PositiveNumber:
    def __set_name__(self, owner, name):
        self.name = "_" + name
    def __get__(self, obj, owner):
        return getattr(obj, self.name)
    def __set__(self, obj, value):
        if value < 0:
            raise ValueError("must be positive")
        setattr(obj, self.name, value)

class Account:
    balance = PositiveNumber()        # descriptor as a CLASS attribute
    def __init__(self, balance):
        self.balance = balance        # goes through __set__ automatically

a = Account(100)
print(a.balance)      # 100 — goes through __get__
# a.balance = -5      # raises ValueError — validation happens transparently

# METACLASS — controls how the CLASS itself is built
class RegistryMeta(type):
    registry = []
    def __new__(mcs, name, bases, ns):
        cls = super().__new__(mcs, name, bases, ns)
        mcs.registry.append(cls)       # auto-register every class using this metaclass
        return cls

class Plugin(metaclass=RegistryMeta):
    pass

print(RegistryMeta.registry)   # [<class 'Plugin'>] — registered automatically on creation
```

#### Full Program Example with Output

```python
class PositiveNumber:
    def __set_name__(self, owner, name):
        self.name = "_" + name
    def __get__(self, obj, owner):
        return getattr(obj, self.name)
    def __set__(self, obj, value):
        if value < 0:
            raise ValueError("must be positive")
        setattr(obj, self.name, value)

class Account:
    balance = PositiveNumber()
    def __init__(self, balance):
        self.balance = balance

class RegistryMeta(type):
    registry = []
    def __new__(mcs, name, bases, ns):
        cls = super().__new__(mcs, name, bases, ns)
        mcs.registry.append(cls)
        return cls

class Plugin(metaclass=RegistryMeta):
    pass

a = Account(100)
print("Balance:", a.balance)

try:
    a.balance = -5
except ValueError as e:
    print("Validation blocked it:", e)

print("Registered plugins:", RegistryMeta.registry)
```

Output:
```
Balance: 100
Validation blocked it: must be positive
Registered plugins: [<class '__main__.Plugin'>]
```

**FAQ 5.3** -- What are the sliding window and two-pointer patterns, and how do you write them idiomatically in Python?

#### Sliding Window and Two-Pointer Patterns

**Definition:** The **two-pointer** pattern uses two index variables moving through a sequence (often from opposite ends, or at different speeds) to avoid nested loops. The **sliding window** pattern maintains a running "window" (a contiguous subrange) that expands/shrinks as you scan once through the data — avoiding recomputation from scratch at every position.
**Simple:** Two-pointer = "two fingers walking through the list together." Sliding window = "a rectangle you slide across the list, growing or shrinking it instead of redrawing it every time."
**Example:** Two-pointer to check if a list has a pair summing to a target (on a sorted list); sliding window to find the longest substring without repeating characters.

```python
# TWO-POINTER — pair summing to target in a SORTED list, O(n) instead of O(n^2)
def has_pair_with_sum(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        current = nums[left] + nums[right]
        if current == target:
            return True
        elif current < target:
            left += 1          # need a bigger sum -> move left pointer right
        else:
            right -= 1         # need a smaller sum -> move right pointer left
    return False

print(has_pair_with_sum([1, 3, 5, 8, 11], 14))   # True  (3 + 11)

# SLIDING WINDOW — longest substring without repeating characters
def longest_unique_substring(s):
    seen = {}
    start = max_len = 0
    for end, ch in enumerate(s):
        if ch in seen and seen[ch] >= start:
            start = seen[ch] + 1       # shrink window from the left
        seen[ch] = end
        max_len = max(max_len, end - start + 1)   # grow window from the right
    return max_len

print(longest_unique_substring("abcabcbb"))   # 3  ("abc")
```

#### Full Program Example with Output

```python
def has_pair_with_sum(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        current = nums[left] + nums[right]
        if current == target:
            return True
        elif current < target:
            left += 1
        else:
            right -= 1
    return False

def longest_unique_substring(s):
    seen = {}
    start = max_len = 0
    for end, ch in enumerate(s):
        if ch in seen and seen[ch] >= start:
            start = seen[ch] + 1
        seen[ch] = end
        max_len = max(max_len, end - start + 1)
    return max_len

print("Pair summing to 14:", has_pair_with_sum([1, 3, 5, 8, 11], 14))
print("Pair summing to 20:", has_pair_with_sum([1, 3, 5, 8, 11], 20))
print("Longest unique substring in 'abcabcbb':", longest_unique_substring("abcabcbb"))
print("Longest unique substring in 'bbbbb':", longest_unique_substring("bbbbb"))
```

Output:
```
Pair summing to 14: True
Pair summing to 20: False
Longest unique substring in 'abcabcbb': 3
Longest unique substring in 'bbbbb': 1
```

**FAQ 5.4** -- What does "writing clean, Pythonic code" mean in practice — PEP 8, the "Zen of Python," and idiomatic constructs?

#### Pythonic Code — PEP 8 and the Zen of Python

**Definition:** **PEP 8** is Python's official style guide (naming conventions, line length, whitespace, import order). The **"Zen of Python"** (`import this`) is a set of guiding philosophies ("Simple is better than complex," "Readability counts") behind idiomatic Python. "Pythonic" code favors built-in language features (comprehensions, `enumerate`, context managers, unpacking) over manually rewriting what Python already gives you for free.
**Simple:** Non-Pythonic code often looks like code translated from another language (C-style index loops, manual flag variables); Pythonic code reads close to plain English and uses the tools the language hands you.
**Example:** Looping with `for i in range(len(items)): print(i, items[i])` versus the Pythonic `for i, item in enumerate(items): print(i, item)`.

```python
# NOT Pythonic — manual indexing, manual resource handling, verbose
items = ["a", "b", "c"]
result = []
for i in range(len(items)):
    if items[i] != "b":
        result.append(items[i].upper())
f = open("out.txt", "w")
f.write(str(result))
f.close()

# Pythonic — comprehension, enumerate, context manager, unpacking
items = ["a", "b", "c"]
result = [item.upper() for item in items if item != "b"]   # comprehension
for i, item in enumerate(items):                           # no manual index var
    pass
with open("out.txt", "w") as f:                             # auto-closes, even on error
    f.write(str(result))

a, b, *rest = [1, 2, 3, 4]      # unpacking instead of manual indexing
print(a, b, rest)               # 1 2 [3, 4]
```

#### Full Program Example with Output

```python
items = ["apple", "b", "cherry"]

# Non-Pythonic — manual indexing
result_manual = []
for i in range(len(items)):
    if items[i] != "b":
        result_manual.append(items[i].upper())
print("Manual loop result:", result_manual)

# Pythonic — comprehension
result_comprehension = [item.upper() for item in items if item != "b"]
print("Comprehension result:", result_comprehension)

for i, item in enumerate(items):
    print(f"  index {i}: {item}")

a, b, *rest = [1, 2, 3, 4]
print("Unpacked:", a, b, rest)
```

Output:
```
Manual loop result: ['APPLE', 'CHERRY']
Comprehension result: ['APPLE', 'CHERRY']
  index 0: apple
  index 1: b
  index 2: cherry
Unpacked: 1 2 [3, 4]
```

**FAQ 5.5** -- How do you choose between Python's built-in `list`/`dict`/`set`/`tuple`/`deque` for a given problem, and how does that map to real systems and ML pipelines?

#### Choosing list / dict / set / tuple / deque

**Definition:** Each built-in optimizes for a different access pattern: `list` — ordered, indexable, allows duplicates; `dict` — fast O(1) key lookup, ordered since Python 3.7; `set` — fast O(1) membership test, no duplicates, unordered; `tuple` — immutable, ordered, hashable (usable as a dict key); `deque` (`collections.deque`) — fast O(1) append/pop from BOTH ends, unlike `list`'s O(n) pop-from-front.
**Simple:** Need order + duplicates + index access → `list`. Need "look up by name instantly" → `dict`. Need "is X already here?" fast → `set`. Need a fixed, hashable bundle → `tuple`. Need a queue/sliding window where you add/remove from both ends → `deque`.
**Example:** A web server's request log is a `list` (ordered history); a user-ID → session cache is a `dict` (instant lookup); deduplicating seen URLs in a crawler is a `set`; a `(latitude, longitude)` pair used as a dict key is a `tuple`; a sliding-window buffer for the last N sensor readings in an ML pipeline is a `deque(maxlen=N)`.

```python
from collections import deque

# dict — O(1) lookup, used everywhere for caches / feature stores
user_cache = {"u1": {"name": "Ravi"}, "u2": {"name": "Sita"}}

# set — O(1) membership check, used for deduplication
seen_urls = set()
seen_urls.add("site.com/page1")
print("site.com/page1" in seen_urls)   # True, O(1)

# tuple — immutable + hashable, usable as a dict key
grid_cache = {(0, 0): "start", (5, 5): "goal"}

# deque — O(1) append/pop both ends, perfect for a sliding window of recent data
recent_readings = deque(maxlen=3)       # ML pipeline: keep only last 3 sensor values
for reading in [10, 12, 15, 20]:
    recent_readings.append(reading)     # oldest auto-evicted once full
print(recent_readings)                  # deque([12, 15, 20], maxlen=3)
```

```text
Real-world mapping:
   Structure | Shows up as
   ----------+---------------------------------------------------------
   list      | Query result rows, ordered event logs, batch of records
   dict      | Caches, config objects, JSON payloads, feature dicts
   set       | Deduplication, "has this been processed?" checks, index sets
   tuple     | Composite dict keys, immutable records, function return bundles
   deque     | Sliding-window buffers, BFS queues, rate limiters, streaming windows
```

#### Full Program Example with Output

```python
from collections import deque

event_log = ["login", "click", "logout"]              # list
user_cache = {"u1": "Ravi", "u2": "Sita"}              # dict
seen_urls = set()
seen_urls.add("site.com/page1")
grid_cache = {(0, 0): "start", (5, 5): "goal"}         # tuple key
recent_readings = deque(maxlen=3)

for reading in [10, 12, 15, 20]:
    recent_readings.append(reading)

print("Event log:", event_log)
print("User cache lookup:", user_cache["u2"])
print("'site.com/page1' seen?", "site.com/page1" in seen_urls)
print("Grid cache at (0,0):", grid_cache[(0, 0)])
print("Recent readings (sliding window):", recent_readings)
```

Output:
```
Event log: ['login', 'click', 'logout']
User cache lookup: Sita
'site.com/page1' seen? True
Grid cache at (0,0): start
Recent readings (sliding window): deque([12, 15, 20], maxlen=3)
```

Interview one-liner: "Design patterns (Singleton/Factory/Strategy/
Observer) solve recurring structural problems with named, reusable
solutions. Metaclasses control how CLASSES get built; descriptors
control attribute access on INSTANCES — both power frameworks' 'magic.'
Sliding window and two-pointer turn O(n^2) brute-force scans into O(n).
Pythonic code leans on comprehensions, enumerate, context managers, and
unpacking instead of manual C-style loops. And choosing list/dict/set/
tuple/deque always comes down to one question: what access pattern do
I actually need — order, lookup, uniqueness, immutability, or
double-ended speed?"

### Q6. Explain iterators, generators, and decorators in Python — the iterator protocol, `yield`, and how to write and use decorators (including `functools`).

#### Iterators and the Iterator Protocol

**Definition:** An **iterable** is anything you can loop over (`__iter__` returns an iterator). An **iterator** is an object with `__next__`, which returns the next value each call and raises `StopIteration` when exhausted. `for x in obj` is really just repeatedly calling `next()` under the hood.
**Example:** A ticket dispenser (iterator) that hands out the next number each time you press the button, until it runs out.

```python
class Countdown:
    def __init__(self, start):
        self.current = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

for n in Countdown(3):
    print(n)          # 3  2  1
```

#### Generators (`yield`)

**Definition:** A generator is a simpler way to write an iterator — a function using `yield` automatically becomes a generator, PAUSING at each `yield` and resuming right there on the next call. This is LAZY — values are produced one at a time, not all stored in memory at once.
**Example:** A generator reading a huge log file one line at a time, instead of loading the entire file into memory.

```python
def countdown(start):
    while start > 0:
        yield start        # pauses here, returns start, resumes next call
        start -= 1

for n in countdown(3):
    print(n)               # 3  2  1

squares = (n * n for n in range(1000000))   # generator expression — O(1) memory
```

#### Decorators

**Definition:** A decorator is a function that wraps ANOTHER function to add behavior (logging, timing, access control) WITHOUT modifying the original function's code. `@decorator` above a function is shorthand for `func = decorator(func)`.
**Example:** A security guard (decorator) standing in front of a shop (the function) — checks ID before letting the original function run, without changing the shop itself.

```python
import functools, time

def timer(func):
    @functools.wraps(func)            # preserves func's name/docstring
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.4f}s")
        return result
    return wrapper

@timer
def slow_add(a, b):
    time.sleep(0.1)
    return a + b

slow_add(2, 3)   # slow_add took 0.1003s
```

#### `functools` Highlights

```text
   Tool               | What it does
   -------------------+----------------------------------------------------
   lru_cache          | Caches a function's results by its arguments
                       | (memoization) — repeat calls with same args are O(1)
   partial            | "Pre-fills" some arguments of a function, returning
                       | a new callable with fewer required arguments
   singledispatch     | Lets ONE function behave differently based on the
                       | TYPE of its first argument (a form of overloading)
   wraps              | Used inside a decorator to preserve the wrapped
                       | function's __name__, __doc__, etc.
```

Interview one-liner: "Any object with `__iter__`/`__next__` is an iterator;
`yield` is the easy way to write one without the boilerplate. Generators
are lazy — they produce one value at a time, which is why they're used
for huge or infinite sequences. A decorator is just a function that takes
a function and returns a (usually wrapped) function — `functools.wraps`
keeps the wrapped function's identity intact."

### Q7. Explain Python's module/package/import system, virtual environments, and file handling (text, CSV, JSON, `pathlib`).

#### Modules, Packages, and Imports

**Definition:** A **module** is a single `.py` file. A **package** is a folder of modules containing an `__init__.py` (marking it importable as a package). `import` loads a module ONCE per process and caches it in `sys.modules`; re-importing reuses the cached version.
**Example:** A module is one chapter of a book; a package is the whole book (a folder of chapters) with a table of contents (`__init__.py`).

```python
# project structure:
#   mypackage/
#     __init__.py
#     utils.py
#     math_ops.py

from mypackage.utils import helper_fn      # absolute import
from . import math_ops                      # relative import (inside the package)
```

#### Virtual Environments

**Definition:** A virtual environment is an ISOLATED Python installation + package set for one project, so different projects can use different (even conflicting) library versions without interfering with each other or the system Python.
**Example:** Two separate project folders, each with their OWN toolbox of libraries, instead of one shared toolbox that both projects fight over.

```bash
python -m venv venv              # create a virtual environment
source venv/bin/activate         # activate it (Linux/Mac)
venv\Scripts\activate            # activate it (Windows)
pip install -r requirements.txt  # install this project's exact dependencies
```

#### File Handling — Text, CSV, JSON

**Definition:** Python's `with open(...)` context manager guarantees a file is properly closed even if an error occurs inside the block. The `csv` and `json` modules handle their respective formats without manual string parsing.
**Example:** Reading a spreadsheet export (CSV) or an API response (JSON) directly into Python objects.

```python
with open("notes.txt", "w") as f:
    f.write("hello\n")            # file auto-closed when block exits

import csv, json

with open("students.csv") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["marks"])

with open("config.json") as f:
    config = json.load(f)         # JSON text -> Python dict
```

#### `pathlib` vs `os.path`

**Definition:** `pathlib.Path` represents file paths as OBJECTS (with methods like `.exists()`, `.name`, `/` for joining) instead of plain strings manipulated via `os.path` functions — considered more modern and readable.
**Example:** `Path("data") / "file.csv"` reads naturally, versus `os.path.join("data", "file.csv")`.

```python
from pathlib import Path

p = Path("data") / "file.csv"
print(p.exists(), p.suffix, p.stem)   # True .csv file
```

Interview one-liner: "Modules are files, packages are folders of modules
with `__init__.py`. Virtual environments isolate dependencies PER
PROJECT — always use one, never install packages globally. `with open(...)`
guarantees cleanup; `csv`/`json` avoid manual parsing; `pathlib` is the
modern, object-oriented way to handle file paths."

### Q8. Explain Python's memory management — reference counting, garbage collection, the GIL, the mutable default argument pitfall, and shallow vs deep copy.

#### Reference Counting and Garbage Collection

**Definition:** Every Python object has a reference count — the number of names/containers pointing to it. When it hits zero, the memory is freed IMMEDIATELY. A separate cyclic garbage collector additionally detects and cleans up REFERENCE CYCLES (e.g., two objects pointing to each other) that reference counting alone can't free.
**Example:** A library book (object) with multiple borrowers (references) — once the LAST borrower returns it, the book goes back on the shelf (memory freed) immediately; but two books that each reference the other would never hit zero without a separate "cycle-detecting librarian" (the GC).

```python
import sys
a = [1, 2, 3]
print(sys.getrefcount(a))   # includes the temporary reference from getrefcount itself
b = a
print(sys.getrefcount(a))   # increased by 1 -> one more name points to it
```

#### The GIL (Global Interpreter Lock)

**Definition:** The GIL is a lock that allows only ONE thread to execute Python BYTECODE at a time, even on a multi-core machine. This simplifies memory management (no need for fine-grained locks everywhere) but means pure-Python THREADS don't get true CPU parallelism.
**Example:** One single checkout counter (the GIL) in a store, even if there are multiple cashiers (threads) — only one can actually process a sale at any instant.
See Question 9 for how this affects the choice between threading, multiprocessing, and asyncio.

#### Mutable Default Argument Pitfall

**Definition:** A default argument value is created ONCE, when the function is DEFINED — not each time it's called. Using a mutable object (like `[]`) as a default means every call that doesn't pass that argument SHARES the same object, silently accumulating state across calls.
**Example:** Handing out the SAME shared notebook to every new customer by mistake, instead of a fresh one each time.

```python
def add_item(item, cart=[]):        # BUG: cart is created ONCE
    cart.append(item)
    return cart

print(add_item("apple"))    # ['apple']
print(add_item("banana"))   # ['apple', 'banana']   <- unexpected! same list reused

def add_item_fixed(item, cart=None):
    if cart is None:
        cart = []                   # fresh list every call
    cart.append(item)
    return cart
```

#### Shallow Copy vs Deep Copy

**Definition:** A **shallow copy** creates a new outer container, but its elements still point to the SAME inner objects as the original. A **deep copy** recursively copies EVERY nested object, so the copy is fully independent.
**Example:** Photocopying a folder's cover (shallow — the papers inside are still the originals) versus photocopying every single page inside too (deep — fully independent copy).

```python
import copy
original = [[1, 2], [3, 4]]

shallow = copy.copy(original)
shallow[0].append(99)
print(original)   # [[1, 2, 99], [3, 4]]   <- inner list was SHARED, original changed!

deep = copy.deepcopy(original)
deep[0].append(100)
print(original)   # unaffected — deep copy was fully independent
```

Interview one-liner: "CPython frees memory immediately via reference
counting, with a cyclic GC as backup for reference cycles. The GIL
means Python threads don't give true CPU parallelism (use
multiprocessing or asyncio instead for that — see Question 9). Never
use a mutable default argument — use `None` and create the mutable
object INSIDE the function. Shallow copy duplicates only the outer
container; deep copy duplicates everything, recursively."

### Q9. Explain concurrency and parallelism in Python — threading vs multiprocessing vs `asyncio`, and when to use each.

#### Threading

**Definition:** Multiple threads run within the SAME process, sharing memory, but — because of the GIL — only one thread executes Python bytecode at a time. Threading is still useful for I/O-BOUND work (network calls, file reads, waiting on a database) because the GIL is RELEASED during I/O waits, letting other threads run.
**Example:** Several clerks (threads) sharing one phone line (the GIL) — only one talks at a time, but while one is "on hold" waiting for the other party (I/O wait), another clerk can use the line.

```python
import threading, time

def download(name):
    time.sleep(1)          # simulates I/O wait — GIL released here
    print(f"{name} done")

threads = [threading.Thread(target=download, args=(f"file{i}",)) for i in range(3)]
for t in threads: t.start()
for t in threads: t.join()
# all 3 "downloads" finish in ~1 second total, not 3 — I/O overlaps
```

#### Multiprocessing

**Definition:** Multiple SEPARATE processes, each with its OWN Python interpreter and memory space (and its own GIL) — giving TRUE parallelism across CPU cores. Best for CPU-BOUND work (heavy computation) where the GIL would otherwise block true parallel execution.
**Example:** Several independent workers (processes), each with their OWN desk and tools, working on separate chunks of a big calculation at the same time.

```python
from multiprocessing import Pool

def square(n):
    return n * n

if __name__ == "__main__":
    with Pool(4) as p:
        print(p.map(square, [1, 2, 3, 4]))   # [1, 4, 9, 16] — computed in parallel
```

#### `asyncio`

**Definition:** A SINGLE-threaded concurrency model using an event loop: `async def` functions (coroutines) voluntarily `await` (pause) at I/O points, letting the event loop run OTHER coroutines in the meantime — all without the overhead of threads or processes.
**Example:** One very efficient waiter (the event loop) who takes an order from table 1, then WHILE that order is being cooked, takes table 2's order, then table 3's — never standing idle waiting for one table.

```python
import asyncio

async def download(name):
    await asyncio.sleep(1)       # non-blocking "wait"
    print(f"{name} done")

async def main():
    await asyncio.gather(download("file1"), download("file2"), download("file3"))

asyncio.run(main())
# all 3 finish in ~1 second, using just ONE thread
```

#### Choosing the Right Model

```text
   Workload type        | Best choice      | Why
   ----------------------+-------------------+------------------------------------
   I/O-bound, many tasks | asyncio           | Lowest overhead, scales to thousands
                         |                   | of concurrent tasks on one thread
   I/O-bound, simpler    | threading         | Easier to retrofit onto existing
   code / using libs     |                   | blocking (non-async) libraries
   that aren't async     |                   |
   CPU-bound (heavy math,| multiprocessing   | True parallelism across CPU cores —
   data processing)      |                   | sidesteps the GIL entirely
```

Interview one-liner: "The GIL means Python threads don't parallelize CPU
work — use threading only for I/O-bound tasks (it still helps there,
since I/O releases the GIL). Use multiprocessing for CPU-bound work to
get real parallelism across cores. Use asyncio for massively concurrent
I/O-bound work (thousands of simultaneous network calls) with the
lowest overhead, at the cost of needing `async`/`await`-aware code."

##### Q9 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 9.1** -- What's the difference between threading and multiprocessing, and exactly when does the GIL matter?

#### Threading vs Multiprocessing — When the GIL Matters

**Definition:** The GIL (Global Interpreter Lock) is a single lock that allows only ONE thread, in ONE process, to execute Python bytecode at any instant — even on a multi-core machine. Threads share the SAME process memory, so switching between them is cheap, but the GIL means two threads never run Python code truly simultaneously. Processes each get their OWN interpreter and OWN GIL, so they run on separate cores at the same time, at the cost of higher memory use and slower inter-process communication (data must be pickled/copied, not shared directly).
**Simple:** The GIL only matters when code is actually BUSY computing in Python. During I/O waits (network, disk, `sleep`), the GIL is released, so threads overlap fine. During heavy pure-Python computation (loops, math), the GIL blocks real parallelism — only multiprocessing escapes that.
**Example:** Hashing a million passwords in a tight Python loop across 4 threads is barely faster than 1 thread (GIL serializes the CPU work); the same job across 4 processes runs close to 4x faster.

```python
# CPU-bound: threading barely helps because of the GIL
import threading, time

def cpu_work():
    total = 0
    for i in range(20_000_000):
        total += i

start = time.time()
threads = [threading.Thread(target=cpu_work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print("threading:", time.time() - start)   # not ~4x faster — GIL serializes

# Compare with multiprocessing.Pool for the same cpu_work -> near-linear speedup
```

#### Full Program Example with Output

```python
import threading, time

def cpu_work(n):
    total = 0
    for i in range(n):
        total += i
    return total

N = 5_000_000

# Sequential: run the same work 4 times, one after another
start = time.time()
for _ in range(4):
    cpu_work(N)
sequential_time = time.time() - start

# Threaded: same total work, split across 4 threads
start = time.time()
threads = [threading.Thread(target=cpu_work, args=(N,)) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
threaded_time = time.time() - start

print(f"Sequential time: {sequential_time:.2f}s")
print(f"Threaded time:   {threaded_time:.2f}s")
print("Threading did NOT give a ~4x speedup, because of the GIL.")
```

Output (exact seconds vary by machine, but threaded time always stays
close to sequential time for CPU-bound work — never close to 4x faster):
```
Sequential time: 1.40s
Threaded time:   1.46s
Threading did NOT give a ~4x speedup, because of the GIL.
```

**FAQ 9.2** -- What is the asyncio event loop, and how do `async`/`await`, coroutines, and tasks fit together?

#### asyncio Event Loop, Coroutines, and Tasks

**Definition:** The **event loop** is the single-threaded scheduler that keeps running, picking the next ready piece of work to execute. An `async def` function, when called, returns a **coroutine** object — it does NOT run yet. `await` pauses the current coroutine at an I/O point and hands control back to the event loop so it can run something else. A **task** (`asyncio.create_task()`) wraps a coroutine so the event loop starts running it concurrently in the background, rather than waiting for it to be awaited directly.
**Simple:** A coroutine is a "recipe that hasn't started cooking." `await` is "pause this recipe, go stir another pot, come back when this one's ready." A task is "start cooking this recipe NOW, in the background, and let me check on it later."
**Example:** Three kettles (coroutines) put on the stove as tasks — the event loop (the cook) switches between them, letting all three boil "at once" on one stove, instead of boiling them one after another.

```python
import asyncio

async def boil(name, seconds):
    print(f"{name} started")
    await asyncio.sleep(seconds)     # pauses THIS coroutine, event loop runs others
    print(f"{name} done")

async def main():
    # creating tasks starts them running concurrently right away
    t1 = asyncio.create_task(boil("kettle1", 2))
    t2 = asyncio.create_task(boil("kettle2", 1))
    await t1
    await t2       # total time ~2s, not 3s

asyncio.run(main())
```

Output:
```
kettle1 started
kettle2 started
kettle2 done
kettle1 done
```
(total run time ~2s, not 3s — both coroutines run concurrently on one thread)

**FAQ 9.3** -- What are `concurrent.futures`' `ThreadPoolExecutor` and `ProcessPoolExecutor`, and how do they simplify threading/multiprocessing?

#### `concurrent.futures`: ThreadPoolExecutor and ProcessPoolExecutor

**Definition:** `concurrent.futures` gives a single, uniform high-level API — `.submit()`/`.map()` returning **Future** objects — for running work concurrently, backed by EITHER a pool of threads (`ThreadPoolExecutor`, for I/O-bound work) OR a pool of processes (`ProcessPoolExecutor`, for CPU-bound work). Swapping between the two concurrency models becomes a ONE-LINE change instead of rewriting thread/process management code by hand.
**Simple:** Instead of manually creating, starting, and joining `Thread`/`Process` objects yourself, you submit jobs to a managed "pool" of workers and get back a `Future` — a placeholder for a result that will be ready later, fetched via `.result()`.
**Example:** Submitting 5 web-scraping jobs to a `ThreadPoolExecutor` (I/O-bound) runs them concurrently with minimal code; submitting 5 heavy image-processing jobs to a `ProcessPoolExecutor` (CPU-bound) runs them on separate cores, same `.submit()` interface either way.

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import time

def fetch(url):
    time.sleep(1)              # pretend network call — I/O-bound
    return f"fetched {url}"

def crunch(n):
    return sum(i * i for i in range(n))   # CPU-bound

# I/O-bound -> ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=5) as pool:
    results = list(pool.map(fetch, ["a.com", "b.com", "c.com"]))

# CPU-bound -> ProcessPoolExecutor (same .map() interface!)
with ProcessPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(crunch, [10_000_000] * 4))
```

#### Full Program Example with Output

```python
from concurrent.futures import ThreadPoolExecutor
import time

def fetch(url):
    time.sleep(0.5)              # pretend network call — I/O-bound
    return f"fetched {url}"

with ThreadPoolExecutor(max_workers=3) as pool:
    results = list(pool.map(fetch, ["a.com", "b.com", "c.com"]))

for r in results:
    print(r)
```

Output (runs in ~0.5s total, not ~1.5s, because all 3 fetches overlap):
```
fetched a.com
fetched b.com
fetched c.com
```

**FAQ 9.4** -- How do you choose the right concurrency model for I/O-bound vs CPU-bound work?

#### Choosing a Concurrency Model

**Definition:** The deciding question is: "Is this task waiting (I/O-bound) or computing (CPU-bound)?" I/O-bound tasks spend most of their time waiting on something external (network, disk, database) — `asyncio` or `threading` let OTHER work happen during that wait. CPU-bound tasks spend their time actively computing in Python — only `multiprocessing` (or `ProcessPoolExecutor`) gives real parallelism, because it escapes the GIL by using separate processes/cores.
**Simple:** If the task is mostly "waiting," reach for `asyncio` (many tasks, lowest overhead) or `threading` (fewer tasks, simpler/blocking libraries). If the task is mostly "crunching numbers," reach for `multiprocessing`/`ProcessPoolExecutor` — more threads won't help because of the GIL.
**Example:** A web scraper hitting 1,000 URLs is I/O-bound → `asyncio` (or a `ThreadPoolExecutor`) runs them almost in parallel cheaply. A script resizing 1,000 large images is CPU-bound → only `multiprocessing`/`ProcessPoolExecutor` actually speeds it up by spreading the work across CPU cores.

```text
Decision cheat-sheet:
   Task behavior           | Many tasks (1000s)? | Few tasks, blocking libs? | Heavy computation?
   -------------------------+----------------------+---------------------------+---------------------
   I/O-bound (waiting)      | asyncio              | threading                 | -
   CPU-bound (computing)    | -                    | -                         | multiprocessing /
                            |                      |                           | ProcessPoolExecutor
```

#### Full Program Example with Output

```python
def choose_concurrency_model(task_type, num_tasks):
    if task_type == "io" and num_tasks >= 100:
        return "asyncio"
    elif task_type == "io":
        return "threading"
    elif task_type == "cpu":
        return "multiprocessing / ProcessPoolExecutor"
    return "unknown"

print(choose_concurrency_model("io", 1000))   # many I/O tasks
print(choose_concurrency_model("io", 5))      # few I/O tasks
print(choose_concurrency_model("cpu", 10))    # CPU-heavy tasks
```

Output:
```
asyncio
threading
multiprocessing / ProcessPoolExecutor
```

Interview one-liner: "Ask whether the task is WAITING or COMPUTING.
Waiting (I/O-bound) → asyncio for scale, threading for simplicity with
blocking libraries, both since the GIL is released during I/O.
Computing (CPU-bound) → only multiprocessing/ProcessPoolExecutor
actually parallelizes, since it sidesteps the GIL entirely by using
separate processes. concurrent.futures gives both models the same
submit()/map()/Future interface, so switching between them is nearly
a one-line change."

### Q10. Explain testing and type checking in Python — `pytest` basics (fixtures, mocking, parametrization), type hints, and static type checking with `mypy`.

#### `pytest` Basics

**Definition:** `pytest` is a testing framework where test functions simply start with `test_` and use plain `assert` statements — no special assertion methods needed, unlike `unittest`.
**Example:** A simple function test, versus `unittest`'s more verbose `self.assertEqual(...)` style.

```python
# test_math.py
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```

#### Fixtures

**Definition:** A fixture is a reusable piece of SETUP (and optional teardown) code that tests can request by naming it as a parameter — pytest automatically runs it before the test and injects its return value.
**Example:** A fresh, pre-configured test database connection handed to every test that needs one, created once per test via the fixture.

```python
import pytest

@pytest.fixture
def sample_cart():
    return {"apple": 2, "banana": 1}     # setup — runs before each test using it

def test_cart_has_apple(sample_cart):
    assert "apple" in sample_cart
```

#### Mocking

**Definition:** Mocking REPLACES a real dependency (a database call, an external API) with a fake stand-in object during a test, so the test is fast, repeatable, and doesn't depend on external systems.
**Example:** Testing a weather app's "display" logic using a FAKE weather API response, instead of making a real network call every time you run the test.

```python
from unittest.mock import patch

def get_user_name(api):
    return api.fetch_user()["name"]

def test_get_user_name():
    with patch("__main__.api_object") as mock_api:
        mock_api.fetch_user.return_value = {"name": "Ravi"}
        assert get_user_name(mock_api) == "Ravi"
```

#### Parametrized Tests

**Definition:** `@pytest.mark.parametrize` runs the SAME test function multiple times with different input/expected-output pairs, avoiding copy-pasted near-identical test functions.
**Example:** Testing a `square()` function against several inputs in one compact block instead of writing a separate `test_square_1`, `test_square_2`, etc.

```python
@pytest.mark.parametrize("n, expected", [(2, 4), (3, 9), (-2, 4), (0, 0)])
def test_square(n, expected):
    assert n * n == expected
```

#### Type Hints and `mypy`

**Definition:** Type hints (`def add(a: int, b: int) -> int:`) document expected types WITHOUT being enforced at runtime by Python itself. `mypy` is a separate static type checker that reads these hints and flags type mismatches BEFORE the code ever runs.
**Example:** Type hints are like labels on storage boxes — Python won't stop you from putting the wrong item in, but a careful inspector (`mypy`) checking the labels against the contents will catch the mistake before shipping.

```python
def add(a: int, b: int) -> int:
    return a + b

add("2", "3")        # Python runs this FINE at runtime (string concat: "23")
                      # but `mypy add.py` would FLAG this as a type error
```

Interview one-liner: "pytest uses plain `assert` and `test_` naming;
fixtures provide reusable setup; mocking isolates a test from slow or
unreliable external dependencies; parametrize avoids duplicate test
functions. Type hints are optional documentation Python itself ignores
at runtime — `mypy` is what actually enforces them, catching type bugs
before the code runs instead of during it."

### Q11. Explain how Python is used for AI/ML and agentic applications — the NumPy/Pandas/scikit-learn workflow, and how Python handles LLM tool/function calling in agent frameworks.

#### NumPy — Vectorized Numerical Computing

**Definition:** NumPy's `ndarray` stores numeric data in fast, contiguous memory and supports VECTORIZED operations (applying an operation to an entire array at once, in optimized C code) instead of slow Python-level loops.
**Example:** Multiplying every exam score by a weight — one vectorized line instead of a manual `for` loop over every student.

```python
import numpy as np
scores = np.array([80, 90, 70, 60])
weighted = scores * 0.9                 # vectorized — no Python loop needed
print(weighted)   # [72. 81. 63. 54.]
```

#### Pandas — Tabular Data Manipulation

**Definition:** Pandas' `DataFrame` represents tabular data (like a spreadsheet) with labeled rows/columns, and provides filtering, grouping, merging, and handling of missing data — the standard tool for cleaning and exploring datasets before modeling.
**Example:** Loading a CSV of student records and instantly getting the average marks PER CLASS, instead of manually grouping rows yourself.

```python
import pandas as pd
df = pd.DataFrame({"class": ["A","A","B","B"], "marks": [80, 90, 70, 60]})
print(df.groupby("class")["marks"].mean())
# class
# A    85.0
# B    65.0
```

#### Scikit-learn Workflow

**Definition:** Scikit-learn standardizes the ML workflow into: split data (train/test) -> fit a model on training data -> predict on new data -> score/evaluate. Pipelines chain preprocessing + model into one reusable object.
**Example:** Training a model to predict pass/fail from study hours — the same four-step shape (split, fit, predict, score) applies regardless of which algorithm is used.

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
model = LogisticRegression()
model.fit(X_train, y_train)              # learn from training data
predictions = model.predict(X_test)      # predict on unseen data
accuracy = model.score(X_test, y_test)   # evaluate
```

#### Python for LLM Tool / Function Calling (Agentic AI)

**Definition:** Modern LLM APIs let you describe available Python functions ("tools") with a name, description, and parameter schema; the model decides WHEN to call one and WITH WHAT arguments (as structured JSON), and your Python code actually EXECUTES that function and returns the result back to the model. This is the core mechanism behind "agents" — an LLM that can take real actions, not just generate text.
**Example:** A customer-support LLM that, instead of just describing how to check an order status, actually CALLS a `get_order_status(order_id)` Python function and reports the real, live result.

```python
def get_weather(city: str) -> str:
    # In reality, this would call a real weather API
    return f"It is sunny in {city}."

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city",
    "parameters": {"city": "string"}
}]

# Simplified agent loop:
# 1. Send user message + tool descriptions to the LLM
# 2. LLM responds: "call get_weather(city='Delhi')"
# 3. Python code calls get_weather("Delhi") and gets the real result
# 4. Result is sent back to the LLM, which replies to the user in natural language
```

Frameworks like LangChain/LangGraph provide reusable building blocks for
this loop — managing conversation memory, chaining multiple tool calls,
and orchestrating MULTIPLE agents that can call each other.

Interview one-liner: "NumPy gives fast vectorized math, Pandas gives
structured data manipulation, and scikit-learn standardizes the
train/fit/predict/score ML workflow — together they form the classic
'data science stack.' Agentic AI in Python adds one more layer: letting
an LLM decide WHEN to call a real Python function (a 'tool'), with your
code actually executing it and feeding the result back — that's what
turns a chatbot into an agent that can take real actions."

##### Q11 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 11.1** -- What is broadcasting in NumPy, and how does it let you perform operations on arrays of different shapes without explicit loops?

#### Broadcasting

**Definition:** Broadcasting is NumPy's rule set for automatically "stretching" a smaller array across a larger one during an operation, so their shapes become compatible, WITHOUT actually copying data or writing a loop. Two dimensions are compatible if they're equal, or one of them is 1.
**Simple:** Instead of manually repeating a smaller array to match a bigger one's shape, NumPy pretends it's already repeated, for free.
**Example:** Adding a flat "discount per item" row to every row of a prices table — like photocopying ONE instruction sheet and mentally applying it to every row, instead of printing a full copy of that sheet for every row.

```python
import numpy as np

prices = np.array([[100, 200, 300],
                    [150, 250, 350]])          # shape (2, 3)
discount = np.array([10, 20, 30])              # shape (3,)  <- broadcast across rows

result = prices - discount
print(result)
# [[ 90 180 270]
#  [140 230 320]]
```

Why it matters: without broadcasting, you'd need `np.tile()` or a manual
loop to repeat `discount` to shape `(2, 3)` first — broadcasting skips
that step entirely while staying fast (implemented in C, not Python
loops).

```text
Broadcasting rule recap:
   Shape A      | Shape B   | Compatible? | Result shape
   -------------+-----------+-------------+--------------
   (2, 3)       | (3,)      | Yes         | (2, 3)
   (2, 3)       | (2, 1)    | Yes         | (2, 3)
   (2, 3)       | (2,)      | No          | ValueError
```

#### Full Program Example with Output

```python
import numpy as np

prices = np.array([[100, 200, 300],
                    [150, 250, 350]])
discount = np.array([10, 20, 30])

result = prices - discount
print("Result:\n", result)

try:
    bad = prices - np.array([10, 20])   # shape (2,) does NOT broadcast with (2, 3)
except ValueError as e:
    print("Broadcast error:", e)
```

Output:
```
Result:
 [[ 90 180 270]
 [140 230 320]]
Broadcast error: operands could not be broadcast together with shapes (2,3) (2,)
```

**FAQ 11.2** -- How do you filter, group, and merge data in Pandas, and how do you handle missing values?

#### Filtering, Grouping, and Merging

**Definition:** **Filtering** selects rows matching a condition (boolean indexing). **Grouping** (`groupby`) splits rows into buckets by a column's value, then applies an aggregate (mean, sum, count) to each bucket. **Merging** (`merge`/`join`) combines two DataFrames based on a shared key column, like a SQL join.
**Example:** From a student records table — filter = "only students who passed," group = "average marks PER class," merge = "add each student's attendance from a separate attendance table."

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Ravi", "Sita", "Arun", "Priya"],
    "class": ["A", "A", "B", "B"],
    "marks": [85, 40, 70, 90],
})

passed = df[df["marks"] >= 50]                  # FILTER
print(passed)

avg_by_class = df.groupby("class")["marks"].mean()   # GROUP + aggregate
print(avg_by_class)
# class
# A    62.5
# B    80.0

attendance = pd.DataFrame({"name": ["Ravi", "Sita"], "attendance_pct": [92, 88]})
merged = df.merge(attendance, on="name", how="left")   # MERGE (like SQL JOIN)
print(merged)
```

#### Handling Missing Values

**Definition:** Missing data shows up as `NaN`. Pandas provides `isna()`/`notna()` to detect it, `dropna()` to remove rows/columns containing it, and `fillna()` to replace it with a default, computed value (mean/median), or a forward/backward-filled value.
**Example:** A survey where some respondents skipped a question — you can drop those rows, or fill the gap with the average response instead of leaving it blank.

```python
df2 = pd.DataFrame({"name": ["Ravi", "Sita", "Arun"], "marks": [85, None, 70]})
print(df2.isna())               # flags which cells are missing

df2["marks"] = df2["marks"].fillna(df2["marks"].mean())   # fill with column average
print(df2)
```

#### Full Program Example with Output

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Ravi", "Sita", "Arun", "Priya"],
    "class": ["A", "A", "B", "B"],
    "marks": [85, 40, 70, 90],
})

print("Passed (marks >= 50):")
print(df[df["marks"] >= 50])

print("\nAverage marks per class:")
print(df.groupby("class")["marks"].mean())

attendance = pd.DataFrame({"name": ["Ravi", "Sita"], "attendance_pct": [92, 88]})
print("\nMerged with attendance (left join):")
print(df.merge(attendance, on="name", how="left"))

df2 = pd.DataFrame({"name": ["Ravi", "Sita", "Arun"], "marks": [85, None, 70]})
print("\nMissing values before fill:")
print(df2.isna())
df2["marks"] = df2["marks"].fillna(df2["marks"].mean())
print("\nAfter filling missing marks with the column average:")
print(df2)
```

Output:
```
Passed (marks >= 50):
    name class  marks
0   Ravi     A     85
2   Arun     B     70
3  Priya     B     90

Average marks per class:
class
A    62.5
B    80.0
Name: marks, dtype: float64

Merged with attendance (left join):
    name class  marks  attendance_pct
0   Ravi     A     85            92.0
1   Sita     A     40            88.0
2   Arun     B     70             NaN
3  Priya     B     90             NaN

Missing values before fill:
    name  marks
0  False  False
1  False   True
2  False  False

After filling missing marks with the column average:
   name  marks
0  Ravi   85.0
1  Sita   77.5
2  Arun   70.0
```

**FAQ 11.3** -- How do you perform basic exploratory data analysis (EDA) using matplotlib/seaborn, and why is visualization important before modeling?

#### Exploratory Data Analysis (EDA) with matplotlib/seaborn

**Definition:** EDA is the process of visually and statistically inspecting a dataset BEFORE modeling, to spot patterns, outliers, missing data, and relationships between variables that summary numbers alone can hide. `matplotlib` is the low-level plotting library; `seaborn` is built on top of it with higher-level, statistically-aware chart types (and nicer defaults).
**Simple:** Looking at the data with your eyes BEFORE trusting it to a model — a model trained on bad or misunderstood data will give bad or misleading predictions ("garbage in, garbage out").
**Example:** Plotting exam marks on a histogram instantly reveals if most students clustered around one score, or if there are a few extreme outliers — something a single "average" number would completely hide.

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.histplot(df["marks"], bins=10)      # distribution of marks
plt.show()

sns.boxplot(x="class", y="marks", data=df)   # compare spread/outliers PER class
plt.show()

sns.heatmap(df.corr(numeric_only=True), annot=True)   # correlation between numeric columns
plt.show()
```

#### Full Program Example with Output

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.DataFrame({
    "name": ["Ravi", "Sita", "Arun", "Priya", "Neha"],
    "class": ["A", "A", "B", "B", "A"],
    "marks": [85, 40, 70, 90, 60],
})

print("Summary stats:\n", df["marks"].describe())

sns.histplot(df["marks"], bins=5)
plt.title("Distribution of marks")
plt.show()

sns.boxplot(x="class", y="marks", data=df)
plt.title("Marks spread per class")
plt.show()
```

Output (EDA is visual, so "output" here means the plots that render,
plus any printed stats):
```
Summary stats:
 count     5.000000
mean     69.000000
std      19.235384
min      40.000000
25%      60.000000
50%      70.000000
75%      85.000000
max      90.000000
Name: marks, dtype: float64
```
Two chart windows open: a histogram showing marks clustered around
60-90 with one low outlier (40), and a boxplot showing class A has a
wider spread (40-85) than class B (70-90).

Why it matters before modeling: EDA can reveal that a feature has way
too many missing values (should be dropped), that two features are
almost perfectly correlated (redundant), or that the target variable is
heavily imbalanced (e.g., 95% "No" / 5% "Yes") — all of which change how
you'd prepare the data or choose a model, BEFORE you waste time training
one on flawed assumptions.

**FAQ 11.4** -- What is the difference between PyTorch/TensorFlow tensors and NumPy arrays, and why do deep learning frameworks need their own tensor type?

#### Tensors vs NumPy Arrays

**Definition:** A PyTorch/TensorFlow "tensor" looks and behaves a lot like a NumPy `ndarray` (same shape/dtype concepts, similar indexing and broadcasting rules), but adds two things NumPy arrays don't have: (1) the ability to run on a **GPU** for massively faster computation, and (2) built-in **automatic differentiation** (autograd) — tracking every operation so gradients can be computed automatically for training neural networks via backpropagation.
**Simple:** A NumPy array is a plain calculator; a tensor is that same calculator PLUS a GPU turbo button PLUS an automatic "show me how this output changes if I nudge each input" button (needed for training).
**Example:** Computing `loss.backward()` in PyTorch automatically calculates every gradient needed to update a neural network's millions of weights — NumPy has no equivalent, because it never tracks the history of operations.

```python
import numpy as np
import torch

# NumPy — no gradient tracking, CPU only
a_np = np.array([1.0, 2.0, 3.0])

# PyTorch — same data, but GPU-capable and gradient-trackable
a_torch = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
b = (a_torch ** 2).sum()
b.backward()                      # computes d(b)/d(a) automatically
print(a_torch.grad)                # tensor([2., 4., 6.])  <- gradients!

a_gpu = a_torch.to("cuda")         # move the SAME tensor to a GPU (if available)
```

```text
Summary:
   Feature                | NumPy ndarray | PyTorch/TensorFlow tensor
   ------------------------+---------------+---------------------------
   Runs on GPU             | No            | Yes
   Automatic differentiation (autograd) | No | Yes
   Used for                | General numeric/scientific computing
                            |               | | Training neural networks
```

#### Full Program Example with Output

```python
import torch

x = torch.tensor([2.0, 3.0], requires_grad=True)
y = (x ** 2).sum()           # y = x0^2 + x1^2
y.backward()                 # autograd computes dy/dx automatically

print("x:", x)
print("y:", y)
print("dy/dx (gradients):", x.grad)      # should be [2*2, 2*3] = [4, 6]
```

Output:
```
x: tensor([2., 3.], requires_grad=True)
y: tensor(13., grad_fn=<SumBackward0>)
dy/dx (gradients): tensor([4., 6.])
```

**FAQ 11.5** -- What are prompt templates and orchestration in agentic AI (LangChain/LangGraph-style), and why does reproducibility (requirements, seeds) matter when moving from a Jupyter notebook to production scripts?

#### Prompt Templates

**Definition:** A prompt template is a reusable string with placeholders (e.g., `{user_question}`, `{context}`) that gets filled in with different values each time, instead of hand-writing a full prompt from scratch for every call — keeping prompt engineering consistent and easy to update in ONE place.
**Example:** A customer-support email TEMPLATE with blanks for the customer's name and issue, reused for every ticket, instead of writing each email from zero.

```python
from string import Template

prompt_template = Template(
    "You are a helpful assistant. Context: $context\nQuestion: $question\nAnswer:"
)
prompt = prompt_template.substitute(context="Refund policy is 30 days.",
                                     question="Can I get a refund after 40 days?")
```

#### Orchestration (LangChain/LangGraph-style Agent Loops)

**Definition:** Orchestration is the code that MANAGES a multi-step agent interaction: deciding what to send the LLM, interpreting whether it wants to call a tool, executing that tool, feeding the result back, remembering earlier conversation turns (memory), and looping until a final answer is ready. Frameworks like LangChain/LangGraph provide these building blocks ready-made instead of writing the loop by hand every time.
**Simple:** Orchestration is the "conversation manager" that keeps calling the LLM, calling tools, and passing results back and forth, until the task is actually done — not just a single one-shot prompt/response.
**Example:** An agent that needs to (1) search for a flight, (2) check the user's calendar for conflicts, (3) book the flight — orchestration is what strings these three tool calls together in the right order, carrying context between each step.

#### Reproducibility: Requirements and Seeds

**Definition:** Reproducibility means getting the SAME results when the same code is run again, by anyone, at any time. Two key practices: (1) pinning exact package versions (`requirements.txt` / `pyproject.toml`) so the libraries used in a notebook match exactly what runs in production; (2) setting random SEEDS (`random.seed()`, `np.random.seed()`, framework-specific seeds) so operations that involve randomness (train/test split, model initialization) give identical results every run.
**Simple:** A notebook that "worked on my machine" is useless in production if a different library version or unseeded randomness gives different results there — seeds and pinned requirements are what make an experiment TRUSTWORTHY and repeatable.
**Example:** A notebook using `scikit-learn==1.2.0` with `random_state=42` on a `train_test_split` will always produce the exact same split — remove the seed or change the library version, and results (and reported accuracy) may silently shift.

```python
import random, numpy as np

random.seed(42)
np.random.seed(42)
# now every "random" operation below is deterministic and reproducible
```

```bash
# pinned requirements.txt — exact versions, not just "pandas" or "pandas>=1.0"
pandas==2.1.0
numpy==1.26.0
scikit-learn==1.3.2
```

#### Full Program Example with Output

```python
from string import Template
import random

# Prompt template
prompt_template = Template("Context: $context\nQuestion: $question\nAnswer:")
prompt = prompt_template.substitute(
    context="Refund policy is 30 days.",
    question="Can I get a refund after 40 days?"
)
print(prompt)

# Simple orchestration loop: LLM "decides" whether to call a tool
def fake_llm_decide(question):
    if "refund" in question.lower():
        return {"tool": "check_refund_policy", "args": {"days_since_purchase": 40}}
    return {"tool": None}

def check_refund_policy(days_since_purchase):
    return "Not eligible" if days_since_purchase > 30 else "Eligible"

decision = fake_llm_decide("Can I get a refund after 40 days?")
if decision["tool"] == "check_refund_policy":
    result = check_refund_policy(**decision["args"])
    print("Tool result:", result)

# Reproducibility — same seed always gives the same "random" pick
random.seed(42)
print("Reproducible random pick:", random.randint(1, 100))
```

Output:
```
Context: Refund policy is 30 days.
Question: Can I get a refund after 40 days?
Answer:
Tool result: Not eligible
Reproducible random pick: 82
```
(the random pick is the SAME number every time this runs with
`random.seed(42)` — that is the whole point of seeding for
reproducibility; the exact number can differ slightly across Python
versions, but it never changes for a given version once seeded)

Interview one-liner: "Prompt templates keep LLM prompts consistent and
maintainable; orchestration (LangChain/LangGraph) is the loop that
manages multi-step tool calls and memory across a conversation, turning
one-shot prompts into a real agent. Reproducibility — pinned
dependencies plus fixed random seeds — is what makes a notebook
experiment's results trustworthy enough to actually ship to
production."
