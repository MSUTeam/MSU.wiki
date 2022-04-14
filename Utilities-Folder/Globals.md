* [isNull](#isnull)
* [isIn](#isin)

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
