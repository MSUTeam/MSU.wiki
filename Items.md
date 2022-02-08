# Items 🟡

## New functions
### `onAfterUpdateProperties( _properties )`
Is called during update of the actor's skill container when the `onAfterUpdate` functions for skills are run. Similar to the `onUpdateProperties` function of items, this function is called via the `generic_item` skill that each item adds to the actor when that item is equipped. Hence, the `SkillOrder` of this function being called is `this.Const.SkillOrder.Item`.

### `getSkills()`
Returns an array which contains the skills of this item.

## Item Types
MSU provides functions to safely add a new ItemType to the game, and to modify the ItemType of items.

### Creating a new ItemType
`this.Const.Items.addNewItemType( _itemType )`

`itemType` is a string which will become a key in the `this.Const.Items.ItemType` table.

### Adding an item type to an item
`<item>.addItemType( _t )`

`_t` is an ItemType in the `gt.Const.Items.ItemType` table.

Adds the given item type to the item.

### Setting the item type of an item
`<item>.setItemType( _t )`

`_t` is an ItemType in the `gt.Const.Items.ItemType` table.

Sets the `this.m.ItemType` of the item to `_t`.

### Removing an item type from an item
`<item>.removeItemType( _t )`

`_t` is an ItemType in the `gt.Const.Items.ItemType` table.

Removes `_t` from the `this.m.ItemType` of this item. Does nothing if the item does not have the given item type.