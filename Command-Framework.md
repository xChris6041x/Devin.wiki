Now we get into what makes DEVIN really great, it's powerful command framework. To show you how to use this command framework works, we will build a simple calculator command class where you can add, multiply, and tells you how much health the player who ran the command has. Here is the start of our commands:

```JAVA
public class MathCommands implements Commandable {

}
```

The first thing to notice is that this doesn't implement ```CommandExecutor``` and there are no methods. This is because DEVIN's command framework works similar to Spigot's Event API. You just have a class that implements Commandable and methods inside the class that are annotated so the command framework and register those commands.

Before we get into building the commands now, we should describe how our command are going to be used.

```
/calc add <num1> <num2>
/calc multiple|multi <num1> [num2] (Multiplies by itself if num2 is missing).
/calc player health [player]
```

Now trying to write this code the traditional way would be a lot of error checking and making sure you get the arguments just write so that the sub commands work properly. With DEVIN, this is no longer a hassle. Here is the add command:

```JAVA
public class MathCommands implements Commandable {

    @Command(struct = "calc add", params = { "num1", "num2" })
    public CommandResult add(CommandSender sender, int num1, int num2) {
        int result = num1 + num2;
        return CommandResult.success("Result: " + result);
    }

}
```

This probably looks very foreign, but it makes developing commands a lot easier. The first line is the ```@Command``` annotation. This tells DEVIN that this method is a command. ```struct``` is the only required field. This is how you command will look if you typed it into the console. Or if you're a player it's just ```/calc add```. You can add more and more sub-commands to the ```struct```, you are not limited by one sub-command. The ```params``` is an array of String that tell the users what the names of the parameters are when they do something wrong.

The next thing you should see is that there is no ```String[] args``` variable. That is because DEVIN has already taken care of that for you. It has taken care of the sub-commands and it has taken care of making sure that your arguments are the correct data type. It also sends error messages to the ```CommandSender``` if they typed in something wrong with your ```MessageSender```. Then DEVIN calls your method with the correct data types and now you don't have to deal with the hassle of using the ```args``` variable.

The last new thing with this code is the CommandResult. Instead of telling DEVIN whether your command succeeded or failed, you can tell it that your command succeeded with a message or failed with a message, or tell it to show the usage (you can also add a message to that as well). These messages also use your ```MessageSender```.

Now that we've gone through that, lets add the multiplication command.

```JAVA
public class MathCommands implements Commandable {

    ...

    @Command(struct = "calc multiply", aliases = { "multi" }, params = { "num1", "num2" })
    public CommandResult multi(CommandSender sender, double num1, @OptionalArg({ Double.MIN_VALUE + ""}) double num2) {
        double result;
        if (num2 == Double.MIN_VALUE) {
            result = num1 * num1;
        }
        else {
            result = num1 * num2
        }

        return CommandResult.success("Result: " + result);
    }

}
```

This command introduces two new concepts: aliases and optional arguments. Aliases allows you to give your command multiple ways to execute it. This command can be executed like ```/calc multiply``` or ```/calc multi```. From the example you can see that aliases only change the last part of the structure. 

Optional arguments are parameters that are annotated with @OptionalArg. This annotation can have one value, which is the default value if the arguments is not there. Even though the default value is an array of strings, this is parsed into an object when the command is registered. If you don't give a default value, then it will be ```null```.

Lets add the last command to our command class.

```JAVA
public class MathCommands implements Commandable {

    ...

    @Command(struct = "calc player health", params = { "player " }, perms = { "xyz.query-health" })
    public CommandResult playerHealth(Player p, @OptionalArg Player player) {
        double result;
        if (player == null) {
            result = p.getHealth();
        }
        else {
            result = player.getHealth();
        }

        return CommandResult.success("Result: " + result);
    }

}
```

This command also, like the last ones, shows you a few more features in the command framework. This shows you how to add permissions to a command, make a command player only, and how to get players as arguments. The first part is pretty straight forward. You use the ```perms``` value to add permissions that ```CommandSender```s must have in order to use this command. If they don't have the permissions an error will come up.

Creating player only commands is very simple using DEVIN. When something executes this method, it checks to make sure that the first parameters type is a super class of the ```sender```. If it's not, it can't run the command. In short, this means when you put the first parameter as type ```Player```, only players can run this command. If you made it ```ConsoleCommandSender```, the only the console could run this command.

The last part is also pretty easy. DEVIN automatically comes with a parser that takes an argument, check if that player exists on the server, then give you the ```Player``` so you don't have to check whether the player exists or if they are online. If you type in the name of your player as an argument, the command will receive the ```Player``` object as long as the parameter type is ```Player```.