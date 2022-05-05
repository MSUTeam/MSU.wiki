* [serialize](#serialize)
* [deserialize](#deserialize)

File path: `scripts/config/msu/utils.nut`
### serialize
```squirrel
::MSU.Utils.serialize( _object, _out )
// _object is a table or array
// _out is the C++ object passed to squirrel onSerialize functions
```
Easily serializes `_object` saving all of its data in the Battle Brothers save. 
Will recursively serialize objects within a data structure such as a table.

### deserialize
```squirrel
::MSU.Utils.deserialize( _in )
// _in is the C++ object passed to squirrel onDeserialize functions
```
Deserializes a table or array [serialized](#serialize) using `::MSU.Utils.serialize`.
