This wiki is for the people who want to go even more in depth into the DEVIN command framework and get the most out of what it has to offer.

# Dependency Injection
DEVIN has it's own dependency injection system for the `Commandable` class. This was made to save more time by eliminating constructors that would just contain the plugin and/or [MessageSender](). To inject any of these things create a public field in your class and annotate it with @DevinInject. Example:

```JAVA
