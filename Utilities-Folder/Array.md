* [rand](#rand)
* [shuffle](#shuffle)
* [sortDescending](#sortdescending)
* [sortAscending](#sortascending)

File path: `msu/utilities/array.nut`

Functions related to interacting with and manipulating an array.

### rand
```squirrel
::MSU.Array.rand( _array, _start = 0, _end = null );
// _array is an array
// _start is the start index of the range, inclusive
// _end is the end index of the range, exclusive
```
Returns a random element from `_array`
within the range specified by the optional parameters `_start` and `_end`.\
If `_start` is negative, the range starts at `_array.len() + _start` inclusive.\
If `_end` is null, then the range ends at `_array.len()` exclusive.\
If `_end` is negative, then the range ends at  `_array.len() + _end` exclusive.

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
Sorts the `_array` in descending order in place.
Does not return the array as it is passed by reference.\
If `_member` is not null then it assumes that `_array` contains tables
and will sort them based on the value of `_member`.
If the value of `_member` is a function,
 sorts based on the return value of `_member()`.
 It must therefore be a function with no arguments.

### sortAscending
```squirrel
::MSU.Array.sortAscending( _array, _member = null )
// _array is an array
// _member is a key if _array contains tables
```
Sorts the `_array` in ascending order in place.
Does not return the array as it is passed by reference.\
If `_member` is not null then it assumes that `_array` contains tables
and will sort them based on the value of `_member`.
If the value of `_member` is a function,
sorts based on the return value of `_member()`.
It must therefore be a function with no arguments.
