Welcome to the SolidPrinciple wiki!  
You can learn more details at [solid principles](https://dotnettutorials.net/course/solid-design-principles/)  

**MyNotes**:  
These design principles provide us with multiple ways to move the tightly coupled code between the software components which makes the software designs more understandable, flexible and maintainable.  

**Why do we need SOLID Principles?**  
As a developer, we start developing applications using our experience and knowledge. But over time, the applications might arise bugs. We need to alter the application design for every change request or for a new feature request.  

**Advantages of SOLID Principles in C#**  
1. Maintainability:   
1. Testability:  
1. Flexibility and Extensibility:  
1. Parallel Development:  

**Single Responsibility Principle(SRP) in C#**  
The Single Responsibility Principle states that “Each software module or class should have only one reason to change“. In other words, we can say that each module or class should have only one responsibility to do.  

**What is the Open-Closed Principle in C#?**  
The Open-Closed Principle states that “software entities such as modules, classes, functions, etc. should be open for extension, but closed for modification“.  
Open-Closed Principle in C#  
As per the Open-Closed principle, _**Instead of “MODIFYING”, we should go for “EXTENSION”.**_  

**What is the Liskov Substitution Principle?**  
The Liskov Substitution Principle is a Substitutability principle in object-oriented programming Language. This principle states that, if S is a subtype of T, then objects of type T should be replaced with the objects of type S.  

In other words, we can say that objects in an application should be replaceable with the instances of their subtypes without modifying the correctness of that application.  

**For example**, the father is a teacher whereas his son is a doctor. So here, in this case, the son can’t simply replace his father even though both belong to the same family.  

**What is the Interface Segregation Principle in C#?**  
The Interface Segregation Principle states that “Clients should not be forced to implement any methods they don’t use. Rather than one fat interface, numerous little interfaces are preferred based on groups of methods with each interface serving one submodule“.  

Let us break down the above definition into two parts.  

1. First, no class should be forced to implement any method(s) of an interface they don’t use.
1. Secondly, instead of creating a large or you can say fat interfaces, create multiple smaller interfaces with the aim that the clients should only think about the methods that are of interest to them.  

**Dependency Inversion Principle in C#**  
 “a high-level module should not depend on low-level modules. Both should depend on the abstraction”.  

So, first, we need to figure out which one is the high-level module (class) and which one is the low-level module (class) in our example. A high-level module is a module which always depends on other modules.  
