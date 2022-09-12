## Singleton

```
The singleton pattern is a way to make sure 
that a class has only one instance 
and it provides a single point of access to it.

The pattern specifies that the class should be responsible it self
for keeping track of its sole instance.

It can further ensure that no other instance can be created by intercepting
requests for creating new objects and provide a way to access the sole instance.
```
### What's wrong with Singleton
- Data inconsistency
- Hidden dependencies
- Untestable code
- Breaks SOLID

### When should we use Singleton?
- Do need exactly one instance of that class, and creation of second instance can be dangerous

### Refer
- [Singleton - Good or Bad?
](https://www.youtube.com/watch?v=x6gbDWFNin4&ab_channel=iCode)

## Factory

- [Factory Method Pattern](https://www.mastering-swift.com/post/factory-method-pattern-protocol-oriented-design-pattern?utm_campaign=SwiftlyRush%2BMonthly&utm_medium=web&utm_source=SwiftlyRush_Monthly_38)
- [Abstract Factory Pattern](https://www.mastering-swift.com/post/abstract-factory-pattern-protocol-oriented-design-pattern?utm_campaign=SwiftlyRush%2BMonthly&utm_medium=web&utm_source=SwiftlyRush_Monthly_39)

## SOLID
### Single Responsibility
- Each class should have only one responsibility

### Open-Closed
- Class should be opened for extension but closed for modification
- Open for extension
- Closed for modification

### Liskov Substitution
- Child class should not break the parent class type definitions

### Interface Segregation
- Implement only what you need

### Dependency Inversion
- Depend on abstractions, not on concretions

### Refer
- [SOLID Principle](https://daddycoding.com/2020/01/24/what-is-solid/)

## State Machine
- [State Machine](https://schoolofswift.com/articles/state-machines-101)