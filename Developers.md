# How to Develop with DEVIN
## MessageSender
The MessageSender is an object that you create that allows you to tell DEVIN (and you can use it too!) about any info headers and error headers you have for your messages. Here is how you create one:

    '''java
    MessageSender msgSender = new MessageSender("[INFO] ", ChatColor.RED + "[ERROR] ");
    '''