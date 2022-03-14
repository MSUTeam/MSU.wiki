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

### printStackTrace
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
for their type.
Prints the elements of any arrays or tables up to `_maxDepth`.
If `_advanced` is set to true,
it also prints the memory address of each object passed by reference.

## Math

File path: `msu/utilities/math.nut`

### log2int
```squirrel
::MSU.Math.log2int( _num );
// _num is a float or integer
```
Returns the base 2 logarithm of `_num` floored as an int.

### normalDistDensity
```squirrel
::MSU.Math.normalDistDensity( _x, _mean, _stddev )
// _x, _mean and _stddev are floats or integers
```
Returns the probability density of `_x`
using the Normal Distribution for the provided mean value of `_mean`
and standard deviation `_stdev`.


### normalDist
```squirrel
::MSU.Math.normalDist( _x, _mean, _stdev )
// _x, _mean and _stddev are floats or integers
```
Returns the value of the Normal Distribution for `_x`
for the provided mean value of `_mean` and standard deviation `_stdev`.

## String

File path: `msu/utilities/string.nut`

### capitalizeFirst 
```squirrel
::MSU.String.capitalizeFirst( _string )
// _string is a string
```
Returns `_string` with the first character captilized.

### replace
```squirrel
::MSU.String.replace( _string, _find, _replace )
// _string, _find and _replace are strings
```
Returns `_string` with the first instance of `_find` replaced with `_replace`.

### isInteger
```squirrel
::MSU.String.isInteger( _string )
// _string is a string
```
Returns true if `_string` can be losslessly cast to an integer,
this handles leading 0s and other edge cases corrently
unlike something like `string == string.tointeger().tostring()`.
Returns false otherwise.

## Tile

File path: `msu/utilities/tile.nut`

### canResurrectOnTile
```squirrel
::MSU.Tile.canResurrectOnTile( _tile, _force = false)
// _tile is a Battle Brother tile table
// _force is a boolean
```
Returns false if there is no corpse on the tile.
If there is a corpse on the tile,
then it returns true if that corpse can resurrect or if `_false` is set to true.
This function can be hooked by mods to add additional functionality.


## Type Checkers

File path: `msu/utilities/type_checkers.nut`

### requireXYZ
```squirrel
::MSU.requireXYZ( ... )
// ... is any number of any variable
```
Does nothing if all passed arguments are of type XYZ,
throws a `::MSU.Exception.InvalidType` if they are not.

### Current list
```squirrel
::MSU.requireString( ... )      // string
::MSU.requireInt( ... )         // integer
::MSU.requireArray( ... )       // array
::MSU.requireFloat( ... )       // float
::MSU.requireBool( ... )        // boolean
::MSU.requireTable( ... )       // table
::MSU.requireInstance( ... )    // instance
::MSU.requireFunction( ... )    // function

::MSU.requireType( _type, ... ) // _type
```

### requireOneOfType
```squirrel
::MSU.requireOneOfType( _typeArray, ... )
// _typeArray is an array
// ... is any number of any variable
```
Does nothing if all variables passed in `...`
are any one of the types in `_typeArray`.
Throws `::MSU.Exception.InvalidType` if they are not.

## Miscellaneous

File path: `msu/utilities/misc.nut`

### isNull
```squirrel
::MSU.isNull( _object )
// _obj is any data type
```
Return true if `_object` is null or a weakref to a null object.
Returns false otherwise.
