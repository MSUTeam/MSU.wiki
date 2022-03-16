## Damage Type 🟡
MSU adds a robust and flexible `DamageType` system for skills. The purpose of this system is to allow skills to deal a variety of damage types and to streamline the injuries system. This system also eliminates the need to use `this.m.InjuriesOnBody` and `this.m.InjuriesOnHead` in skills. Only the `DamageType` needs to be defined.

Each skill now has a parameter called `this.m.DamageType` which can be set during the skill’s `create()` function. This parameter is an array which contains tables as its entries. Each table contains two keys: `Type` and `Weight`. For example:
```
this.m.DamageType = [
    { Type = this.Const.Damage.DamageType.Cutting, Weight = 75 },
    { Type = this.Const.Damage.DamageType.Piercing, Weight = 25 }
]
```
The above example will give this skill 75% Cutting damage and 25% Piercing damage.

When attacking a target, the skill pulls a weighted random `DamageType` from its `this.m.DamageType` array. The rolled damage type is then passed to the `_hitInfo` during `onBeforeTargetHit`. The type of injuries the skill can inflict is also determined at this point based on what type of damage it rolled, and which part of the body is going to be hit.

The skill’s rolled damage type’s Probability is also passed to `_hitInfo` calculated using the `<skill>.getDamageTypeProbability( _damageType )` function. This allows the target to access this information and receive different effects depending on how much weight of that `DamageType` the skill has.

MSU also adds the damage types of a skill to the skill’s tooltip automatically including their relative probabilities.

### Adding a new damage type
`this.Const.Damage.addNewDamageType( _damageType, _injuriesOnHead, _injuriesOnBody, _damageTypeName = "" )`

`_damageType` is a string which will become a key in the `this.Const.Damage.DamageType` table. `_injuriesOnHead` and `_injuriesOnBody` are arrays of strings where each entry is an ID of an injury skill. `_damageTypeName` is a string which can be used as the name of this damage type in tooltips; if not provided then `_damageType` is used as the name in tooltips.

### Getting a damage type's name
`this.Const.Damage.getDamageTypeName( _damageType )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table.

Returns the name of the damage type as string, or returns an empty string if `_damageType` does not exist.

###    Getting a list of injuries a damage type can inflict
`this.Const.Damage.getDamageTypeInjuries( _damageType )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table.

Returns a table `{ Head = [], Body = [] }` where Head and Body are arrays tables as their entries with each table having the following keys: `ID`, `Threshold`, `Script` for the injury skills that this damage type can apply on the respective body part. For examples of how such tables are constructed see the `character_injuries.nut` file in vanilla.

### Setting the injuries an existing damage type can inflict
`this.Const.Damage.setDamageTypeInjuries( _damageType, _injuriesOnHead, _injuriesOnBody )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table. `_injuriesOnHead` and `_injuriesOnBody` are arrays of tables as their entries with each table having the following keys: `ID`, `Threshold`, `Script` for the injury skills that this damage type can apply. For examples of how such tables are constructed see the `character_injuries.nut` file in vanilla.

###    Getting a list of injuries applicable to a situation
`this.Const.Damage.getApplicableInjuries( _damageType, _bodyPart, _targetEntity = null )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table. `_bodyPart` is the body part hit. `_targetEntity` is the entity being attacked which, if not null, removes the ExcludedInjuries of the `_targetEntity` from the returned array.

Returns an array which contains tables as its entries with each table having the following keys: `ID`, `Threshold`, `Script` for the injury skills that this damage type can apply in the given situation. For examples of how such tables are constructed see the `character_injuries.nut` file in vanilla.

### Checking if a skill has a damage type
`<skill>.hasDamageType( _damageType, _only = false )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table. If `_only` is true, then function only returns true if the skill has no other damage type.

Returns a `true` if the skill has the damage type and `false` if it doesn’t.

### Adding a damage type to a skill
`<skill>.addDamageType( _damageType, _weight )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table. `_weight` is an integer.

Adds the given damage type to the skill’s `this.m.DamageType` array with the provided weight.

###    Removing a damage type from a skill
`<skill>.removeDamageType( _damageType )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table.

Removes the given damage type from the skill if the skill has it.

### Getting the damage type of a skill
`<skill>.getDamageType()`

Returns the `this.m.DamageType` array of the skill.

### Getting the weight of a skill’s particular damage type
`<skill>.getDamageTypeWeight( _damageType )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table.

Returns an integer which is the weight of the given damage type in the skill. Returns null if the skill does not have the given damage type.

###    Setting the weight of a skill’s particular damage type
`<skill>.setDamageTypeWeight( _damageType, _weight )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table. `_weight` is an integer.

Finds the given damage type in the skill’s damage types and sets its weight to the given value. Does nothing if the skill does not have the given damage type.

### Getting the probability of a skill's particular damage type
`<skill>.getDamageTypeProbability( _damageType )`

`_damageType` is a slot in the `this.Const.Damage.DamageType` table.

Returns a float between 0 and 1 which is the probability of rolling the given damage type when using a skill. Returns null if the skill does not have the given damage type.

###    Rolling a damage type from a skill
`<skill>.getWeightedRandomDamageType()`

Selects a damage type from the skill based on weighted random distribution and returns it. The returned value is a slot in the `this.Const.Damage.DamageType` table. For example, this function is used by MSU in the `msu_injuries_handler_effect.nut` to roll a damage type from the skill when attacking a target.

### Accessing a skill's rolled damage type and damage weight during an attack
MSU adds the following two slots to the `this.Const.Tactical.HitInfo` table:
- `DamageType`
- `DamageTypeProbability`

When a skill is used to attack a target, the damage type of the skill is rolled using the `msu_injuries_handler_effect.nut` using the `onBeforeTargetHit` function, which adds the rolled `DamageType` and it's `DamageTypeProbability` (calculated using the `getDamageTypeProbability` function) to the hit info. These parameters can then be accessed by all skills which have access to the `_hitInfo`.

#### Example
For example, if a skill should only do something when the attacker attacked with Cutting damage using a skill which has more than 50% probability for cutting damage.
```
function onBeforeTargetHit( _skill, _targetEntity, _hitInfo )`
{
    if( _hitInfo.DamageType == this.Const.Damage.DamageType.Cutting && _hitInfo.DamageTypeProbability > 0.5)
    {
        // Do stuff
    }
}
```
