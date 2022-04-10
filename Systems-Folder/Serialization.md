* [Registration](#registration)
* [Checking Savegame Version](#checking-savegame-version)
* [Example](#example)

The serialization system adds an easy way for a modder to handle serialization
across different mod versions,
by providing a similar system to vanilla's metadata getversion.
```squirrel
if (_in.getMetaData().getVersion() >= someVersion)
{
    // do thing
}
```

# Registration
```squirrel
<Mod>.register(::MSU.System.Serialization);
```
It is strongly recommended to register with serialization
if your mod will be making any changes to savegames
so that in the future you can use the below functions to improve compatibility.

# Checking Savegame Version
```squirrel
<Mod>.Serialization.isSavedVersionAtLeast( _version, _metaData )
// _version is a string
// _metadata is a table
```
`_version` is the semantic version we are checking if our mod was on in the savegame.\
`_metadata` is the metadata returned by calling `_in.getMetaData`
on the `_in` argument passed to `onDeserialize` function.

This function returns true if the loaded savegame had at least `_version`
of our mod when it was saved (and was registered with serialization).

# Example
```squirrel
local mymod = ::MSU.Class.Mod("mymod", "2.1.1", "My Mod");


::mods_hookBaseClass("items/item.nut", function(o)
{
    local onDeserialize = o.onDeserialize;
    o.onDeserialize = function( _in )
    {
        onDeserialize();
        if (!mymod.isSavedVersionAtLeast("2.0.0"))
        {
            // do thing to convert items that weren't created with mod version 2.0.0 or later
        }
    }
});
```
