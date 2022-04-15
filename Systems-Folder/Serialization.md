* [Description](#description)
* [Checking Savegame Version of Mod](#checking-savegame-version-of-mod)
* [Example](#example)

## Description

The serialization system adds an easy way for a modder to handle serialization
across different mod versions,
by providing a similar system to vanilla's metadata getversion.
```squirrel
if (_in.getMetaData().getVersion() >= someVersion)
{
    // do thing
}
```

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

## Example
```squirrel
local mymod = ::MSU.Class.Mod("mymod", "2.1.1", "My Mod");

::mods_hookBaseClass("items/item", function(o) {
    o = o[o.SuperName];

    local onDeserialize = o.onDeserialize;
    o.onDeserialize = function( _in )
    {
        onDeserialize(_in);
        if (!mymod.isSavedVersionAtLeast("2.0.0"))
        {
            // do thing to convert items that weren't created with mod version 2.0.0 or later
        }
    }
});
```
