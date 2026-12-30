# 01 — OOP Fundamentals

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

[OOP learning roadmap](README.md) | [Next: Attributes and State](02-attributes-and-state.md)
