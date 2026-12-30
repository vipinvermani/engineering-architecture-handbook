# 03 — Methods and Behavior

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

We'll cover `@abstractmethod` further in [Section 6: Abstract Classes and Interfaces](04-classes-and-contracts.md#6-class-types-abstract-classes-and-interfaces).

### 5.5 Why It Matters

- **Correct ownership:** Places behavior with the object or class responsible for it.
- **State isolation:** Prevents unintended modifications to shared class state.
- **Readability:** Communicates intended behavior to other developers.
- **Extensibility:** Alternative constructors using `cls` support subclass instantiation.
- **Organization:** Keeps related functionality together without unnecessarily creating objects.

---

[OOP learning roadmap](README.md) | [Previous: Attributes and State](02-attributes-and-state.md) | [Next: Classes and Contracts](04-classes-and-contracts.md)
