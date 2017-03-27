**Multi layered Architecture:**
•	MLA is an architectural model that propose the organization of the software components into different layers.
•	Each of those layers is implemented as a physically separated container of software components.
•	The main design principle behind an MLA is the Separation of Concerns (SoC). 	
o	Concerns are the different aspects of software functionality. For instance, the "business logic" of software is a concern, and the interface through which a person uses this logic is another.
o	The separation of concerns is keeping the code for each of these concerns separate. Changing the interface should not require changing the business logic code, and vice versa.
o	Model-View-Controller (MVC) design pattern is an excellent example of separating these concerns for better software maintainability.
**What Is Layered Architecture?**
A Layered Architecture, as I understand it, is the organization of the project structure into four main categories: presentation, application, domain, and infrastructure. Each of the layers contains objects related to the particular concern it represents.
•	The presentation layer contains all of the classes responsible for presenting the UI to the end-user or sending the response back to the client (in case we’re operating deep in the back-end).
•	The application layer contains all the logic that is required by the application to meet its functional requirements and, at the same time, is not a part of the domain rules. In most systems that I've worked with, the application layer consisted of services orchestrating the domain objects to fulfill a use case scenario.
•	The domain layer represents the underlying domain, mostly consisting of domain entities and, in some cases, services. Business rules, like invariants and algorithms, should all stay in this layer.
•	The infrastructure layer (also known as the persistence layer) contains all the classes responsible for doing the technical stuff, like persisting the data in the database, like DAOs, repositories, or whatever else you’re using.
There are two important rules for a classical Layered Architecture to be correctly implemented:
1.	All the dependencies go in one direction, from presentation to infrastructure. (Well, handling persistence and domain are a bit tricky because the infrastructure layer often saves domain objects directly, so it actually knows about the classes in the domain)
2.	No logic related to one layer’s concern should be placed in another layer. For instance, no domain logic or database queries should be done in the UI.

**Benefits of a Layered Architecture**  


•	Simplicity – the concept is very easy to learn and visible in the project at first grasp.
•	Consistent across different projects – the layers and so the overall code organization is pretty much the same in every layered project.
•	Browsability from a technical perspective – when you want to change something in some/all objects of a given kind, they’re very easy to find and they’re kept all together.  


**Drawbacks of a Layered Architecture**  


•	No built-in scalability – when the project grows too much, you need to find a key to organizing it further by yourself. The principles of Layered Architecture won’t help you.
•	Hidden use cases – you can’t really say what a project is doing by simply looking at the code organization. You need to at least read the class names and, unfortunately, sometimes even the implementation.
