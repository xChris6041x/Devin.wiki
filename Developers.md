# How to Develop with DEVIN
## MessageSender
The `MessageSender` is an object that you create that allows you to tell DEVIN about any info headers and error headers you have for your messages. Here is how you create one:

```JAVA
// [INFO] is the info header and [ERROR] is the error header.
MessageSender msgSender = new MessageSender("[INFO] ", ChatColor.RED + "[ERROR] ");
```

Now that you have a `MessageSender` handy, you can now use it to send messages to players (or any `CommandSender`), the console, or give it to another part of the API for it to use your headers.

```JAVA
// Sends message to player without any headers.
msgSender.verbose(player, "Hello Player!")

// Sends a message to sender with the info header.
msgSender.info(sender, "This is important information.")

// Sends a message to sender with the error header.
msgSender.error(sender, "Critical Error!")


// Sends message to the console without any headers.
msgSender.verbose("Hello Player!")

// Sends a message to the console with the info header.
msgSender.info("This is important information.")

// Sends a message to the console with the error header.
msgSender.error("Critical Error!")
```