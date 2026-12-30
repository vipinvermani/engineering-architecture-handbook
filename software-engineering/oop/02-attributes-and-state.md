# 02 — Attributes and State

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

[OOP learning roadmap](README.md) | [Previous: OOP Fundamentals](01-oop-fundamentals.md) | [Next: Methods and Behavior](03-methods-and-behavior.md)
