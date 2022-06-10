* [serialize](#serialize)
* [deserialize](#deserialize)
* [getActiveState](#getActiveState)
* [getState](#getState)
* [Timer](#timer)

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

### getActiveState
```squirrel
::MSU.Utils.getActiveState()
```
Returns a weakref to the currently active state: `main_menu_state`, `tactical_state`, 'world_state'

### hasState( _id )
```squirrel
::MSU.Utils.hasState(_id)
// _id is the filename of the state: `main_menu_state`, `tactical_state`, 'world_state'
```
Returns true if the state is in the MSU table and is not null. Otherwise, returns false.
States get destroyed when switched (mostly), so when going to world_state, main_menu_state ceases to exist.

### getState( _id )
```squirrel
::MSU.Utils.getState(_id)
// _id is the filename of the state: `main_menu_state`, `tactical_state`, 'world_state'
```
Returns a weakref to the state if it exists. Beware: states are dynamically created and destroyed by the game. If the state does not currently exists, returns null.

## Timer
A simple timer to benchmark code
```squirrel
::MSU.Utils.Timer(_id)
```
Starts a timer. 
Also returns the timer class instance, although you don't need to keep it at hand.
```squirrel
::MSU.Utils.Timer(_id).get(_msg = "");
```
Gets the currently elapsed time of the timer with _id.
Prints to log.
Optionally prints a message.
```squirrel
::MSU.Utils.Timer(_id).stop(_msg = "");
```
Stops and deletes the timer, optionally printing a message.
An equal functionality with the same syntax (except ::, so just MSU.Timer()) exists for JS.