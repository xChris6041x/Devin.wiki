The most powerful aspect of DEVIN is its unique command framework. Since there is a lot to cover about how this command framework works, each concept will be explained in depth about what it does and how plugins can take advantage of it.

# Getting Started
This section is just a basic overview about how the DEVIN command framework differs from the Spigot command framework. Lets first go over the features of DEVIN's command framework.

## Features
- Uses methods instead of classes to call commands. This allows multiple commands in the same class.
- Commands automatically register with the server without `plugin.yml`.
- Uses annotations to store metadata. This allows DEVIN to do most of the tedious and cumbersome code for you.
- Intuitive command and sub-command setup to give focus on what the command does rather than how it is structured.
- Generates a usage based on the structure of the metadata and method header.
- Add aliases to a command with just a simple string array.
- Checks for optional arguments, and if not present, assign them with defaults or null.
- Automatically [stringify](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#stringify) the original argument array.
- Automatic string to data conversion with validation and messages that use the `MessageSender`.
- Intuitively limits who can call the command depending on the `CommandSender` data type. This removes the need to check and cast to a `Player` or `ConsoleCommandSender`.
- Limit who can use the command with permissions.
- Commands return a `CommandResult` which can hold error messages, success messages, or tell DEVIN to show the usage string.

I know that this is a lot of features to cover in code and to explain in detail, but the time you will save using DEVIN's command framework will be worth it

# Creating a Command