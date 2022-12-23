* [rand](#rand)
* [shuffle](#shuffle)
* [remove](#remove)
* [sortDescending](#sortdescending)
* [sortAscending](#sortascending)

File path: `scripts/config/msu/array.nut`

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

### removeElement
```squirrel
::MSU.Array.removeElement( _array, _item, _ignoreMissing = true );
// _array is an array
// _item can be any data type
// _ignoreMissing is a boolean
```
Removes `_item` from `_array` in place.\
If `_item` does not exist in `_array` then
returns null if `_ignoreMissing` is true
and throws [KeyNotFound](exceptions#keynotfound) exception if `_ignoreMissing` is false.\
If `_item` exists in `_array` then returns the removed item after removing it.\
This is primarily meant to be a convenience function
for the case where you just want to ensure that a certain item is removed
from an array and don't care if the item was already present or not.\
For example:
```squirrel
local idx = myArray.find(myItem);
if (idx != null) myArray.remove(idx);

// Instead of writing the above code, you can write the following

::MSU.Array.remove(myArray, myItem); 
```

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
