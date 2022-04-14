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
`_idx`: the internal position of the `_key` being iterated over

### Filter
```squirrel
<OrderedMap>.filter( _function )
// _function is a function with _key, _val, _idx parameters
```
Works just like `<Array>.filter(_function)`
except for the different function parameters.
Iterates over all the elements in the Ordered Map,
and adding them to a new Ordered Map if `_function` returns `true`.
Then returns the new Ordered Map.\
`_key`: the current key being iterated over\
`_value`: the current value being iterated over\
`_idx`: the internal position of the `_key` being iterated over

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
`_idx`: the internal position of the `_key` being iterated over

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

A Weighted Container is an easy way
to store an array of values with assigned weights,
and then randomly select a value from the container.

### Constructor
```squirrel
local weightedContainer = ::MSU.Class.WeightedContainer( _array = null );
// _array is an array
```
If `_array` is `null`, the WeightedContainer initializes empty,
if it isn't, after initilization the WeightedContainer calls
`this.addArray(_array)`.

### Forced Elements
Forced elements are elements that have equally infinite weight.
If any forced element is present, no non-forced elements can be rolled.
Forced elements do not have relative weights.
Any elements with negative weights are considered forced.

### Excluded Elements
Excluded elements are those passed as an array for a function
to be completely excluded from the list of elements it considers.
Their weight is effectively set to 0 for the lifetime of the function.

### Add Array
```squirrel
<WeightedContainer>.addArray( _array );
// _array is an array of length 2 arrays
```
Calls `this.add(element[1], element[0])` on each element in the array.

### Add
```squirrel
<WeightedContainer>.add( _item, _weight = 1 )
// _item can be any data type
// _weight is an integer or float
```
If `_item` is an element of the Weighted Container,
increases its weight by `_weight`.
Adds `_item` to the container with weight `_weight` otherwise. A negative weight makes an element [forced](#forced-elements)

### Contains
```squirrel
<WeightedContainer>.contains( _item )
// _item can be any data type
```
Returns `true` if `_item` is an element of the Weighted Container.\
Returns `false` otherwise.

### Remove
```squirrel
<WeightedContainer>.remove( _item )
// _item can be any data type
```
Removes `_item` from the Weighted Container

### Get Probability
```squirrel
<WeightedContainer>.getProbability( _item, _exclude = null )
// _item is an element of the Weighted Container
// _exclude is an array
```
Returns the float probability of rolling `_item` when calling `roll()`.\
`_exclude` is an array of elements of the Weighted Container that should be [excluded](#excluded-elements) from a roll.\
Throws `::MSU.Exception.KeyNotFound` if `_item` doesn't exist
in the Weighted Container.

### Get Weight
```squirrel
<WeightedContainer>.getWeight( _item )
// _item is an elemnt of the Weighted Container
```
Returns the weight of `_item` in the container.\
Throws `::MSU.Exception.KeyNotFound` if `_item` doesn't exist
in the Weighted Container.

### Set Weight
```squirrel
<WeightedContainer>.setWeight( _item, _weight )
// _item is an element of the Weighted Container
// _weight is an integer or float
```
Sets the weight of `_item` to `_weight`.\
Throws `::MSU.Exception.KeyNotFound` if `_item` doesn't exist
in the Weighted Container.

### Apply
```squirrel
<WeightedContainer>.apply( _function )
// _function is a function with _item, _weight parameters
// _item is an element of the Weighte Container
// _weight is its corresponding weight
```
Iterates over all elements in the Weighted Container
and calls `_function` on them.

### Map
```squirrel
<WeightedContainer>.map( _function )
// _function is a function with _item, _weight parameters
// _item is an element of the Weighte Container
// _weight is its corresponding weight
```
Iterates over all elements in the Weighted Container
and adds them to a new Weighted Container after calling `_function` on them.

### Filter
```squirrel
<WeightedContainer>.filter( _function )
// _function is a function with _item, _weight parameters
// _item is an element of the Weighte Container
// _weight is its corresponding weight
```
Iterates over all elements in the Weighted Container
and adds them to a new Weighted Container if `_function` returns `true`.

### Clear
```squirrel
<WeightedContainer>.clear()
```
Clears the Weighted Container

### Max
```squirrel
<WeightedContainer>.max()
```
Returns the item with the highest weight,
excluding [forced](#forced-elements) items.

### Rand
```squirrel
<WeightedContainer>.rand()
```
Returns a completely random (ignoring weight) element from the array.

### Roll
```squirrel
<WeightedContainer>.roll( _exclude = null );
// _exclude is an array
```
Returns a random (biased by weight) element from the array,
with `_exclude` containing [excluded items](#excluded-elements)
and [forced items](#forced-elements) being taken into account.

### Rollchance
```squirrel
<WeightedContainer>.rollChance( _chance, _exclude = null );
// _chance is an integer
// _exclude is an array
```
returns `<WeightedContainer>.roll(_exclude)` if a random number between 1 and 100
is greater than `_chance`, otherwise returns null.

### Other Features

* Can be iterated over with a `foreach`.
* Can be cloned.
* Can be indexed like a table to get a value.
* Has a `len()` method.
* Has `onSerialize` and `onDeserialize` functions for easy save/load. TODO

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
