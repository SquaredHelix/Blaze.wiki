In the JavaScript context you can create this object from `blaze.onCommand(commandName, function)`

This binding provides access to everything from [here](https://github.com/SquaredHelix/Blaze/blob/main/src/main/java/me/kristoffer/blaze/module/Command.java)

Suggested use:
```JS
var command = blaze.onCommand("test", (player, args) => {
	player.sendMessage(args[0])
})
```