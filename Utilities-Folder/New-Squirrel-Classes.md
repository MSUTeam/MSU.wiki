* [Ordered Map](#ordered-map)
* [Weighted Container](#weighted-container)

## <a name="ordered-map">Ordered Map 🟢</a>
File Path: `/msu/classes/ordered_map.nut`

An ordered map is a wrapper class for a squirrel table and array
that effectively functions like a squirrel table
with element order preserved.
It can be interacted with just like a normal table
except for the functions listed below.

### Constructor
```squirrel
local orderedMap = ::MSU.Class.OrderedMap();
```
Creates a new empty Ordered Map

### Sorting
```squirrel
<OrderedMap>.sort(function( _key1, _value1, _key2, _value2 ) {
    // return 1 if (_key1, _value1) should be ordered before (_key2, _value2)
    // return 0 if they are equal
    // return -1 if (_key2, _value2) should be ordered before (_key1, _value1)
});
```
Unlike for an array, `OrderedMap.sort` accepts a function
which should should accept 4 arguments.
The keys and values are the keys and values for the table.

### In/Contains
```squirrel
<OrderedMap>.contains( _value );
// Returns a bool
```
When using `in` on an Ordered Map,
squirrel checks if the value is contains in the class instance.
Since there is no way to overwrite this behavior,
`contains` has to be used to check if the OrderedMap contains a value.

### Shuffle
```squirrel
<OrderedMap>.shuffle();
```
Since `::MSU.Array.shuffle()` does not work on an OrderedMap,
this function randomly shuffles the Ordered Map.

### Reverse
```squirrel
<OrderedMap>.reverse();
```
Works just like `<Array>.reverse()` and reverses the order of its elements.

### Apply
```squirrel
<OrderedMap>.apply( _function )
// function is a function with _key, _val, _idx parameters
// _key is a key in the OrderedMap
// _val is a value in the OrderedMap corresponding to _key
// idx is an int
```
Works just like `<Array>.apply(_function)`
except for the different function parameters.
Iterates over all the elements in the Ordered Map,
calling `_function` on them and passing:\
`_key`: the current key being iterated over\
`_value`: the current value being iterated over\
`_idx`: the internal position of being iterated over

### Filter
```squirrel
<OrderedMap>.filter( _function )
// _function is a function with _key, _val parameters
```
TODO

### Map
```squirrel
<OrderedMap>.map( _function )
// _function is a function with _key, _val, _idx parameters
// _key is a key in the OrderedMap
// _val is a value in the OrderedMap corresponding to _key
// idx is an int
```
Works just like `<Array>.map(_function)`
except for the different function parameters.
Iterates over all the elements in the Ordered Map,
calling `_function` on them and adding them to a new Ordered Map.
Then returns the new Ordered Map.\
`_key`: the current key being iterated over\
`_value`: the current value being iterated over\
`_idx`: the internal position of being iterated over

### values
```squirrel
<OrderedMap>.values()
```
Returns an array of the values in the Ordered Map.

### keys
```squirrel
<OrderedMap>.keys()
```
Returns an array of the keys in the Ordered Map.

### onSerialize
```squirrel
<OrderedMap>.onSerialize( _out )
// _out is the C++ object passed to squirrel onSerialize functions
```
Serializes the Ordered Map.

### onDeserialize
```squirrel
<OrderedMap>.onDeserialize( _in )
// _in is the C++ object passed to squirrel onDeserialize functions
```
Deserializes the Ordered Map.

### Example
```squirrel
local orderedMap = ::MSU.Class.OrderedMap();
orderedMap.key1 <- 30;
orderedMap["key2"] <- 20;

foreach(key, value in orderedMap)
{
    this.logInfo(key + " | " + value);
}
// This would print out:
// "key1 | 30"
// "key2 | 20"

orderedMap.sort(function( _k, _v, _k1, _v1 )
{
    return _v <=> _v1;
});
// We sort according to the values in the table

foreach(key, value in orderedMap)
{
    this.logInfo(key + " | " + value);
}
// This would print out:
// "key2 | 20"
// "key1 | 30"

```

## <a name="weighted-container">Weighted Container 🟢</a>
File Path: `msu/classes/weighted_container.nut`

A weighted container is an easy way
to store an array of values with assigned weights,
and then randomly select a value from the container.

### Constructor
```squirrel
local weightedContainer = ::MSU.Class.WeightedContainer( _array = null );
// _array is an array
```
If `_array` is `null`, the WeightedContainer initializes empty,
if it isn't, after initilization the WeightedContainer calls
`this.extend(_array)`.

### Extend
```squirrel
weightedContainer.extend( _array );
// _array is an array
```
Calls `this.push(element)` on each element in the array.

### Push
```squirrel
weightedContainer.push( _item )
// _item can be any non-array data type or a length 2 array in the form [int, data]
// where int is an integer and data can be any type
```
Pushes a new item to the container.
If the item is a non-array data type, it gets assigned a weight of 1.
If the item is a length 2 array, the first element is the weight
and the second is the object to store;

### Roll
```squirrel
weightedContainer.roll();
```
returns a random (biased by weight) element from the array.

```squirrel
weightedContainer.rollChance( _percentageInt );
// _percantageInt is an integer;
```
returns `weightedContainer.roll()` if a random number between 1 and 100
is greater than `_percentageInt`, otherwise returns null.

### Other Features

* Can be iterated over with a `foreach`.
* Can be indexed like an array to get a value.
* Has a `len()` method.
* Has `onSerialize` and `onDeserialize` functions for easy save/load.

### Example
```squirrel
local weightedContainer = ::MSU.Class.WeightedContainer([
    "String Weight1",
    [4, "String Weight4"],
    [10, "String Weight10"],
    2 // Integer weight 1
]);

weightedContainer.push("New String Weight1");

weightedContainer.extend([
    [3, 4], // Integer weight 3
    [10, {}] // Table weight 10
]);

local randomValue = weightedContainer.roll();

local maybeRandomValue = weightedContainer.rollChance(50);
// has a 50% chance to be null
```
