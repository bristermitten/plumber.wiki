# Plumber Best Practices
Plumber has something of a learning curve, and it's easy to make mistakes. Here are the best practices for using the framework.

* **Stick to the Single Responsibility Principle**
One of the benefits of Guice is that it makes it easy to split your code into small components (which are often singletons). `DataStore` subclasses only store `Data`. `PlumberCommand` subclasses only handle input from the user and should then give the rest of the work to services. Each class should have one job and one job only. Use dependency injection to call other necessary classes for a task, but try to

* **Avoid Tight Coupling**
Tight coupling is when classes depend on specific other classes. This can make changing the classes difficult and complex. Utilise 