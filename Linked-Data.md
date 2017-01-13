Linking Data in DEVIN is another powerful way to do something big with very little code. You can give players nick names or personal spawns with just a few lines of code.

# Getting Started
## Features
- Link data to specific Players
- Link data to specific Worlds
- Save and Load the data from a YML file.

# Linking Data to a Player
The `PlayerData` class is the most commonly used class for linking data to a player. Lets see how we do this:

```JAVA
Player p = Bukkit.getPlayers()[0]; // This is a random player we want to link data to.

PlayerData playerData = new PlayerData();
playerData.set(p, "nickname", "GUY");
```

This gave the player `p` some data with a key of `nickname` and the value of `GUY`. Now that data is available for that player in memory. If you wanted another player to have a nickname as well, you can use the same key and won't conflict.

```JAVA
Player p2 = Bukkit.getPlayers()[1]; // This is a random player we want to link data to.
playerData.set(p2, "nickname", "GIRL");
```

This is all well and good, but now you need to get that information back and do something with it. Lets change their display name to their nick name using the `PlayerData`.

```JAVA
p.setDisplayName(playerData.get(p, "nickname"));
p2.setDisplayName(playerData.get(p2, "nickname"));
```

Now we have a working system that allows us to store nicknames and then change their display names based on that data, now we want to save the data to a file so it can be loaded later.

```JAVA
File dataFile = new File(getDataFolder(), "player-data.yml");
playerData.save(dataFile);
```

First we build the file that we want, then we just simply call the save method on the player data. If we want to load the data it is a similar process.

```JAVA
File dataFile = new File(getDataFolder(), "player-data.yml");
playerData.load(dataFile);
```

This will clear all the existing data from the PlayerData instance and populate it with the data from the file.
