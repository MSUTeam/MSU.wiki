# Actor 🟢
## `getActionPointsMax()`
MSU modifies the vanilla `getActionPointsMax` function of `actor` to now return a floored value.

## Convenience Functions
MSU adds several convenience functions to actor which allow for cleaner code and a faster modding experience.

### Getting actors at a certain distance
- `<actor>.getActorsAtDistanceAsArray( _distance, _relation = this.Const.FactionRelation.Any )`

Returns an array of all actors at a distance of `_distance` from `<actor>` and who have the faction relation `_relation` with `<actor>`'s faction.

- `<actor>.getRandomActorAtDistance( _distance, _relation = this.Const.FactionRelation.Any )`

Returns a random actor at a distance of `_distance` from `<actor>` and who has the faction relation `_relation` with `<actor>`'s faction.

### Getting actors within a certain distance
- `<actor>.getActorsWithinDistanceAsArray( _distance, _relation = this.Const.FactionRelation.Any )`

Returns an array of all actors within a distance of `_distance` inclusive from `<actor>` and who have the faction relation `_relation` with `<actor>`'s faction.

- `<actor>.getRandomActorWithinDistance( _distance, _relation = this.Const.FactionRelation.Any )`

Returns a random actor within a distance of `_distance` inclusive from `<actor>` and who has the faction relation `_relation` with `<actor>`'s faction.

### Getting items
- `<actor>.getMainhandItem()`

Returns the item currently equipped by `<actor>` in the Mainhand item slot. Returns null if no item is found in that slot.

- `<actor>.getOffhandItem()`

Returns the item currently equipped by `<actor>` in the Offhand item slot. Returns null if no item is found in that slot.

- `<actor>.getHeadItem()`

Returns the item currently equipped by `<actor>` in the Head item slot. Returns null if no item is found in that slot.

- `<actor>.getBodyItem()`

Returns the item currently equipped by `<actor>` in the Body item slot. Returns null if no item is found in that slot.

### Checking equipment
- `<actor>.isArmedWithOneHandedWeapon()`

Returns true if `<actor>` is currently holding a One-Handed item in their Mainhand, otherwise returns false.

- `<actor>.isArmedWithMeleeOrUnarmed()`

Returns true if `<actor>` is currently holding a Melee Weapon in their Mainhand or have the Hand to Hand active skill. Returns false if neither is true.

- `<actor>.isArmedWithTwoHandedWeapon()`

Returns true if `<actor>` is currently holding a Two-Handed item in their Mainhand, otherwise returns false.

- `<actor>.getRemainingArmorFraction( _bodyPart = null)`

Returns a float which is the current remaining armor durability as a fraction of the maximum durability. If `_bodyPart` is null then it returns the total remaining armor fraction calculated using both head and body armor.

- `<actor>.getTotalArmorStaminaModifier()`

Returns an integer which is the total stamina modifier of `<actor>`'s currently equippped head and body armor. Returns 0 if no armor is equipped.

### Checking situation
- `<actor>.isEngagedInMelee()`

Returns true only if `<actor>` is placed on the tactical map **and** there is an enemy who is exerting zone of control on `<actor>`. Otherwise returns false.

- `<actor>.isDoubleGrippingWeapon()`

Returns true if `<actor>` has access to the `special.double_grip` skill and the skill is not hidden. Otherwise returns false.