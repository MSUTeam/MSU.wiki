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
### rand
```squirrel
::MSU.Array.rand( _array, _start = 0, _end = null );
// _array is an array
// _start is the start index of the range, inclusive
// _end is the end index of the range, exclusive
```
Returns a random element from `_array` within the range specified by the optional parameters `_start` and `_end`. If `_start` is negative, then the range starts at `_array.len() + _start` inclusive. If `_end` is null, then the range ends at `_array.len()` exclusive. If `_end` is negative then the range ends at  `_array.len() + _end` exclusive.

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
// _member is a key if _array contains tables
```
Sorts the `_array` in descending order in place. Does not return the array as it is passed by reference. If `_member` is not null then it assumes that `_array` contains tables and will sort them based on the value of `_member`. If the value of `_member` is a function then sorts based on the return value of `_member()`, therefore, it must be a function with no arguments.

### sortAscending
```squirrel
::MSU.Array.sortAscending( _array, _member = null )
// _array is an array
// _member is a key if _array contains tables
```
Sorts the `_array` in ascending order in place. Does not return the array as it is passed by reference. If `_member` is not null then it assumes that `_array` contains tables and will sort them based on the value of `_member`. If the value of `_member` is a function then sorts based on the return value of `_member()`, therefore, it must be a function with no arguments.

## Exceptions
File path: `msu/utilities/exceptions.nut`

MSU defines some exceptions to be thrown when appropriate,
these are used widely within the MSU codebase
to make it easier to debug issues in implementations.

These are all functions in the table `::MSU.Exception` and accept a single argument which is then converted to a string via `.tostring()` and printed in the exception's text.

### `KeyNotFound( _key )`
Thrown when attempting to access a value of a table/instance
when the key doesn't exist.

### `NotConnected( _screen = "" )`
Thrown by a `ui_screen` if attempting to interact with a JSHandle
that hasn't been initialized yet.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### `AlreadyInState( _screen = "" )`
Thrown by a `ui_screen` if attempting to show a screen that is already shown
or hide a screen that is already hidden.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### `InvalidValue( _string = "" )`
Thrown when the type of a passed argument is correct but its value is unacceptable.

### `InvalidType( _string = "" )`
Thrown when the type of a passed argument doesn't match
the type expected by the function.

### `DuplicateKey( _key )`
Thrown when trying to add a value to a table at a key
that already has a value assigned to it,
and the table is designed to rely on a single assignment to a key.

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
Returns `_string` with the first character capitalized.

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
// ... is any number of any variable type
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

### requireOneFromTypes
```squirrel
::MSU.requireOneFromTypes( _typeArray, ... )
// _typeArray is an array
// ... is any number of any variable type
```
Does nothing if all variables passed in `...`
are any one of the types in `_typeArray`.
Throws `::MSU.Exception.InvalidType` if they are not.

### requireAnyTypeExcept
```squirrel
::MSU.requireAnyTypeExcept( _typeArray, ... )
// _typeArray is an array,
// ... is any number of any variable type
```
Does nothing if all variables passed in `...`
are not any of the types in `_typeArray`.\
Throws `::MSU.Exception.InvalidType` if they are.

## Miscellaneous

File path: `msu/utilities/misc.nut`

### isNull
```squirrel
::MSU.isNull( _object )
// _obj is any data type
```
Return true if `_object` is null or an instance of the Battle Brothers `WeakTableRef` class whose table is null.
Returns false otherwise.

### isIn
```squirrel
::MSU.isIn( _key, _object, _chain = false )
// _key is any variable, but most likely a string
// _object is a table, array, or class instance (especially an instance of WeakTableRef)
// _chain is a Boolean
```
Returns true if `_key` is contained in `_object`. If `_chain` is true and `_object` is a table (or BB class e.g. `player`) it will look up the chain of inheritance and return if `_key` is contained in any parent. For instances of `WeakTableRef` it looks inside the table the instance stores a reference to. For arrays it returns `array.find(_key) != null`. Other than the extension to arrays, the behavior is otherwise identical to the squirrel `in` keyword.

The primary use case of this function is when it is unknown whether an object is a BB class table or an instance of `WeakTableRef`. For example:
```squirrel
// if `_targetEntity` is an instance of `WeakTableRef` 
// containing a reference to a BB "player" class
::logInfo("getLevel" in _targetEntity) // prints false
::logInfo("Level" in _targetEntity.m) // prints false
::logInfo("Faces" in _targetEntity.m) // prints false

::logInfo(::MSU.isIn("getLevel", _targetEntity)) // prints true
::logInfo(::MSU.isIn("Level", _targetEntity.m)) // prints true
::logInfo(::MSU.isIn("Faces", _targetEntity.m)) // prints false
::logInfo(::MSU.isIn("Faces", _targetEntity.m, true)) // prints true because "Faces" exists in human.nut which player.nut inherits from
```

## Utils
File path: `msu/utilities/utils.nut`
### serialize
```squirrel
::MSU.Utils.serialize( _object, _out )
// _object is a table or array
// _out is the C++ object passed to squirrel onSerialize functions
```
Easily serializes `_object` saving all of its data in the Battle Brothers save.

### deserialize
```squirrel
::MSU.Utils.deserialize( _in )
// _in is the C++ object passed to squirrel onDeserialize functions
```
Deserializes a table or array [serialized](#serialize) using `::MSU.Utils.serialize`.
