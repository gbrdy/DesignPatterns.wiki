#  What are Design Patterns?
Design patterns are like **software templates** that occurs in multiple instances while designing Software Application or Framework

We have to give kudos to Gang Of Four:** Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides** were the authors of the book on the Java Design Patterns.

# Types of Design Patterns
* Creational Design Patterns are concerned with the method of creating Objects.
* Structural Design Patterns deal with the composition of classes and objects which form larger structures.
* Behaviour Design Patterns are concerned with the responsibility and interaction between the objects.
* JEE Design Patterns are concerned with providing solutions to the Java EE-based software applications and frameworks.

## Creational Design Patterns
These are preferred during the process of class initiation.

**Factory Design Pattern:** It follows the principle of “Define an interface or abstract class for creating an object but let the subclasses decide which class to instantiate“.

Advantages:
It is designed to allow all the sub-classes to choose the type of objects so as to create them.

**Singleton Design Pattern:** It follows “define a class that has only one instance and provides a global point of access to it“. The class must ensure that only a single instance should be created and a single object can be used by all other classes.

Advantages:
It is designed to save memory.
The object is not created on every request, instead, a single instance is reused.

Example: We have a MySQL Database. Let us insert data into the database using one single object instance. Here, we have 4 different operations that are performed onto the database and all of those operations use one single object instance.

## Structural Design Patterns
This deal with the **composition** of classes and objects which form larger structures. They simplify the structure by identifying the **relationship ** between the **classes** and **objects**.

**Facade Design Pattern**: Describes a higher-level interface that makes the subsystem easier to use. Every Abstract Factory is a Facade Design Pattern.

Advantages:
It protects the end-users from the complex sub-system components.

**Adapter Design Pattern**: Provides the interface according to client requirement while using the services of a class with a different interface. The Adapter Pattern is also known as Wrapper.

Advantages:
It is designed to enable two or more previously incompatible objects to interact with each other.

## Behavioural Design Patterns 
These are concerned with the responsibility and interaction between the objects. These Design Patterns make sure the objects are loosely coupled, yet, can easily communicate with each other.

**Strategy Design Pattern**: It defines a family of functionality and encapsulates each one, and make them interchangeable. The Strategy Pattern is also known as Policy.

Advantages:
It is designed to provide a substitute for sub-classes.

**Command Design Pattern:**
It encapsulates a request under an object as a command and passes it to the invoker object. Invoker object looks for the appropriate object which can handle this command and pass the command to the corresponding object and that object executes the command. It is also known as Action or Transaction.

Advantages:
It separates the object that invokes the operation with the object that actually performs the operation.

**Observer Design Pattern:** It defines a one-to-one dependency so that when one object changes state, all its dependents are notified and updated automatically. The Memento pattern is also known as Dependents or Publish-Subscribe.

Advantages:
It illustrates the coupling between the objects and the observer.
It provides support for broadcast-type communication.

## JEE Design Patterns 
These are concerned with providing solutions to the Java EE-based software applications and frameworks. These patterns are widely used in Spring.

**MVC Design Pattern**: MVC Design Pattern is defined as follows:

Models are basically objects used as blueprints for all of the objects that will be used in the application.

Views are used to represent the presentational aspect of the information and data located in the models.

Controllers control and act as both of the Models as well as Views. They serve as a connection between the Models and Views. Controllers are capable to instantiate, update and delete models. They load them with information and then send the data to the views to present to the end-user.

Advantages:
It support multiple views for a model. 

**DAO Design Pattern**: DAO is a pattern in which objects are dedicated to the communication with the Data Layer. These objects instantiate “SessionFactories” and handle all of the logic behind communicating with the database.

Advantages:
It uses common calls to retrieve objects.




