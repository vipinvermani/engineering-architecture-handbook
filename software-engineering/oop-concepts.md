# Object-Oriented Programming (OOP)

Object-oriented programming is a programming paradigm that organizes
software around objects containing state (data) and behavior (methods).

Its primary objectives are modularity, reusability, maintainability,
and extensibility.

## 1. Core Concepts

| Concept | Definition | Example |
|---|---|---|
| Class | Blueprint defining state and behavior | BankAccount |
| Object | Instance of a class | savings_account |
| Attribute | Data associated with an object or class | balance |
| Method | Function associated with an object or class | withdraw() |
| Constructor | Initializes an object when it is created | __init__() in Python* |
| State | Current values of an object's attributes | Account balance is $500 |
| Behavior | Actions an object can perform through its methods | Deposit or withdraw money |
| Object Identity | Uniquely distinguishes an object from other objects, even when their state is identical | Two bank account objects with the same balance |

*Technically, Python's `__new__()` creates the object, while
`__init__()` initializes it.

---

## 2. Four Pillars of OOP

| Pillar | Definition | Purpose | Example |
|---|---|---|---|
| Encapsulation | Bundles state and behavior within an object while controlling access to its internal state | Protect data integrity | Modify account balance only through deposit() and withdraw() methods |
| Abstraction | Exposes essential functionality while hiding unnecessary implementation details | Reduce complexity | Withdraw money without knowing how transactions are processed internally |
| Inheritance | Allows a class to inherit and extend the attributes and methods of another class | Reuse and specialize behavior | SavingsAccount inherits from BankAccount |
| Polymorphism | Allows different objects to provide different implementations through a common interface | Flexibility and extensibility | Different account types implement calculate_interest() differently |

---


## 3. Object Relationships

| Relationship | Meaning | Definition | Example |
|---|---|---|---|
| Inheritance | IS-A | A class extends or specializes another class | SavingsAccount is a BankAccount |
| Association | USES / KNOWS-A | Objects interact or maintain a relationship without implying ownership | Customer interacts with Bank |
| Aggregation | HAS-A (weak ownership) | A specialized "has-a" relationship between two classes where one class (the container or "whole") references another class (the "part"), while both can exist independently. If the container object is destroyed or deleted, the contained objects still survive. | Department has Employees |
| Composition | HAS-A (strong ownership) | An object owns components whose conceptual lifecycle depends on it | Order has OrderItems |
| Dependency | DEPENDS-ON | An object relies on another object to perform an operation | PaymentService depends on NotificationService |

### Key Distinctions

- **Inheritance:** Represents specialization.
- **Association:** Represents a relationship between independent objects.
- **Aggregation:** Represents a whole-part relationship with independent lifecycles.
- **Composition:** Represents a whole-part relationship with strong ownership.
- **Dependency:** Represents reliance on another object or component.

Aggregation and composition are specialized forms of association.

---

## 4. Attributes

Attributes represent the state associated with an object or class.

### 4.1 Types of Attributes

| Type | Scope | Purpose | Example |
|---|---|---|---|
| Instance attribute | Individual object | Maintain object-specific state | Account balance |
| Class attribute | Class | Maintain shared data or configuration | Bank name |

```python
class BankAccount:
    bank_name = "Metro Bank"     # Class attribute

    def __init__(self, owner):
        self.owner = owner      # Instance attribute
        self.balance = 0        # Instance attribute
```

### 4.2 Attribute Shadowing

An instance attribute can have the same name as a class attribute.
For ordinary attributes, the instance attribute takes precedence.

```python
a1 = BankAccount("Alice")
a2 = BankAccount("Bob")

a1.bank_name = "City Bank"
BankAccount.bank_name = "National Bank"

print(a1.bank_name)           # City Bank
print(a2.bank_name)           # National Bank
print(BankAccount.bank_name)  # National Bank
```

| Operation | Effect |
|---|---|
| `self.bank_name = value` | Creates or modifies an instance attribute |
| `BankAccount.bank_name = value` | Modifies a class attribute |
| `cls.bank_name = value` | Modifies an attribute on the class represented by `cls` |

**Key takeaway:** Instance attributes can be created outside `__init__()`,
although initializing them inside `__init__()` generally provides a more
predictable object structure.

### 4.3 Shared Mutable State

Mutable class attributes can cause unintended sharing of data across instances.

```python
# Incorrect: all instances share the same list
class BankAccount:
    transactions = []


# Correct: each instance has its own list
class BankAccount:
    def __init__(self):
        self.transactions = []
```

```mermaid
flowchart LR
    subgraph Shared["Incorrect: shared class state"]
        A1["Account A"] --> L["Shared transactions list"]
        B1["Account B"] --> L
    end
    subgraph Separate["Correct: instance state"]
        A2["Account A"] --> LA["A's transactions list"]
        B2["Account B"] --> LB["B's transactions list"]
    end
```

#### Assignment vs. Mutation

| Operation | Effect |
|---|---|
| `a1.transactions = []` | Assigns a new list reference to an instance attribute |
| `a1.transactions.append(value)` | Modifies the existing referenced list |
| `self.transactions = []` inside `__init__()` | Initializes a new list for each instance |

### 4.4 Attribute Visibility and Access Control

| Mechanism | Purpose |
|---|---|
| `attribute` | Public attribute |
| `_attribute` | Non-public attribute by convention |
| `__attribute` | Name mangling to reduce accidental access and subclass naming conflicts |
| `@property` | Provides controlled attribute access through a method |
| `@property_name.setter` | Provides controlled modification and validation |
| `Final` | Signals to static type checkers that reassignment is not permitted |

#### Read-Only Properties

```python
class BankAccount:
    def __init__(self):
        self._balance = 0

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Invalid amount")
        self._balance += amount
```

```python
account = BankAccount()

account.deposit(100)
print(account.balance)   # 100

account.balance = 500   # AttributeError
```

#### Controlled Modification Using a Setter

```python
class PasswordPolicy:
    def __init__(self):
        self._min_length = 12

    @property
    def min_length(self):
        return self._min_length

    @min_length.setter
    def min_length(self, value):
        if value < 8:
            raise ValueError("Minimum length too low")

        self._min_length = value
```

The length values are illustrative, not a production password policy.

#### Protecting Class Attributes

```python
from typing import Final


class Configuration:
    MAX_RETRIES: Final[int] = 3
```

Python does not enforce strict private access or constants by default.

- `Final` identifies reassignment as an error during static type checking;
  it does not prevent reassignment at runtime.
- `@property` without a setter provides a read-only public instance property,
  not a protected class constant.
- Strict runtime protection of class attributes generally requires custom
  mechanisms such as metaclasses.

---

## 5. Methods

Methods define behavior associated with an object or class.

### 5.1 Types of Methods

| Type | Scope | Implicit Parameter | Common Use |
|---|---|---|---|
| Instance method | Individual object | `self` | Read or modify object-specific state |
| Class method | Class | `cls` | Class-level operations and alternative constructors |
| Static method | Neither implicitly | None | Related validation and utility functions |

### 5.2 Choosing the Appropriate Method

```mermaid
flowchart TD
    A{"Does it need access to a specific object?"}
    A -->|Yes| B["Instance method: self"]
    A -->|No| C{"Does it need access to the class itself?"}
    C -->|Yes| D["Class method: cls"]
    C -->|No| E["Static method if logically related to the class"]
```

If an independent utility has no meaningful relationship to the class,
consider a standalone function instead.

### 5.3 Python Example

```python
class BankAccount:
    bank_name = "Metro Bank"

    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    # Instance method
    def deposit(self, amount):
        if not self.is_valid_amount(amount):
            raise ValueError("Invalid amount")

        self.balance += amount

    # Class method
    @classmethod
    def change_bank_name(cls, name):
        cls.bank_name = name

    # Alternative constructor
    @classmethod
    def from_string(cls, data):
        owner, balance = data.split(",")
        return cls(owner, int(balance))

    # Static method
    @staticmethod
    def is_valid_amount(amount):
        return amount > 0
```

#### Usage

```python
account = BankAccount("Alice", 1000)

account.deposit(100)

BankAccount.change_bank_name("City Bank")

account2 = BankAccount.from_string("Bob,2000")

BankAccount.is_valid_amount(100)
```

For an instance method, `account.deposit(100)` automatically passes the
instance as `self`, equivalent here to `BankAccount.deposit(account, 100)`.
A class method receives the class as `cls`; a static method receives neither
implicitly.

These banking examples use simplified data and validation for teaching;
they are not production financial implementations.

### 5.4 Common Method Decorators

A decorator takes a function, method, or class and returns a replacement,
which can wrap, transform, or configure its behavior.

| Decorator | Purpose |
|---|---|
| `@classmethod` | Automatically passes the class as the first argument |
| `@staticmethod` | Prevents automatic passing of an instance or class argument |
| `@property` | Exposes a method through attribute-style access |
| `@property_name.setter` | Defines controlled assignment to a property |
| `@abstractmethod` | Specifies an abstract method that concrete subclasses must implement when used with an abstract base class |

We'll cover `@abstractmethod` further in Section 6: Abstract Classes and Interfaces.

### 5.5 Why It Matters

- **Correct ownership:** Places behavior with the object or class responsible for it.
- **State isolation:** Prevents unintended modifications to shared class state.
- **Readability:** Communicates intended behavior to other developers.
- **Extensibility:** Alternative constructors using `cls` support subclass instantiation.
- **Organization:** Keeps related functionality together without unnecessarily creating objects.

---

## 6. Class Types, Abstract Classes and Interfaces

### 6.1 Common Class Types and Contracts

| Type | Definition | Python Mechanism |
|---|---|---|
| Concrete class | A fully implemented class that can be instantiated | `class BankAccount:` |
| Abstract class | A common foundation that can define shared behavior and mandatory operations for subclasses | `ABC`, `@abstractmethod` |
| Interface | A contract defining the behavior that implementations must support | `Protocol` or abstract base class |
| Final class | A class intended to prevent further inheritance | `@final` |
| Data class | A class primarily designed to represent structured data | `@dataclass` |
| Enum class | A predefined set of named values | `Enum` |
| Generic class | A class that supports different specified types | `Generic`, type parameters |
| Immutable class | A class designed to prevent changes to instance state after creation | `@dataclass(frozen=True)` |

These categories are not mutually exclusive. A class can be concrete,
generic and immutable simultaneously.

An interface is a distinct language construct in languages such as Java
and C#. Python supports interface-like contracts through protocols and
abstract base classes.

### 6.2 Abstract Classes

An abstract class provides a common foundation for related subclasses.
It can define:

- Shared attributes.
- Shared implemented methods.
- Abstract methods that concrete subclasses must implement.

```python
from abc import ABC, abstractmethod


class BaseConnector(ABC):

    def audit(self):
        print("Recording audit event")

    @abstractmethod
    def aggregate(self):
        pass


class JDBCConnector(BaseConnector):

    def aggregate(self):
        print("Aggregating database records")
```

```python
connector = JDBCConnector()

connector.audit()
connector.aggregate()
```

A concrete subclass must implement outstanding abstract methods before it
can be instantiated.

Implemented methods can still be overridden unless additional restrictions
are introduced.

**Purpose:** Common foundation, reuse of implementation and specialization.

### 6.3 Interfaces

An interface defines a behavioral contract without requiring consumers
to depend on a particular implementation.

```python
from typing import Protocol


class NotificationService(Protocol):

    def send(self, message: str) -> None:
        ...


class EmailService:

    def send(self, message: str) -> None:
        print(f"Email: {message}")


class SMSService:

    def send(self, message: str) -> None:
        print(f"SMS: {message}")
```

Both implementations satisfy the `NotificationService` contract.

```python
def notify(service: NotificationService, message: str):
    service.send(message)


notify(EmailService(), "Access approved")
notify(SMSService(), "Access approved")
```

Python protocols support structural typing: implementing classes do not
need to explicitly inherit from the protocol. Contract compatibility can
be checked using static type checkers.

**Purpose:** Loose coupling, compatibility and interchangeable implementations.

### 6.4 Abstract Class vs. Interface

| Aspect | Abstract Class | Interface |
|---|---|---|
| Primary design intent | Common foundation | Behavioral contract |
| Common implementation | Usually provided when needed | Not the primary purpose |
| Shared state | Supported | Generally contract-focused |
| Relationship | Often IS-A | CAN-DO |
| Benefits | Reuse and specialization | Decoupling and interoperability |
| Example | Reusable connector framework | Common connector operations |

#### Real-World Analogy

- **Abstract class:** A franchise provides a common foundation, resources
  and operating procedures while requiring individual franchises to
  implement certain responsibilities.
- **Interface:** An electrical connection standard allows completely
  different devices to connect through a common contract.

#### Enterprise Example

Consider an IAM platform integrating multiple applications.

- An **interface** defines the required integration operations, such as
  retrieving accounts and permissions.
- An **abstract connector class** provides reusable connection management,
  retries, error handling and logging.
- **Concrete connector classes** provide application-specific implementations.

Abstract classes and interfaces can coexist within the same architecture.

### 6.5 Related Python Decorators

| Decorator | Purpose | Enforcement |
|---|---|---|
| `@abstractmethod` | Requires implementation of an abstract method in a concrete subclass | Runtime instantiation checks when used with ABC |
| `@final` on a class | Indicates the class should not be subclassed | Static type checking |
| `@final` on a method | Indicates the method should not be overridden | Static type checking |
| `@dataclass` | Generates common methods for data-oriented classes | Runtime code generation |
| `@dataclass(frozen=True)` | Restricts reassignment of instance fields | Runtime checks; not deep immutability |

### 6.6 Key Takeaways

- Depend on contracts rather than specific implementations.
- Use abstract classes when related implementations benefit from a common
  foundation.
- Use interfaces when implementations need to be interchangeable.
- Abstract classes do not automatically prevent method overriding.
- Avoid unnecessary inheritance when composition can provide greater
  flexibility.
