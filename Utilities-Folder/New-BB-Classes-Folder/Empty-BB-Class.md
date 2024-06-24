File Path: `/scripts/mods/msu/empty_bb_class`

This is deprecated as with the introduction of [Modern Hooks](https://www.nexusmods.com/battlebrothers/mods/685) this is no longer necessary.

The empty BB class has the sole purpose of being inherited by another BB class, which allows the usage of ´mods_hookExactClass´.
## Usage
```squirrel
this.my_new_class <- this.inherit(::MSU.BBClass.Empty, {
    ...
})
```
