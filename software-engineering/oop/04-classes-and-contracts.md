# 04 — Classes and Contracts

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

---

[OOP learning roadmap](README.md) | [Previous: Methods and Behavior](03-methods-and-behavior.md)
