In the JavaScript context you can access this as `blaze`

This binding provides access to everything from [here](https://github.com/SquaredHelix/Blaze/blob/main/src/main/java/me/kristoffer/blaze/module/ModuleAPI.java). This binding allows you to set up listeners, commands and more "Quality of Life" API


Suggested use:
```JS
blaze.onEvent("EntitySpawnEvent", event => {
	event.getEntity().setCustomName("Hello World")
})

blaze.onCommand("test", (player, args) => {
	player.sendMessage(args[0])
})
```