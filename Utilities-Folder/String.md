* [capitalizeFirst](#capitalizefirst)
* [replace](#replace)
* [isInteger](#isinteger)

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
Returns `true` if `_string` can be losslessly cast to an integer.
This handles leading 0s and other edge cases correctly,
unlike something like `string == string.tointeger().tostring()`.\
Returns `false` otherwise.
