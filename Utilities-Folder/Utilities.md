* [Array](#array)
* [Exceptions](#exceptions)
* [Logging](#logging)
* [Math](#math)
* [String](#string)
* [Tile](#tile)
* [Type Checkers](#type-checkers)
* [Miscellaneous](#miscellaneous)

## Array
File path: `msu/utilities/array.nut`
### getRandom
```squirrel
::MSU.Array.getRandom( _array, _start = 0, _end = null );
// _array is an array
// _start and _end are integers
```
TODO
Needs a rewrite by Midas cuz he wrote this beauty

### shuffle
```squirrel
::MSU.Array.shuffle( _array );
// _array is an array
```
Efficiently shuffles the `_array` in place.
Does not return the array as it is passed by reference.

### sortDescending
```squirrel
::MSU.Array.sortDescending( _array, _member = null)
// _array is an array
```
TODO
Could we distinguish between functions and member properties for member?

### sortAscending
```squirrel
::MSU.Array.sortAscending( _array, _member)
// _array is an array
```
TODO
As above

## Exceptions
File path: `msu/utilities/exceptions.nut`

MSU defines some exceptions to be thrown when appropriate,
these are used widely within the MSU codebase
to make it easier to debug issues in implementations.

These are all keys in the table `::MSU.Exception.` TODO, change the codebase
to make this true.

### `KeyNotFound`
Thrown when attempting to access a value of a table/instance
when the key doesn't exist.

### `NotConnected`
Thrown by a `ui_screen` if attempting to interact with a JSHandle
that hasn't been initialized yet.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### `AlreadyInState`
Thrown by a `ui_screen` if attempting to show a screen that is already shown
or hide a screen that is already hidden.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### `InvalidType`
Thrown when the type of a passed argument doesn't match
the type expected by the function.

### `NotSemanticVersion`
Thrown when the string version passed when creating a mod
doesn't adhere to [Semantic Versioning guidelines](https://www.semver.org).

### `DuplicateKey`
Thrown when trying to add a value to a table at a key
that already has a value assigned to it,
and the table is designed to rely on a single assignment to a key.

### `ModNotRegistered`
TODO
Not sure if we're gonna need this so

## Logging
File path: `msu/utilities/log.nut`

### PrintStackTrace
```squirrel
::MSU.Log.printStackTrace( _maxDepth = 0, _maxLen = 10, _advanced = false )
// _maxDepth and _maxLen are integers
// _advanced is a boolean
```
Prints the entire stack trace at the point where it is called,
including a list of all variables.
Also prints the elements of any arrays or tables
up to `_maxDepth` and `_maxLen`.
If `_advanced` is set to true,
it also prints the memory address of each object passed by reference.

### printData
```squirrel
::MSU.Log.printData( _data, _maxDepth = 1, _advanced = false )
// _data is any data type
// _maxDepth is an integer
// _advanced is a boolean
```
Prints `_data` so that if it is an array or table,
any elements inside of it will also be displayed as appropriate
for that data type.
Prints the elements of any arrays or tables up to `_maxDepth`.
If `_advanced` is set to true,
it also prints the memory address of each object passed by reference.

======================================OLD======================================

# Utilities 🟢
## Logging 🔴
- `this.MSU.Log.printStackTrace( _maxDepth = 0, _maxLen = 10, _advanced = false )`

Prints the entire stack trace at the point where it is called, including a list of all variables. Also prints the elements of any arrays or tables up to `_maxDepth` and `_maxLen`. If `_advanced` is set to true, it also prints the memory address of each object.

- `this.MSU.Log.setDebugLog( _enabled = false, _name = "default")`

Enables or Disables the debug logging system for the mod id `_name`.

- `::printLog( _arg = "No argument for debug log", _name = "default")`

Is a substitute for `this.logInfo`. Prints the log as `_arg` if DebugLog is enabled for the mod id `_name`.

- `::printWarning( _arg = "No argument for debug log", _name = "default")`

Is a substitute for `this.logWarning`. Prints the warning as `_arg` if DebugLog is enabled for the mod id `_name`.

- `::printError( _arg = "No argument for debug log", _name = "default")`

Is a substitute for `this.logError`. Prints the error as `_arg` if DebugLog is enabled for the mod id `_name`.

## Tile
`this.MSU.Tile.canResurrectOnTile( _tile, _force = false )`

`_tile` is a Battle Brothers tile instance.

Returns false if there is no corpse on the tile. If there is a corpse on the tile, then it returns true if that corpse can resurrect or if `_false` is set to true. This function can be hooked by mods to add additional functionality.

## Math
`this.MSU.log2int( _num )`

`_num` is an integer.

Returns the base 2 logarithm of `_num` floored as an int.

`this.MSU.normalDist( _x, _mean, _stdev )`

All three arguments can be any numbers, integer or float.

Returns the value of the Normal Distribution for `_x` for the provided mean value of `_mean` and standard deviation `_stdev`.

`this.MSU.normalDistDensity( _x, _mean, _stdev )`

All three arguments can be any numbers, integer or float.

Returns the probability density of `_x` using the Normal Distribution for the provided mean value of `_mean` and standard deviation `_stdev`.

## String
`this.MSU.String.capitalizeFirst( _string )`

Returns the passed string `_string` with its first letter having been capitalized.

`this.MSU.String.replace( _string, _find, _replace )`

Finds the string `_find` in the string `_string` and replaces it with the string `_replace`. Then returns the result.

## Array
`this.MSU.Array.getRandom( _array, _start = 0, _end = 0 )`

Returns a random element from `_array` between `_start` and `_end` indices. If `_end` is 0 then `_end` is the last index of the array.

`this.MSU.Array.shuffle( _array )`

Shuffles the elements of `_array` in place. Does not return anything as arrays are passed as reference in Squirrel.