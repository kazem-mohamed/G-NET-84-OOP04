# Assignment 04 Theory Answers

## Question 1: Abstraction

### a) What is abstraction in object-oriented programming?

Abstraction is the practice of modeling the essential behavior of an object while hiding the implementation details that a caller does not need to know. A caller works with a clear contract, such as a shipment's estimated cost or printing behavior, without depending on the formula or output implementation inside a particular shipment type.

### b) Why is abstraction considered one of the four pillars of OOP?

Abstraction reduces complexity by giving code a focused public contract instead of exposing every internal detail. It protects object invariants, reduces coupling, and lets implementations change without forcing changes on their callers. It also enables polymorphism: code can depend on an abstract type or capability and work with many concrete implementations.

## Question 2: Abstract Classes vs. Interfaces

### a) What is the difference between an abstract class and an interface?

An abstract class is a base class that may contain instance state, constructors, concrete members, abstract members, and members with different access levels. A derived class inherits from one abstract class. An interface defines a contract that implementing types must satisfy. It is suited to capabilities; an implementing class can implement many interfaces. Modern C# interfaces can contain default member implementations, but they do not provide per-object instance state or constructors.

### b) When would you choose an interface instead of an abstract class?

Choose an interface when unrelated classes need the same capability, when a class must combine several capabilities, or when callers should depend only on a small contract. For example, `ITrackable` can be implemented by every shipment type and consumed by reporting code without requiring that code to know the shipment's concrete class. Choose an abstract class when related types need shared state, validation, or reusable implementation.

### c) Can a class inherit from multiple abstract classes? Can it implement multiple interfaces?

A C# class can inherit from only one class, whether that class is abstract or concrete. It can implement multiple interfaces in addition to inheriting from its single base class.
