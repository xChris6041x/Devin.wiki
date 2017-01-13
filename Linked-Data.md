Linking Data in DEVIN is another powerful way to do something big with very little code. You can give players nick names or personal spawns with just a few lines of code.

# Getting Started
## Features
- Link data to specific Players
- Link data to specific Worlds
- Save and Load the data from a YML file.

# Linking Data to a Player
The `PlayerData` class is the most commonly used class for linking data to a player.

## Setting Data
The data that is linked to the player is a series of key and value pairs. You can have multiple players with the same key, but each key that player is linked to must be unique. So to set the data you need the player, a key that is what your value represents and the value itself. The value does not have to be a String, it can be any object.

```JAVA
Player p = Bukkit.getPlayers()[0]; // This is a random player we want to link data to.

PlayerData playerData = new PlayerData();
playerData.set(p, "nickname", "GUY");
```

## Getting Data
```JAVA
p.setDisplayName(playerData.get(p, "nickname"));
p2.setDisplayName(playerData.get(p2, "nickname"));
```

## Saving Data
```JAVA
File dataFile = new File(getDataFolder(), "player-data.yml");
playerData.save(dataFile);
```

## Loading Data
```JAVA
File dataFile = new File(getDataFolder(), "player-data.yml");
playerData.load(dataFile);
```