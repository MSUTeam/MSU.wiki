* [Description](#description)
* [Checking Savegame Version of Mod](#checking-savegame-version-of-mod)
* [Flag Serialization](#flag-serialization)
	* [flagSerialize](#flagserialize)
	* [flagDeserialize](#flagdeserialize)
* [Example](#example)

## Description

The serialization system allows modders to write mods in a safer way compared to working directly with vanilla serialization. With flag serialization it's now much easier to both save data so that it can be loaded with a save, while also making your mod safely removable from that save without causing any issues.

## Checking Savegame Version of Mod
```squirrel
<Mod>.Serialization.isSavedVersionAtLeast( _version, _metaData )
// _version is a string
// _metadata is a table
```
`_version` is the semantic version we are checking if our mod was on in the savegame.\
`_metadata` is the metadata returned by calling `_in.getMetaData()`
on the `_in` argument passed to the `onDeserialize` function.

This function returns true if the loaded savegame had at least `_version`
of our mod when it was saved.

## Flag Serialization

Flag serialization allows you to easily store any object of your choosing inside of flags so it can be serialized, and then retrieve it during deserialization back into a flag format.\
*Note: these flags will be cleared after any world_state serialize/deserialize call, so you shouldn't use them to permanently store an object to retrieve at any time.*

### flagSerialize
```squirrel
<Mod>.Serialization.flagSerialize( _id, _object, _flags = null)
// _id is a string
// _object is any squirrel type except for class/instance/weakref, it can also be a BB Object
// _flags is a tag_collection
```
`_id` is a unique ID (for your mod, if a different mod uses the same ID they will not conflict) for this set of `_flags`.\
If `_object` is a BB Object, flagSerialize will call `serialize` on that object, and it will be saved into the flag container as though using normal vanilla serialization.\
`_flags` is the tag_collection used to store the `_object`, if `null` it defaults to `::World.Flags`.

This function allows you to store `_object` inside of `_flags` with identifier `_id`. If the `_flags` are serialized, your `_object` will be safely serialized together with them, and will be deserialized with the flags when they are deserialized. To retrieve your `_object` from the `_flags` use [flagDeserialize](#flagdeserialize)

### flagDeserialize
```squirrel
<Mod>.Serialization.flagDeserialize( _id, _object = null, _flags = null)
// _id is a string
// _object is a table, array, BB Object or null
// _flags is a tag_collection
```
`_id` is a unique ID (for your mod, if a different mod uses the same ID they will not conflict) for this set of `_flags`.\
If `_object` is a BB Object, flagSerialize will call `deserialize` on that object, and it will deserialized from the container as though using normal vanilla deserialization.\
`_flags` is the tag_collection in which `_object` was previously stored, if `null` it defaults to `::World.Flags`.

This function allows you to retrieve an `_object` previously stored inside of `_flags`, with identifier `_id`, using [flagSerialize](#flagserialize).
Returns the object previously serialized using [flagSerialize](#flagserialize) inside of the tag_collection `_flags`, if the object was a table/array and `_object` is not null, `_object` will be used as a base to deserialize the table/array into. If the object was a serialized BB Object, the `_object` argument becomes **required**, and `_object` must be able to accept the serialized output of the object passed during flagSerialization.

## Example
```squirrel
local mymod = ::MSU.Class.Mod("mymod", "2.1.1", "My Mod");
local myTable = {
	NumberOfTimesSaveLoaded = 0 // a value to keep track of the number of times this save has been loaded with this mod
};
local myVal = "someVal";
local importantPlayer = ::new("scripts/entity/tactical/player"); // a player bb object
importantPlayer.Name = "My Favorite Player";

::mods_hookExactClass("states/world_state", function(o)
{
	local onSerialize = o.onSerialize;
	o.onSerialize = function( _out )
	{
		mymod.Serialization.flagSerialize("MyTable", myTable, ::World.Flags);
		// ::World.Flags is unnecessary in this case, but used here as an example
		mymod.Serialization.flagSerialize("MyPlayer", importantPlayer);
		mymod.Serialization.flagSerialize("MyVal", myVal);
		onSerialize(_out);
	}

	local onDeserialize = o.onDeserialize;
	o.onDeserialize = function( _in )
	{
		onDeserialize(_in);
		importantPlayer = ::new("scripts/entity/tactical/player"); // player shouldn't be stored between saved/loads to clean up
		myTable = {
			NumberOfTimesSaveLoaded = 0;
		};
		if (mymod.Serialization.isSavedVersionAtLeast("2.0.0", _in.getMetaData())) // only deserialize if we're certain the previous serialization code has run
		// you should include the above line even if making a new mod (in that case set it to for example 0.1.0)
		{
			mymod.Serialization.flagDeserialize("MyTable", myTable);
			mymod.Serialization.flagDeserialize("MyPlayer", importantPlayer);
			myVal = mymod.Serialize.flagDeserialize("MyVal");
		}
		myTable.NumberOfTimesSaveLoaded += 1;
	}
});
```
