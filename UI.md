* [Screens](#screens)
* [Utilities](#utilities)
* [Mod Settings](#mod-settings)
* [Keybinds](#keybinds)

## Screens
MSU adds features to drastically reduce the time and effort required to make new UI screens.

### registerConnection
```squirrel
::MSU.UI.registerConnection(_screen);
// _screen must be the squirrel UI screen
```
This registers a screen to be connected. This will call .connect() on the screen,\
which should connect the 'JSHandle' to the corresponding JS screen.

### addOnConnectCallback(_function)
```squirrel
::MSU.UI.addOnConnectCallback(_function);
// _screen must be a function
```
This registers a function to be executed on connection. Beware that the function will be called with a simple .call()\
so you will need to `bindenv` if you require any local variables.

### Example
```
// create a new screen and set it in our mod table.
::MyMod.Screen <- this.new("scripts/ui/screens/script_fight_screen");
// register the screen to be connected.
::MSU.UI.registerConnection(::MyMod.Screen);
// register the screen to show as soon as it's connected. bindenv the screen itself.
::MSU.UI.addOnConnectCallback(::MyMod.Screen.show.bindenv(::MyMod.Screen));
// add a keybind to the mod to call the show toggle function of the screen.
::MyMod.Mod.Keybinds.addSQKeybind("toggleScriptFightScreen", "ctrl+p", ::MSU.Key.State.All, ::MyMod.Screen.toggle.bindenv(::MyMod.Screen));
```

## Utilities
MSU adds some useful debugging functions
to the JavaScript section of the codebase

### printData
```js
MSU.printData( _data, _depth = 1, _maxLen = 0 )
// _object is any data type
// _maxDepth and _maxLen are integers
```
`_maxLen` defaults to the length of `_data` if it is an array or object.\
Prints `_data` so that if it is an array or table,
any elements inside of it will also be displayed as appropriate
for their type.\
Calls itself recursively on the elements of any arrays or objects
up to `_maxDepth`.\
Only prints array and object elements if the length of the array or object is `_maxLen`.

### capitalizeFirst
```js
MSU.capitalizeFirst( _string )
// _string is a string
```
Returns `_string` with the first character capitalized.

## Mod Settings
The Mod Settings system has [helper functions](mod-settings#javascriptui-functions)
to allow the modder to easily manipulate the system from the JS side.

## Keybinds
The Keybinds system's [JavaScript Keybind](keybinds#javascript-keybind)
requires using the functions described to interact with JavaScript.
