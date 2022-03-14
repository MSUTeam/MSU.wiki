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