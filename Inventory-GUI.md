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