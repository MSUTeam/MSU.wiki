# New functions
### onAfterUpdateProperties
```squirrel
onAfterUpdateProperties( _properties )
```
Is called during update of the actor's skill container
when the `onAfterUpdate` functions for skills are run.
Similar to the `onUpdateProperties` function of items,
this function is called via the `generic_item` skill
that each item adds to the actor when that item is equipped.
Hence, the `SkillOrder` of this function being called is `this.Const.SkillOrder.Item`.

### getSkills
```squirrel
<item>.getSkills()
```
Returns an array which contains the skills of this item
that have been added to an actor after equipping the item.

# Item Types
MSU provides functions to safely **add a new ItemType** to the game,
and to modify the ItemType of items.
It also allows **adding names to ItemTypes** to display in tooltips.
For example, you could add a new Cultist item type
and have it show "Cultist Item" in the tooltips of relevant items
to help the user identify such items.

### Creating a new ItemType
```squirrel
::Const.Items.addNewItemType( _itemType, _name = "" )
// _itemType and _name are strings
```
`itemType` will become a key in the `::Const.Items.ItemType` table.\
`_name` if not empty will be used in the expanded tooltips of items
with this item type to identify their types.

### Getting an ItemType's name
```squirrel
::Const.Items.getItemTypeName( _itemType )
// _itemType is an ItemType in the ::Const.Items.ItemType table
```
Returns the name of the given `_itemType`.
Throws an exception if `_itemType` is not a valid ItemType.

### Adding an item type to an item
```squirrel
<item>.addItemType( _t )
// _t is an ItemType in the ::Const.Items.ItemType table
```
Adds the given item type to the item.

### Setting the item type of an item
```squirrel
<item>.setItemType( _t )
// _t is an ItemType in the ::Const.Items.ItemType table
```
Sets the `this.m.ItemType` of the item to `_t`.

### Checking if an item is all of the passed item types
```squirrel
<item>.isAllItemTypes( _t )
// _t is a | separated list of ItemTypes in the ::Const.Items.ItemType table
```
Returns `true` if item is *all* of the item types `_t`,
rather than *any*, like vanilla `isItemType`.
Returns `false` otherwise.

### Removing an item type from an item
```squirrel
<item>.removeItemType( _t )
// _t is an ItemType in the ::Const.Items.ItemType table
```
Removes `_t` from the `ItemType` of this item.
Throws `::MSU.Exception.KeyNotFound` if `<item>.isAllItemTypes(_it)` is `false`.
