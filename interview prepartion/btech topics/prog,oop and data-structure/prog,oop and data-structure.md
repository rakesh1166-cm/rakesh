# prog,oop and data-structure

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

### Q3. Compare arrays and linked lists. Explain the time complexity of indexed access, search, insertion, and deletion, including the case where you already have a reference to the insertion point.

#### Array

**Definition:** A collection of elements of the same type stored in continuous (side-by-side) memory, accessed directly by index.
**Example:** Theatre seats in one row numbered 1 to 50 - you can walk straight to seat 15 without checking seats 1 to 14.

#### Linked list

**Definition:** A chain of nodes where each node stores data and a pointer (link) to the next node. Nodes can be anywhere in memory.
**Example:** Train coaches joined by couplings. To reach coach 5 you walk from the engine. To add a coach in between you just unhook and re-hook two couplings - no other coach moves.

Time complexity: Operation                           | Array        | Linked list ------------------------------------+--------------+----------------------- Access by index (a[i])              | O(1)         | O(n) - walk from head Search (unsorted)                   | O(n)         | O(n) Search (sorted)                     | O(log n)     | O(n) - no binary search Insert/delete at beginning          | O(n) - shift | O(1) Insert/delete at end                | O(1)*        | O(1) with tail pointer Insert/delete in middle by position | O(n) - shift | O(n) - walk to it Insert when you ALREADY HAVE a      | O(n) - still | O(1) - only change reference to the insertion point    | must shift   | 2 pointers (* amortized, for a dynamic array like Python list / Java ArrayList)

Key point (the case asked in the question): If you already hold a pointer to node P, inserting a new node after P is O(1):   new.next = P.next ;  P.next = new In an array, even if you know the index, all later elements must move one step right -> O(n). (For deleting P itself in a singly linked list you need the previous node, so a doubly linked list gives O(1) delete.)

When to use: Array       -> frequent reading by index, less memory, cache friendly (e.g. storing marks of 60 students). Linked list -> frequent insert/delete in the middle (e.g. music playlist next/previous, undo history, LRU cache).

##### Q3 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 3.1** -- Why do we need arrays and linked lists? Connect with real-life examples.

#### Why do we need a data structure at all?

**Definition:** When a program has many values (marks of 60 students), we cannot create 60 separate variables. A data structure stores many values under one name in an organised way so we can add, find, and remove them easily.
**Simple:** We need a data structure to store multiple values in an organised way, so that we can store, find, and change them quickly and easily.
**Example:** A college keeps one attendance register for the whole class, not 60 loose sheets of paper.

#### Why do we need an ARRAY?

**Definition:** We need an array when we must reach ANY element instantly by its position (index). Because elements sit side by side in memory, the address of element i is calculated directly: address = start + i * size  ->  O(1) access.
**Example:** Theatre seats numbered 1 to 50 - ticket says "Seat 15", you walk straight there. Hostel room numbers, a calendar's days, marks of students by roll number.
Problem it has: fixed size (in C/Java), and inserting in the beginning or middle means shifting all later elements -> O(n).

marks = [78, 85, 92, 66, 71]   # Python list works like a dynamic array
print(marks[2])                # 92  -> direct access, O(1)
marks.insert(0, 90)            # every element shifts right -> O(n)
print(marks)                   # [90, 78, 85, 92, 66, 71]

#### Why do we need a LINKED LIST?

**Definition:** We need a linked list when data size keeps changing and we insert or delete items often, especially in the middle. Only the links change - no element is shifted, and memory is taken one node at a time, so there is no fixed size.
**Example:** Train coaches - adding a coach in between only needs re-hooking two couplings; no other coach moves. A music playlist where you keep adding songs "play next".
Problem it has: no direct access - to reach the 5th item you must walk from the first (O(n)), and every node needs extra memory for the pointer.

class Node: def __init__(self, song): self.song = song self.next = None                 # link to next node

class Playlist: def __init__(self): self.head = None

def add(self, song):                 # add at end new = Node(song) if self.head is None: self.head = new return new cur = self.head while cur.next: cur = cur.next cur.next = new return new

def insert_after(self, node, song):  # O(1) - only 2 links change new = Node(song) new.next = node.next node.next = new

def show(self): cur, songs = self.head, [] while cur: songs.append(cur.song) cur = cur.next print(" -> ".join(songs))

p = Playlist()
s1 = p.add("Song A")
p.add("Song B")
p.add("Song C")
p.show()                       # Song A -> Song B -> Song C
p.insert_after(s1, "New Song")
p.show()                       # Song A -> New Song -> Song B -> Song C

Key line: "Arrays are for fast READING by position; linked lists are for
fast CHANGING (insert/delete) without shifting."

**FAQ 3.2** -- What is the difference between an array and a linked list, and which one should be used when?

```text
Difference table:
   Point              | Array                        | Linked list
   -------------------+------------------------------+-----------------------------
   Memory layout      | Continuous (side by side)    | Scattered, joined by links
   Size               | Fixed (C/Java); dynamic      | Dynamic - grows and shrinks
                      | arrays resize by copying     | node by node
   Access by index    | O(1) - direct                | O(n) - walk from head
   Search (unsorted)  | O(n)                         | O(n)
   Search (sorted)    | O(log n) - binary search     | O(n) - binary search not
                      |                              | practical
   Insert/delete at   | O(n) - shift elements        | O(1) - change head link
   beginning          |                              |
   Insert/delete in   | O(n) - shift elements        | O(1) if you already have
   middle             |                              | the node, else O(n) to find
   Extra memory       | None - only data             | Extra pointer in every node
   Cache performance  | Very good (nearby in memory) | Poor (nodes far apart)
   Memory waste       | Unused capacity possible     | Pointer overhead per node
   Real-life example  | Theatre seats, roll-number   | Train coaches, music
                      | register                     | playlist
```

```text
Which one to use when:
   Situation                                       | Use         | Real-life case
   ------------------------------------------------+-------------+----------------------
   Size is known and fixed                         | Array       | Marks of 60 students
   Need fast access by position / index            | Array       | Seat no. lookup,
                                                   |             | image pixels
   Mostly reading, rarely inserting                | Array       | Monthly sales report
   Need binary search / sorting                    | Array       | Sorted roll numbers
   Size changes often / unknown in advance         | Linked list | Live chat messages
   Frequent insert/delete at start or middle       | Linked list | Playlist "play next"
   Implement stack / queue with no size limit      | Linked list | Printer job queue
   Need next/previous navigation                   | Doubly      | Browser back/forward,
                                                   | linked list | image viewer
   Need O(1) "move to front" (LRU cache)           | Linked list | Recently used apps
                                                   | + hash map  |
```

Interview one-liner: "If I read more than I change, I choose an array. If I
insert and delete more than I read by position, I choose a linked list. In
practice, arrays (Python list, Java ArrayList) are the default because of
cache speed; linked lists are chosen for specific insert/delete-heavy
cases."

**FAQ 3.3** -- What is the difference between static and dynamic memory allocation?

#### Static memory allocation

**Definition:** Memory size is fixed BEFORE the program runs (at compile time) and cannot change while it runs. It is usually on the stack and freed automatically.
**Simple:** Static = fixed size booked in advance.
**Example:** Booking exactly 50 seats in a bus for a college trip - even if only 30 students come, 50 seats are paid for; if 60 come, 10 cannot go.
Code (C)   :  int marks[50];      // always 50 ints, decided at compile time

#### Dynamic memory allocation

**Definition:** Memory is requested WHILE the program runs (at runtime), as much as needed, from the heap. It can grow or shrink, and must be freed (manually in C, automatically by garbage collection in Python/Java).
**Simple:** Dynamic = take memory as and when you need it.
**Example:** Booking cabs on demand - book one more cab when more students arrive, cancel when fewer come.
Code (C)   :  int *marks = malloc(n * sizeof(int));  // n known at runtime ... free(marks);                            // must release

Python - everything is dynamic; a list grows on its own:

import sys
marks = []
print(sys.getsizeof(marks))     # 56  bytes (empty list)
marks.append(90)
print(sys.getsizeof(marks))     # 88  -> Python grabbed extra space
# Size jumps only at some appends (e.g. after 1, 5, 9 items) because
# Python over-allocates spare space, so most appends are O(1).
# (Exact byte values differ between Python versions.)

```text
   Point             | Static allocation            | Dynamic allocation
   ------------------+------------------------------+------------------------------
   When decided      | Compile time                 | Runtime
   Size              | Fixed                        | Flexible - grow / shrink
   Memory area       | Stack / data segment         | Heap
   Speed             | Faster to allocate           | Slower (search free memory)
   Freeing           | Automatic (when function     | Manual free() in C/C++;
                     | ends)                        | garbage collector in
                     |                              | Python/Java
   Memory waste      | Possible (unused space)      | Less waste, but possible
                     |                              | memory leaks / fragmentation
   Risk              | Overflow if data > size      | Memory leak if not freed
   Example           | int arr[50]; in C            | malloc / new / Python list,
                     |                              | linked list nodes
   Real life         | Fixed bus booking            | Cabs booked on demand
```

Link to Q3: a static array is a good example of static allocation; a linked
list (new node created for each item) is the classic example of dynamic
allocation.

### Q4. Explain stacks and queues. Show how a stack checks balanced parentheses and how a queue supports breadth-first search.

#### Stack

**Definition:** A linear structure that follows LIFO - Last In, First Out. Insert = push, remove = pop, both happen at the top only.
**Example:** A pile of plates - you take the plate placed last. Browser "Back" button and Ctrl+Z (undo) work like a stack.

#### Queue

**Definition:** A linear structure that follows FIFO - First In, First Out. Insert at rear (enqueue), remove from front (dequeue).
**Example:** A ticket counter line - the first person in line is served first. Printer jobs and CPU process scheduling use queues.

Balanced parentheses using a stack: Rule: opening bracket -> push. closing bracket -> stack must not be empty AND top must be its matching opening bracket -> pop. at the end       -> stack must be empty.

def is_balanced(s): pairs = {')': '(', ']': '[', '}': '{'} stack = [] for ch in s: if ch in "([{": stack.append(ch) elif ch in pairs: if not stack or stack.pop() != pairs[ch]: return False return not stack

Trace "{[()]}":  push {  push [  push (  ->  ')' pops (  ']' pops [ '}' pops {  -> stack empty -> BALANCED
Trace "([)]"  :  push (  push [  -> ')' but top is [  -> NOT BALANCED
**Real use:** Compilers / code editors check matching brackets this way.

Queue in Breadth-First Search (BFS): BFS visits a graph level by level - first all neighbours, then neighbours of neighbours. The queue keeps the "next to visit" nodes in the order they were discovered. Example: LinkedIn shows 1st-degree connections, then 2nd-degree - that is BFS.

Graph:  A -> B, C     B -> D     C -> D, E

from collections import deque
def bfs(graph, start): visited = {start} q = deque([start]) order = [] while q: node = q.popleft()                 # dequeue order.append(node) for nb in graph[node]: if nb not in visited: visited.add(nb) q.append(nb)               # enqueue return order

Trace:  queue [A] -> visit A, add B,C -> [B,C] visit B, add D          -> [C,D] visit C, D seen, add E  -> [D,E] visit D -> visit E      -> order: A B C D E

##### Q4 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 4.1** -- When and why do we need a stack and a queue? Connect with real-life examples.

#### Why and when do we need a STACK?

**Definition:** We need a stack when the LATEST item must be handled FIRST, i.e. we must go back in the reverse order of what we did (LIFO).
**Simple:** Use a stack when you need to "undo" or "go back" to the most recent thing first.
**Example:** A pile of plates - you take the top plate (the last one kept). Ctrl+Z undoes your LAST change first, not the first change.

When to use a stack:
- Undo / redo in editors (Word, VS Code)
- Browser back button (last visited page first)
- Function calls and recursion (call stack)
- Balanced bracket checking in compilers
- Expression evaluation (infix to postfix)
- DFS (depth-first search) and backtracking (maze, Sudoku)

undo = []                        # Python list as a stack
undo.append("type Hello")        # push
undo.append("make bold")
undo.append("change colour")
print(undo.pop())                # change colour  <- last action undone first
print(undo.pop())                # make bold

#### Why and when do we need a QUEUE?

**Definition:** We need a queue when items must be handled in the SAME order they arrived - first come, first served (FIFO) - so it is fair and nothing waits forever.
**Simple:** Use a queue when whoever comes first must be served first.
**Example:** A ticket counter line - the first person in the line gets the ticket first. Printer prints documents in the order they were sent.

When to use a queue:
- Printer jobs, call-centre calls on hold
- CPU / process scheduling (Round Robin) in OS
- Message queues between services (orders, emails, notifications)
- Keyboard buffer - keys appear in the order typed
- BFS (breadth-first search), level-order traversal of a tree

from collections import deque
printer = deque()                 # deque = fast queue in Python
printer.append("Ravi.pdf")        # enqueue
printer.append("Sita.docx")
printer.append("Arun.xlsx")
print(printer.popleft())          # Ravi.pdf  <- first sent, first printed
print(printer.popleft())          # Sita.docx

(Use deque, not list.pop(0), for a queue - list.pop(0) shifts all items,
O(n); deque.popleft() is O(1).)

```text
Stack vs Queue:
   Point          | Stack                        | Queue
   ---------------+------------------------------+------------------------------
   Rule           | LIFO - Last In, First Out    | FIFO - First In, First Out
   Add / remove   | Both at the TOP              | Add at REAR, remove at FRONT
   Operations     | push, pop, peek              | enqueue, dequeue, front
   Use when       | Most recent must come first  | Arrival order must be kept
                  | (go back / undo)             | (fairness / waiting line)
   Graph search   | DFS                          | BFS
   Real life      | Plates, undo, browser back   | Ticket line, printer, call
                  |                              | centre
```

**FAQ 4.2** -- Why is only a queue used for BFS? Why not a stack?

#### BFS (Breadth-First Search)

**Definition:** BFS visits a graph LEVEL BY LEVEL - first all nodes 1 step away, then all nodes 2 steps away, and so on.
**Example:** A stone dropped in water - ripples spread in circles, the nearest circle first, then the next.

#### Why a queue fits BFS

**Definition:** A queue gives back nodes in the SAME order they were found (FIFO). Nodes found first are the nearer ones, so they are visited first. This automatically keeps the "level by level" order that BFS needs.
**Simple:** BFS needs "nearest first"; a queue gives "first found, first visited" - which is exactly nearest first.
**Example:** Searching for the nearest hospital - you check all hospitals within 1 km first, then within 2 km. You never jump to a 5 km hospital before finishing the 1 km ones.

#### What happens if we use a stack instead?

A stack gives back the MOST RECENTLY found node (LIFO), so the search keeps
going deeper along one path before finishing the current level. That is
no longer BFS - it becomes DFS (depth-first search).

Same graph, same code - only the removal end changes:

Graph:  A -> B, C     B -> D     C -> D, E

from collections import deque

def traverse(graph, start, use_queue=True): visited = {start} box = deque([start]) order = [] while box: node = box.popleft() if use_queue else box.pop()  # FIFO vs LIFO order.append(node) for nb in graph[node]: if nb not in visited: visited.add(nb) box.append(nb) return order

graph = {"A": ["B", "C"], "B": ["D"], "C": ["D", "E"], "D": [], "E": []}
print("Queue:", traverse(graph, "A", True))    # ['A', 'B', 'C', 'D', 'E']
print("Stack:", traverse(graph, "A", False))   # ['A', 'C', 'E', 'D', 'B']

Queue -> A, then level 1 (B, C), then level 2 (D, E)   = BFS (level order)
Stack -> A, C, E, D, B - jumps deep into C's side before visiting B = DFS-like order

#### Why this matters - shortest path

Because a queue visits nodes in increasing distance, the FIRST time BFS
reaches a node, it has used the fewest edges. So BFS with a queue finds the
SHORTEST PATH in an unweighted graph. A stack cannot guarantee this.

def shortest_path(graph, start, goal): q = deque([[start]]) seen = {start} while q: path = q.popleft() if path[-1] == goal: return path for nb in graph[path[-1]]: if nb not in seen: seen.add(nb) q.append(path + [nb])

routes = {"Home": ["Bus", "Auto"], "Bus": ["College"], "Auto": ["Metro"], "Metro": ["College"], "College": []}
print(shortest_path(routes, "Home", "College"))
# ['Home', 'Bus', 'College']  <- 2 hops, shorter than Auto -> Metro (3 hops)

Real-life uses of BFS (because of "nearest first"):
- LinkedIn: 1st-degree, then 2nd-degree connections
- Google Maps / GPS: fewest stops in an unweighted route network
- Social media "People you may know"
- Web crawler: visit links page by page, level by level

Interview one-liner: "BFS must visit nodes in order of distance. A queue
keeps the discovery order (FIFO), so near nodes are processed before far
ones. A stack (LIFO) would dive deep first and turn BFS into DFS, losing the
shortest-path guarantee."

### Q5. Explain hashing. Insert 10, 17, 24, 31 into a hash table of size 7 using h(k) = k % 7. Show how linear probing and separate chaining handle the collisions.

#### Hashing

**Definition:** Converting a key into a table index using a hash function, so data can be stored and found in O(1) average time.
**Example:** In a library, the book code tells you the exact shelf, so you go straight there instead of checking every shelf.

#### Collision

**Definition:** When two different keys get the same index.
**Example:** Two cars given the same parking slot number.

Step 1 - compute h(k) = k % 7: 10 % 7 = 3 17 % 7 = 3 24 % 7 = 3 31 % 7 = 3      -> ALL FOUR keys collide at index 3.

#### Linear probing (open addressing)

**Definition:** If the slot is full, check the next slot (i+1, i+2, ...) until an empty slot is found. Everything stays inside the table.
**Example:** Your parking slot is taken, so you park in the next free one.

10 -> 3 (empty)                       -> stored at 3
17 -> 3 full -> 4                     -> stored at 4
24 -> 3 full, 4 full -> 5             -> stored at 5
31 -> 3, 4, 5 full -> 6               -> stored at 6

**Index:** 0    1    2    3    4    5    6
**Value:** -    -    -    10   17   24   31

Problem: keys form a cluster (primary clustering), so searching becomes
slower.

#### Separate chaining

**Definition:** Each table slot holds a linked list. All keys that hash to the same index are added to that slot's list.
**Example:** One pigeonhole in a hostel holds all letters for that room.

Index 0 : -
Index 1 : -
Index 2 : -
Index 3 : 10 -> 17 -> 24 -> 31
Index 4 : -
Index 5 : -
Index 6 : -

Comparison:
**Linear probing:** no extra memory, table can fill up (load factor <= 1), clustering problem, deletion is tricky.
**Separate chaining:** extra memory for list nodes, never "full", load factor can go above 1, simple deletion.
Real use: Python dict, Java HashMap (HashMap uses chaining), caches.

##### Q5 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 5.1** -- When do we need hashing? Connect with real-life examples.

#### Why hashing is needed

**Definition:** Searching a list one by one takes O(n) time. Hashing converts the key directly into a location, so we can store and find data in O(1) average time - no matter how big the data is.
**Simple:** We need hashing when we want to find data INSTANTLY using a key, without checking every item.
**Example:** In a library, the book code tells you the exact shelf. Without it, you would check every shelf one by one.

```text
   When to use hashing (data-structure purpose):
   Situation                          | Real-life example
   -----------------------------------+------------------------------------------
   Fast lookup by a key               | Roll number -> student details;
                                      | phone contacts by name
   Check if something already exists  | "Username already taken" during signup
   Remove / detect duplicates         | Same student entered twice in a list
   Counting frequency                 | Count votes per candidate, word count
   Caching recent results             | Browser cache, Google search results
   Database indexing / joins          | Hash index on customer_id
   Compilers                          | Symbol table storing variable names
```

students = {"21CS001": "Ravi", "21CS002": "Sita", "21CS003": "Arun"}
print(students["21CS002"])          # Sita  <- O(1), no loop over all

seen = set()                        # set also uses hashing
for roll in ["21CS001", "21CS002", "21CS001"]: if roll in seen:                # O(1) check print("Duplicate entry:", roll)   # Duplicate entry: 21CS001 seen.add(roll)

Key line: "Hashing trades a little extra memory for very fast O(1)
search, insert, and delete."

**FAQ 5.2** -- How and when is hashing needed for security purposes?

#### Cryptographic hashing

**Definition:** A special one-way hash function (SHA-256, bcrypt, Argon2) that turns any data into a fixed-length "fingerprint". It cannot be reversed, and even a one-letter change gives a totally different hash.
**Simple:** For security, hashing is used to PROTECT and VERIFY data without storing or revealing the original data.
**Example:** A fingerprint identifies a person, but you cannot rebuild the person from the fingerprint.

Properties that make it secure:
1. One-way       - you cannot get the original data back from the hash.
2. Fixed length  - SHA-256 always gives 64 hex characters, for one word or a 1 GB file.
3. Avalanche     - a tiny change in input completely changes the hash.
4. Collision-resistant - practically impossible to find two inputs with the same hash.

import hashlib
print(hashlib.sha256(b"Hello CBIT").hexdigest())
# c1f6cd1b106f9ae6fd035c8ca62e546a71f5668f1bafa9fece0673b2c7dde19b
print(hashlib.sha256(b"Hello CBIt").hexdigest())     # only T -> t changed
# f9e11afa52812abee47f639a667acf014e487c0127355f59fd640d7b4ddedbd9

When hashing is needed for security:

1. Storing passwords
**How:** The website stores only the HASH of your password (with a random salt), never the password itself. At login, it hashes what you typed and compares the two hashes.
**Example:** If a college portal's database is stolen, attackers see only hashes, not real passwords. That is why "Forgot password" gives you a reset link - even the site does not know your old password.

import hashlib, hmac, os

def hash_password(password): salt = os.urandom(16)                          # random, per user h = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 200_000) return salt, h                                 # store both in DB

def verify(password, salt, stored_hash): h = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 200_000) return hmac.compare_digest(h, stored_hash)

salt, stored = hash_password("MyPass@123")
print(verify("MyPass@123", salt, stored))   # True  -> login success
print(verify("mypass@123", salt, stored))   # False -> wrong password

Salt     = random value added per user, so two users with the same password get different hashes (defeats rainbow tables).
200_000  = number of rounds - makes hashing slow on purpose, so guessing billions of passwords becomes impractical. (In real projects: bcrypt or Argon2.)

2. File / download integrity
**How:** The website shows the SHA-256 hash of the file. After downloading, you hash your copy and compare. Same hash = file is not corrupted or tampered with.
**Example:** Downloading Python, Ubuntu ISO, or an Android APK - the checksum shown on the site.

3. Digital signatures and certificates
**How:** The document is hashed, and the hash is signed with a private key. Anyone can verify it with the public key.
**Example:** HTTPS padlock certificates, e-signed income-tax returns, DigiLocker documents.

4. Message integrity (HMAC)
**How:** A hash of the message + a secret key is sent with the message; the receiver recomputes it to detect any change.
**Example:** Razorpay / payment gateway webhooks, API request signing, JWT login tokens.

5. Blockchain
**How:** Each block stores the hash of the previous block; changing one old transaction changes every later hash.
**Example:** Bitcoin - past transactions cannot be secretly edited.

6. Detecting duplicate / malicious files
**How:** The hash of a file is compared against a list of known hashes.
**Example:** Antivirus matching known virus hashes; Google Drive / cloud storage avoiding duplicate uploads.

```text
Data-structure hashing vs Security hashing:
   Point          | Hash table hashing        | Cryptographic hashing
   ---------------+---------------------------+------------------------------
   Goal           | Fast lookup (O(1))        | Protect / verify data
   Function       | Simple (k % m, hash())    | SHA-256, bcrypt, Argon2
   Speed          | As fast as possible       | Fast (SHA) or deliberately
                  |                           | slow (bcrypt for passwords)
   Collisions     | Expected, handled by      | Must be practically
                  | probing / chaining        | impossible
   Reversible?    | Not the concern           | Must be one-way
   Example        | Python dict, HashMap      | Password storage, checksums
```

Interview one-liner: "Hashing is not encryption. Encryption can be
reversed with a key; a secure hash cannot. That is why passwords are
hashed with a salt, not encrypted."

### Q6. Construct a binary search tree by inserting 50, 30, 70, 20, 40, 60, 80. Give its inorder, preorder, and postorder traversals, then show how to delete 50.

#### Binary Search Tree (BST)

**Definition:** A binary tree where for every node, all values in the left subtree are smaller and all values in the right subtree are larger. Search, insert, delete take O(log n) on average.
**Example:** The "guess the number" game - each guess tells you go lower or higher, so half the options are removed each time. Dictionary lookups work the same way.

Construction (compare with root, go left if smaller, right if larger):

50
/    \
30      70
/  \    /  \
20   40  60   80

#### Traversals (how we visit every node)

Inorder   (Left, Node, Right) : 20 30 40 50 60 70 80   <- always sorted
Preorder  (Node, Left, Right) : 50 30 20 40 70 60 80
Postorder (Left, Right, Node) : 20 40 30 60 80 70 50
Uses: inorder -> sorted output; preorder -> copy/save a tree; postorder -> delete a tree (children before parent).

Deleting 50 (root with TWO children): Three delete cases:
1. Leaf          -> just remove it.
2. One child     -> replace node with its child.
3. Two children  -> replace with inorder successor (smallest value in the right subtree), then delete the successor.
Inorder successor of 50 = smallest in right subtree = 60 (a leaf).
Copy 60 into the root and remove the old 60:

60
/    \
30      70
/  \       \
20   40       80

New inorder: 20 30 40 60 70 80 (still sorted -> BST property kept).
(Using inorder predecessor 40 is also correct.)

##### Q6 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 6.1** -- When is a BST needed? Connect with real-life examples.

#### When we need a BST

**Definition:** We need a BST when data must be kept SORTED all the time while we keep inserting, deleting, and searching - all in O(log n) on average.
**Simple:** Use a BST when you want fast search AND sorted order together, even when the data keeps changing.
**Example:** A dictionary - words are always in alphabetical order, and you find a word by opening the middle and moving left or right, not by reading every page.

Why not just an array or a hash table?
- Sorted array : search is fast (binary search, O(log n)), but every insert/delete shifts elements -> O(n).
- Hash table   : search is O(1), but data has NO order - you cannot ask "give me all marks between 35 and 65" or "next higher value" efficiently.
- BST          : keeps order AND gives O(log n) search, insert, delete.

```text
   When to use a BST:
   Situation                              | Real-life example
   ---------------------------------------+-----------------------------------
   Search + frequent insert/delete        | Live leaderboard in an online
                                          | contest
   Need data in sorted order anytime      | Student list sorted by roll no.
                                          | (inorder traversal)
   Range queries ("between X and Y")      | Flights between 6 pm and 9 pm;
                                          | products priced Rs.500-1000
   Nearest / next higher / next lower     | Nearest available appointment slot
   Min / max quickly                      | Lowest bid, highest score
   Ordered maps / sets in libraries       | Java TreeMap/TreeSet, C++ map/set
   Database & file system indexes        | B-tree / B+ tree (generalised BST)
```

Python - search, sorted output, and range query with one BST:

class Node: def __init__(self, key): self.key = key self.left = None self.right = None

def insert(root, key): if root is None: return Node(key) if key < root.key: root.left = insert(root.left, key) else: root.right = insert(root.right, key) return root

def search(root, key):                    # returns (found, steps) steps = 0 while root: steps += 1 if key == root.key: return True, steps root = root.left if key < root.key else root.right return False, steps

def inorder(root, out):                   # gives sorted order if root: inorder(root.left, out) out.append(root.key) inorder(root.right, out) return out

def range_query(root, lo, hi, out):       # all keys between lo and hi if root is None: return out if lo < root.key: range_query(root.left, lo, hi, out) if lo <= root.key <= hi: out.append(root.key) if root.key < hi: range_query(root.right, lo, hi, out) return out

root = None
for k in [50, 30, 70, 20, 40, 60, 80]: root = insert(root, k)

print(search(root, 60))               # (True, 3)  -> 3 steps, not 7
print(inorder(root, []))              # [20, 30, 40, 50, 60, 70, 80]
print(range_query(root, 35, 65, []))  # [40, 50, 60]

**FAQ 6.2** -- Why do we need to learn BST?

#### Why learn BST

**Definition:** BST is the base idea behind many advanced data structures and real systems. It teaches how "divide the search space in half" works on data that keeps changing.
**Simple:** Learn BST because databases, libraries, and advanced trees are all built on the same idea.
**Example:** Learning to ride a bicycle before a motorbike - the balance skill is the same, only the machine is bigger.

Reasons:
1. Foundation for balanced trees AVL tree and Red-Black tree are BSTs that balance themselves. Red-Black trees are used inside Java TreeMap, C++ std::map, and the Linux kernel scheduler.
2. Foundation for database indexes B-tree / B+ tree (used in MySQL, PostgreSQL, Oracle indexes and file systems) is a BST idea extended to many keys per node.
3. Teaches binary search on dynamic data Binary search works on a fixed sorted array; BST brings the same O(log n) idea to data that is constantly inserted and deleted.
4. Builds recursion and tree skills Insert, delete, and traversals are classic recursion - the base for heaps, tries, segment trees, decision trees in ML, and expression trees in compilers.
5. Interview favourite Common questions: validate a BST, kth smallest element, lowest common ancestor, convert sorted array to balanced BST, inorder successor.

#### Important limitation - skewed BST (frequently asked)

**Definition:** If keys are inserted in sorted order, every node goes to one side and the BST becomes like a linked list. Height becomes n, so search becomes O(n) instead of O(log n).
**Example:** A queue where everyone stands in one straight line - to reach the last person you pass everyone.

Insert 20, 30, 40, 50, 60, 70, 80 (sorted):

20 \ 30 \ 40 \ ...  80        height = 7, search(80) takes 7 steps

Balanced tree with the same 7 keys: height = 3, search takes at most
3 steps.
**Solution:** self-balancing BSTs (AVL, Red-Black) rotate nodes after insert/delete to keep height about log n.

```text
BST vs other structures:
   Operation          | Unsorted array | Sorted array | Hash table | Balanced BST
   -------------------+----------------+--------------+------------+-------------
   Search             | O(n)           | O(log n)     | O(1) avg   | O(log n)
   Insert / delete    | O(1) / O(n)    | O(n)         | O(1) avg   | O(log n)
   Sorted output      | O(n log n)     | O(n)         | Not ordered| O(n) inorder
   Range query        | O(n)           | O(log n + k) | O(n)       | O(log n + k)
   Min / max          | O(n)           | O(1)         | O(n)       | O(log n)
   (k = number of results; plain BST worst case is O(n) when skewed)
```

Interview one-liner: "Use a hash table when you only need exact lookups.
Use a BST (balanced) when you also need sorted order, range queries, or
next-higher / next-lower values - that is why databases use B-trees, not
hash tables, for most indexes."
