* [Modified functions](#modified-functions)
	* [getActionPointsMax](#getActionPointsMax)
* [New functions](#new-functions)
	* [Faction relation](#faction-relation)
	* [Get actors at a certain distance](#get-actors-at-a-certain-distance)
		* getActorsAtDistanceAsArray
		* getRandomActorAtDistance
	* [Get actors within a certain distance](#get-actors-within-a-certain-distance)
		* getActorsWithinDistanceAsArray
		* getRandomActorWithinDistance
	* [Get items](#get-items)
		* getMainhandItem
		* getOffhandItem
		* getHeadItem
		* getBodyItem
	* [Check equipment](#check-equipment)
		* isArmedWithOneHandedWeapon
		* isArmedWithTwoHandedWeapon
		* getRemainingArmorFraction
	* [Check situation](#check-situation)
		* isEngagedInMelee
		* isDoubleGrippingWeapon

## Modified Functions

### getActionPointsMax
MSU modifies the vanilla `getActionPointsMax` function of `actor` to now return a floored value.

## New Functions
MSU adds several convenience functions to actor which allow for cleaner code and a faster modding experience.

### Faction relation
MSU adds a `::Const.FactionRelation` table with the following keys. This table is used in several new `actor` functions.
- Any
- SameFaction
- Allied
- Enemy

### Get actors at a certain distance
```squirrel
`<actor>.getActorsAtDistanceAsArray( _distance, _relation = ::Const.FactionRelation.Any )
// _distance is an integer
// _relation is a key in ::Const.FactionRelation
```
Returns an array of all actors at a distance of `_distance` from `<actor>` and who have the faction relation `_relation` with `<actor>`'s faction.

```squirrel
`<actor>.getRandomActorAtDistance( _distance, _relation = ::Const.FactionRelation.Any )
// _distance is an integer
// _relation is a key in ::Const.FactionRelation
```
Returns a random actor at a distance of `_distance` from `<actor>` and who has the faction relation `_relation` with `<actor>`'s faction.

### Get actors within a certain distance
```squirrel
`<actor>.getActorsWithinDistanceAsArray( _distance, _relation = ::Const.FactionRelation.Any )
// _distance is an integer
// _relation is a key in ::Const.FactionRelation
```
Returns an array of all actors within a distance of `_distance` inclusive from `<actor>` and who have the faction relation `_relation` with `<actor>`'s faction.

```squirrel
`<actor>.getRandomActorWithinDistance( _distance, _relation = ::Const.FactionRelation.Any )
// _distance is an integer
// _relation is a key in ::Const.FactionRelation
```
Returns a random actor within a distance of `_distance` inclusive from `<actor>` and who has the faction relation `_relation` with `<actor>`'s faction.

### Get items
```squirrel
`<actor>.getMainhandItem()
```
Returns the item currently equipped by `<actor>` in the Mainhand item slot. Returns null if no item is found in that slot.

```squirrel
`<actor>.getOffhandItem()
```
Returns the item currently equipped by `<actor>` in the Offhand item slot. Returns null if no item is found in that slot.

```squirrel
`<actor>.getHeadItem()
```
Returns the item currently equipped by `<actor>` in the Head item slot. Returns null if no item is found in that slot.

```squirrel
`<actor>.getBodyItem()
```
Returns the item currently equipped by `<actor>` in the Body item slot. Returns null if no item is found in that slot.

### Check equipment
```squirrel
`<actor>.isArmedWithOneHandedWeapon()
```
Returns true if `<actor>` is currently holding a One-Handed item in their Mainhand, otherwise returns false.

```squirrel
`<actor>.isArmedWithTwoHandedWeapon()
```
Returns true if `<actor>` is currently holding a Two-Handed item in their Mainhand, otherwise returns false.

```squirrel
`<actor>.getRemainingArmorFraction( _bodyPart = null )
// _bodyPart is a key in ::Const.BodyPart
```
Returns a float which is the current remaining armor durability as a fraction of the maximum durability. If `_bodyPart` is null then it returns the total remaining armor fraction calculated using both head and body armor, otherwise only returns the fraction calculated for the specified slot.

### Check situation
```squirrel
`<actor>.isEngagedInMelee()
```
Returns true only if `<actor>` is placed on the tactical map **and** there is an enemy who is exerting zone of control on `<actor>`. Otherwise returns false.

```squirrel
`<actor>.isDoubleGrippingWeapon()
```
Returns true if `<actor>` has access to the `special.double_grip` skill and the skill is not hidden. Otherwise returns false.