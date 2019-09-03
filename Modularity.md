What is module?
ans: 
Module is an independent separable component or part of a system(software or hardware).

What is modularity?
ans: 
In software engineering, 
modularity refers to the extent to which a software/Web application may be divided into smaller modules.
here modules are capable of serving a specified business domain.
example: search for trains avilability, book the ticket, payment, etc. 

Why modularity?
ans:
We use modularity to change subcomponents of the system without affecting whole system.
We use Modularity to enable re-usability and to minimizes duplication.
we use modularity to make multiple modules first and then link and combine them to form a complete system.

What is modular architecture?
ans:
Modular Architecture is exactly what you think it is — a way to manage the complexity of a problem by breaking them down to smaller manageable modules.
Modules are separate components those can be connected together.

The beauty of modular architecture is that you can replace or add any one component (module) without affecting the rest of the system. 

Modular Architecture, as a style, helps us view the system, not just in layers or services, but goes one level below as composition of smaller, physical modules.

 Modular Architecture defines module as a “deployable, manageable, natively reusable, composable, stateless unit of software that provides a concise interface to consumers”.
 
 In Java, a JAR file represents the essence of a module.

These modules have clear business context, confines them to enclosing physical layer, works within the context that they are provided and express their scope through a public interface. 

They help us in understanding, extending and managing the system during design and during run time, that is, design time modularity and run time modularity.

-------------------------------------------------------------------------------------
Modularity in software development can be boiled down into three guiding principles:

Strong encapsulation: hide implementation details inside components, leading to low coupling between different parts. Teams can work in isolation on decoupled parts of the system.

Well-defined interfaces: you can't hide everything (or else your system won't do anything meaningful), so well-defined and stable APIs between components are a must. A component can be replaced by any implementation that conforms to the interface specification.

Explicit dependencies: having a modular system means distinct components must work together. You'd better have a good way of expressing (and verifying) their relationships.

The focus of modular architecture is how you design the physical composition of the application.

Many of these principles can be realized with microservices. A microservice can be implemented in any way, as long as it exposes a well-defined interface (oftentimes a REST API) for other services. Its implementation details are internal to the service, and can change without system-wide impact or coordination. Dependencies between microservices are typically not quite explicit at development-time, leading to possible service orchestration failures at run-time. Let's just say this last modularity principle could use some love in most microservice architectures.

So, microservices realise important modularity principles, leading to tangible benefits:

Teams can work and scale independently.
Microservices are small and focused, reducing complexity.
Services can be internally changed or replaced without global impact.
What's not to like? Well, along the way you've gone from a single (albeit slightly obese) application to a distributed system of microservices. This brings an enormous amount of operational complexity to the table. Suddenly, you need to continuously deploy many different (possibly containerized) services. New concerns arise: service discovery, distributed logging, tracing and so on. You are now even more prone to the fallacies of distributed computing. Versioning of interfaces and configuration management become a major concern. The list goes on and on.

It turns out there is as much complexity in the connections between microservices as there is in the combined business logic of all individual microservices. And to get here, you can't just take your monolith and chop it up. Whereas 'spaghetti code' in monolithic codebases is problematic, putting a network boundary in between escalates these entanglement issues to downright painful.
---------------------------------------------------------------------------------------------------------------------

Java 9 Modularity
----------------

What and Why
------------
1)
Maintainability is one of the most significant concerns in software design and evolution.
We want a code base that is loosely coupled, highly cohesive, extremely readable, and can be understandable at a glance.
We design our classes and organize them in packages.
So far so good, but when we have hundreds of packages, the dependencies between them are not visible at one look.
Therefore, we need something more than packages to organize our code base to make it more maintainable.

2)
Another problem is the Java classpath and how it runs our codes.
All JAR classes and libraries are flattened into the classpath.
When these JAR files have multiple version of a class on the runtime, the Java ClassLoader can load only one version of that class. In this way, there is ambiguity about how your program is going to work, and ambiguity is a bad thing.
This issue is so frequent that you might know it as “JAR Hell.”

3)
Another problem with the classpath is that it doesn’t follow the “Fail First” principle.
You may have missing classes that exist in the classpath, but not in the production environment.
Until you get the JavaClassDefError exception at runtime, you can’t be sure what is missing.

4)
Finally, the big issue with the classpath is encapsulation.
Every class on the classpath has access to each other, and this is an encapsulation violation.
We want to hide our internal APIs, and that’s why we need another level of encapsulation (“Strong Encapsulation”) and control over the access to our classes in our packages.

So finally Modules are going to fix these issues.

What is a module? 
ans:
A module has a name, it groups related code, and is self-contained.
A module describes explicitly what it needs from other modules and which part of it is visible to other modules.
In this manner, dependencies between modules are crystal clear.
We have Strong Encapsulation, which means we can hide our internal APIs, and finally, we now follow the “Fail First” principle. Therefore, when there is a missing module or a conflict, you will get an error.

Modularizing the JDK allows JDK developers to manage the huge complexity of it. When you write a tiny and straightforward application that doesn’t use RMI, CORBA, Java EE, and other stuff, why do you need a full, huge, and heavy JRE? Isn’t it wiser to have your runtime image only contain the modules you need? Now with a modularized platform, it’s possible.

diagram

This is how the JDK now looks.
On the bottom, we have the “java.base” module that every other module implicitly or explicitly depends on.
As you can see, this dependency graph is a DAG, which means no circular dependencies allowed.

diagram

In the module-info.java file, you describe the name of your module, what it requires to work, and which packages are visible outside this module.

For example, you can see what packages java.sql exports (makes visible) and which modules it requires.

jdbc:oracle:thin:@odbcoda-866-01.inmarsat.com:8200/SVWUAT1B