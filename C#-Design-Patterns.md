Welcome to the Design Patterns wiki!
# 1. Creational Patterns:
## 1. Abstract Factory
### Provide an interface for creating families of related or dependent objects without specifying their concrete classes.
--------------
Use the Abstract Factory pattern when…
* A system should be independent of how its products are created, composed, and represented.
* A system can be configured with one of multiple families of products.
* The constraint requiring products from the same factory to be used together must be enforced.
* The emphasis is on revealing interfaces, not implementations.

## 2. Builder
### Separate the construction of a complex object from its representation so that the same construction process can create different representations.
--------------
Use the Builder pattern when…
* The algorithm for creating parts is independent from the parts themselves.
* The object to be assembled might have different representations.
* You need fine control over the construction process.

## 3. Factory Method
### Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses.
--------------
Use the Factory Method pattern when…
* Flexibility is important.
* Objects can be extended in subclasses
* There is a specific reason why one subclass would be chosen over another—this logic forms part of the Factory
Method.
* A client delegates responsibilities to subclasses in parallel hierarchies.
Consider using instead....
* The Abstract Factory, Prototype, or Builder patterns, which are more flexible (though also more complex).
* The Prototype pattern to store a set of objects to clone from the abstract factory.
## 4. Prototype
### Specify the kind of objects to create using a prototypical instance, and create new objects by copying this prototype.
--------------
Use the Prototype pattern when…
You want to:
* Hide concrete classes from the client.
* Add and remove new classes (via prototypes) at runtime.
* Keep the number of classes in the system to a minimum.
* Adapt to changing structures of data at runtime.
## 5. Singleton
### Ensure a class has only one instance and provide a global point of access to it.
--------------
Use the Singleton pattern when …
* You need to ensure there is only one instance of a class.
* Controlled access to that instance is essential.
* You might need more than one instance at a later stage.
* The control should be localized in the instantiated class, not in some other mechanism.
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
 
