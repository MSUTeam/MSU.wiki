File Path: `/scripts/mods/msu/empty_bb_class`

The empty BB class has the sole purpose of being inherited by another BB class, which allows the usage of ´mods_hookExactClass´.

## Usage
```squirrel
this.my_new_class <- this.inherit(::MSU.BBClass.Empty, {
    ...
})
```
