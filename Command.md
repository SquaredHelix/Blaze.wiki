In the JavaScript context you can create this object from `blaze.onCommand(commandName, function)`

This binding provides access to everything from [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Server.html). This is a binding to Bukkit.getServer()

Suggested use:
```JS
var command = blaze.onCommand("test", (player, args) => {
	player.sendMessage(args[0])
})
```