In the JavaScript context you can create this object from `blaze.onEvent(commandName, function)`

This binding provides access to everything from [here](https://github.com/SquaredHelix/Blaze/blob/main/src/main/java/me/kristoffer/blaze/module/Listener.java)

Suggested use:
```JS
var listener = blaze.onEvent("EntitySpawnEvent", event => {
	event.getEntity().setCustomName("Hello World")
})
```

You can in addition to this also pass an extra parameter if you want to register an event from another plugin like this: 
`blaze.onEvent(commandName, function, prefix)` where prefix is the package prefix that will be used to scan for Event classes from this plugin