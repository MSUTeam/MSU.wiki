The mod object is how a mod interacts with MSU [systems](https://github.com/Battle-Brothers-Legends/mod_MSU/wiki/Systems).
Each Battle Brothers mod using MSU should have a mod object.
We recommend storing a mod object in something like`::YourNamespace.Mod`,
for example MSU stores its mod object in `::MSU.Mod`.

## Constructor
```squirrel
::YourNamespace.Mod <- ::MSU.Class.Mod( _id, _version, _name = null);
// _id, _version and _name are strings
// _name defaults to _id
```
`_version` is a [Semantic Version](https://semver.org/), eg `1.0.0`.
The mod will handle any semantic version according to specification.
`_id` is the same ID used to register the mod with [mod_hooks](https://www.nexusmods.com/battlebrothers/mods/42) using
`::mods_registerMod`.
`_name` is how the mod will be identified to users within MSU systems
like ModSettings.


## register
```squirrel
<Mod>.register( _system, ... )
// _system is a MSU system instance
```
`_system` could be any one of the MSU systems,
for example `::MSU.System.ModSettings`
which wouldn't need any additional parameters.

See specific systems for what kinds of arguments they require or accept.

TODO List of systems
