Welcome to the Design Patterns wiki!
# 1. Creational Patterns:
## 1. Abstract Factory
## 2. Builder
## 3. Factory Method
## 4. Prototype
## 5. Singleton

***

# 2. Structural Patterns:
## 1. Adapter
## 2. Bridge
## 3. Composite
## 4. Decorator
## 5. Facade 
Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.
--------------
Use the Facade pattern when…
A system has several identifiable subsystems and:
* The abstractions and implementations of a subsystem are tightly coupled.
* The system evolves and gets more complex, but early adopters might want to retain their simple views.
* You want to provide alternative novice, intermediate, and “power user” interfaces.
* There is a need for an entry point to each level of layered software.

But consider using instead:
* The Abstract Factory pattern for designs where subsystems create objects on behalf of the client.
Choose the Facade you need…
Opaque
Subsystem operations can only be called through the Facade.
Transparent
Subsystem operations can be called directly as well as through the Facade.
Singleton
Only one instance of the Facade is meaningful.
## 6. Flyweight
## 7. Proxy
***
# 3. Behavioral Patterns:
## 1. Chain of Responsibility
## 2. Command
## 3. Interpreter
## 4. Iterator
## 5. Mediator
## 6. Memento
## 7. Observer
## 8. State
## 9. Strategy
## 10.Template Method
## 11.Visitor

***
 
