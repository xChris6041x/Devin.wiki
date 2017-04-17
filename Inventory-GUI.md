The Inventory Graphical User Interface (Inventory GUI) is a powerful system that allows developers to create simple user interfaces for their players to interact with instead of having many, many commands. This is just one of the benefits to using the Inventory GUI, and the DEVIN framework takes this idea and makes it come alive with dynamic icons and even a whole dynamic GUI unique to each player.

## Frame
In this tutorial, I will describe how this system works by building each topic on top of each other too build a fully functional UI. The `Frame` is where all the magic happens. It is the object that you as the developer build and deliver to your players. Creating one is very simple:

```JAVA
public class InventoryGUI implements Commandable {

    private Frame frame;

    public InventoryGUI() {
        frame = new Frame("First GUI", 6);
    }

    /*
     * This command allows us to open the GUI using /gui.
     */
    @Command(struct = "gui")
    public CommandResult openGui(Player p) {
        frame.open(p);
        return CommandResult.success();
    }

}
```
We create the `Frame` as an instance variable because we only need to create it once. Even though each player will be using the same frame, they are all unique and will not interfere with one another. The `frame.open(p)` opens the GUI for that player.

## Pages
It is very easy to add pages to your frame. Just simply create a page and pass in the `Frame` as the parent.

```JAVA
public class InventoryGUI implements Commandable {

    @Inject
    private MessageSender msgSender;
    private Frame frame;

    public InventoryGUI() {
        frame = new Frame("First GUI", 6);

        PageContainer page1 = new StaticPageContainer(frame);

        ItemStack btn1Icon = new ItemStack(Material.WOOD);
        Button btn1 = new Button(btn1Icon, 0, (holder, e) -> {
            msgSender.info(holder.getPlayer(), "Hello World!");
            return true;
        });

        page1.addControl(btn1);
    }

    /*
     * This command allows us to open the GUI using /gui.
     */
    @Command(struct = "gui")
    public CommandResult openGui(Player p) {
        frame.open(p);
        return CommandResult.success();
    }

}
```

In this example we injected a `MessageSender` so that we can send messages to the player. The `StaticPageContainer` is a simple page that holds predetermined controls. Next we created an _icon_, which is a `ItemStack` that the player can click on. We then give that icon to a `Button` which when clicked will send "Hello World" to the player who clicked it. You can get the current player by using `holder.getPlayer()` or `e.getWhoClicked()`. Lastly we added the button to the page. You can always add more buttons to the page as long as they don't share a position.

## ItemBuilder
