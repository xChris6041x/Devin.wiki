Now we get into what makes DEVIN really great, it's powerful command framework. To show you how to use this command framework works, I will build a simple calculator command class where you can add, multiply, and divide numbers and have a command to give back how much health the player who ran the command has. A few things you need to know first before jumping into some code. The first thing you need to know is that DEVIN's commands are method based. This means that you can have multiple commands in a single class unlike Spigot's which is class based. The second thing is you need to put all your methods into a class that implements ```Commandable```. Here is the start of our class:

```JAVA
public class MathCommands implements Commandable {

}
```