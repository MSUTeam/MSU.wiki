* [rand](#rand)
* [randKey](#randKey)
* [randValue](#randValue)
* [keys](#keys)
* [values](#values)
* [apply](#apply)
* [filter](#filter)
* [map](#map)

File path: `scripts/config/msu/table.nut`

Functions related to interacting with and manipulating a table.

### rand
```squirrel
::MSU.Table.rand( _table );
// _table is a table
```
Returns a random key/value pair from `_table` as a len 2 array with index 0 being the key and index 1 being the value.


### randKey
```squirrel
::MSU.Table.randKey( _table );
// _table is a table
```
Returns a random key from `_table`. Does not return its value.

### randValue
```squirrel
::MSU.Table.randValue( _table );
// _table is a table
```
Returns a random value from `_table`. Does not return its key.

### keys
```squirrel
::MSU.Table.keys( _table );
// _table is a table
```
Returns an array containing all the keys in `_table`.

### values
```squirrel
::MSU.Table.values( _table );
// _table is a table
```
Returns an array containing all the values in `_table`.

### apply
```squirrel
::MSU.Table.apply( _table, _function );
// _table is a table
// _function is a function with two arguments: _key, _value
// _function must return a new value to replace `_value` for `_key`
```
Iterates over all the keys and values in `_table`, passing them as parameters to `_function`. Stores the return value of `_function` as the new value for `_key` in `_table`. Returns nothing as it modifies `_table` in place.

### filter
```squirrel
::MSU.Table.filter( _table, _function );
// _table is a table
// _function is a function with two arguments: _key, _value
// _function must return a boolean
```
Creates a new table and iterates over all the keys and values in `_table`, passing them as parameters to `_function`. If `_function` returns true, then stores this key/value pair in the new table. Returns the new table.

### map
```squirrel
::MSU.Table.filter( _table, _function );
// _table is a table
// _function is a function with two arguments: _key, _value
// _function must return a length 2 array with index 0 being the new key and index 1 being the new value
```
Creates a new table and iterates over all the keys and values in `_table`, passing them as parameters to `_function`. Uses the return value of `_function` to create a new key/value pair in the new table. Returns the new table.
