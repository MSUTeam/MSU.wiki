* [New Functions](#new-functions)
	* [onAfterUpdateProperties](#onAfterUpdateProperties)
	* [getSkills](#getSkills)
	* [getStaminaModifier](#getStaminaModifier)
* [Item Types](#item-types)
	* [Create a new item type](#create-a-new-item-type)
		* [Example](#create-itemtype-example)
	* [Get an ItemType's name](#get-an-itemtypes-name)
	* [Add an item type to an item](#add-an-item-type-to-an-item)
	* [Set the item type of an item](#set-the-item-type-of-an-item)
	* [Check the item type of an item](#check-the-item-type-of-an-item)
	* [Remove an item type from an item](#remove-an-item-type-from-an-item)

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
Hence, the `SkillOrder` of this function being called is `::Const.SkillOrder.Item`.

### getSkills
```squirrel
<item>.getSkills()
```
Returns an array which contains the skills of this item
that have been added to an actor after equipping the item.

### getStaminaModifier
```squirrel
<item_container>.getSkills( _slots = null )
// _slots is either a key in ::Const.ItemSlot or an array of keys in that table
```
If `_slots` is null, returns the total `StaminaModifier` of all items in every slot.\
If `_slots` is a key in `::Const.ItemSlot` returns the total `StaminaModifier` of
every item in all slots of that type.\
If `_slots` is an array, then returns the total `StaminaModifier` of every in item
in all slots of the given slot types.

# Item Types
MSU provides functions to safely **add a new ItemType** to the game,
and to modify the ItemType of items.
It also allows **adding names to ItemTypes** to display in tooltips.
For example, you could add a new Cultist item type
and have it show "Cultist Item" in the tooltips of relevant items
to help the user identify such items.

### Create a new ItemType
<img src="https://user-images.githubusercontent.com/55047920/163659614-4934ecb6-b62a-4885-977b-94d289e5fddd.png" alt="img-cultist-item" align="right" width="30%"/>

```squirrel
::Const.Items.addNewItemType( _itemType, _name = "" )
// _itemType and _name are strings
```
`itemType` will become a key in the `::Const.Items.ItemType` table.\
`_name` if not empty will be used in the expanded tooltips of items
with this item type to identify their types.

#### <a name=create-itemtype-example>Example</a>
```squirrel
::Const.Items.addNewItemType( "Cultist", _name = "Cultist Item" )
```
The above code will create a new ItemType called Cultist which can
then be added to items via `<item>.addItemType(::Const.Items.ItemType.Cultist)`
and will show up as "Cultist Item" under the name of the item in its tooltip.

### Get an ItemType's name
```squirrel
::Const.Items.getItemTypeName( _itemType )
// _itemType is an ItemType in the ::Const.Items.ItemType table
```
Returns the name of the given `_itemType`.
Throws an exception if `_itemType` is not a valid ItemType.

### Add an item type to an item
There are two methods of doing this.
The recommended method is to use the `create()` function of the item
to set its `this.m.ItemType`. For example:
```squirrel
this.m.ItemType = ::Const.Items.ItemType.OneHanded | ::Const.Items.ItemType.Cultist;
```
Alternatively, the following function can be used
after the item has been created:
```squirrel
<item>.addItemType( _t )
// _t is a key in ::Const.Items.ItemType
```
The above function adds the given ItemType to the item.

### Set the item type of an item
```squirrel
<item>.setItemType( _t )
// _t is an ItemType in the ::Const.Items.ItemType table
```
Sets the `this.m.ItemType` of the item to `_t`.

### Check the item type of an item
```squirrel
<item>.isItemType( _t, _any = true, _only = false )
// _t is a key in ::Const.Items.ItemType
// _any and _only are booleans
```
MSU hooks the vanilla `isItemType` function to expand its functionality.\
`_t` can be a list of `|` separated keys as well.\
If `_any` and not `_only` returns `true` if `_t` is any
of the types in `this.m.ItemType`.\
If `_any` and `_only`, returns true if `this.m.ItemType` has no types
that aren't in `_t`.\
If not `_any` and not `_only`,
returns `true` if all of the types in `_t` are in `this.m.ItemType`.\
If not `_any` and `_only`,
return true if `_t == this.m.ItemType`

### Remove an item type from an item
```squirrel
<item>.removeItemType( _t )
// _t is an ItemType in the ::Const.Items.ItemType table
```
Removes `_t` from the `ItemType` of this item.
Throws `::MSU.Exception.KeyNotFound` if any of the item types in `_t`
are not present in the item.
