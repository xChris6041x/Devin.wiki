The most powerful aspect of DEVIN is its unique command framework. Since there is a lot to cover about how this command framework works, each concept will be explained in depth about what it does and how plugins can take advantage of it.

# Getting Started
This section is just a basic overview about how the DEVIN command framework differs from the Spigot command framework. Lets first go over the features of DEVIN's command framework.

## Features
- Commands registered per method, instead of per class.
- Registers commands with the server without `plugin.yml`.
- Uses annotations to store metadata about the command.
- Intuitive command and sub-command setup.
- Generates a usage string based on the metadata and method header.
- Supports aliases on commands and sub-commands.
- Supports optional arguments with and without defaults.
- Automatically [stringify](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#stringify) the original argument array.
- Parses string to data automatically with validation.
- Intuitively limits who can call the command depending on the `CommandSender` data type.
- Limit who can use the command with permissions.
- Commands return a `CommandResult` instead of `boolean` for more control.

I know that this is a lot of features to cover in code and to explain in detail, but the time you will save using DEVIN's command framework will be worth it

# Creating a Command