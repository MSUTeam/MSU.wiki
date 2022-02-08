## New onXYZ functions
MSU adds the following onXYZ functions to all skills. These functions are called on all skills of an actor whenever they trigger.

### Checking for the execution of a movement skill
`<skill_container>.m.IsExecutingMoveSkill`

This boolean is true when the character executes a movement based skill e.g. Rotation. It is set to true during `onAnySkillExecuted` and then set to false at the end of the function. The purpose of this boolean is to make sure that no corrupt tiles are fetched in functions as otherwise it led to crashes when `onAnySkillExecuted` had a call to a tile and the player used Rotation, because at this point somehow the tile is not a valid tile. The tile is valid at the start of the movement, and at the end, but not during it.

Therefore, when fetching the actor's tile via the `<actor>.getTile()` function in a situation where you think that it may be possible that the character is using a movement skill e.g. in our own skill's `onAnySkillExecuted` function, make sure to always check that this boolean is false.

### Using a skill
- `onBeforeAnySkillExecuted( _skill, _targetTile, _targetEntity )`
- `onAnySkillExecuted( _skill, _targetTile, _targetEntity )`

`_skill` is the skill being used. `_targetTile` is the tile on which the skill is being used. `_targetEntity` is the entity occupying `_targetTile` and is null if the tile was empty.

The first function is called before the used skill's `use` function triggers, whereas the second function is called after the `use` function is complete. When using a movement related skill e.g. Rotation, the `this.m.IsUsingMoveSkill` boolean of the skill_container will be `true` during the call to this function.

### Actor movement
- `onMovementStarted( _tile, _numTiles )`
- `onMovementFinished( _tile )`
- `onMovementStep( _tile, _levelDifference )`

`_tile` is the tile on which the movement was started or finished and `_numTiles` is how many tiles the actor is trying to move (?). `_levelDifference` is the difference between the target tile and the current tile.

During the calls to `onMovementStarted` and `onMovementFinished`, the `this.m.IsMoving` parameter of the actor is `true`. Note that `onMovementStep` is triggered even when the movement is prevented e.g. due to an attack of opportunity from an adjacent enemy. Therefore, if you really want to be sure that the actor actually moved, you should do a check such as `if (!_tile.isSameTileAs(this.getContainer().getActor().getTile())`.

### Actor death
- `onDeathWithInfo( _killer, _skill, _deathTile, _corpseTile, _fatalityType )`

`_killer` is the actor who killed this actor and can be null if there was no killer. `_skill` is the skill used to kill and can be null if the death occurred without a skill being involved. `_deathTile` is the tile on which this actor was present when the death occurred and can be null if the actor died while `isPlacedOnMap()` is false. `_corpseTile` is the tile on which the corpse spawned and can be null if no valid corpse tile existed. `_fatalityType` is the fatality type that occurred.

This function is more useful than the standard `onDeath()` function of skills as it passes several parameters. Note, however, that this function is called via a hook into the `onDeath` function of actor.nut. That function is normally called at the end of each entity's own individual `onDeath` function. Hence, this function runs after the entity's own `onDeath()` function but before the base actor.nut `onDeath()` function.

- `onOtherActorDeath( _killer, _victim, _skill, _deathTile, _corpseTile, _fatalityType )`

`_killer` is the actor who killed `_victim` and can be null if there was no killer. `_skill` is the skill used to kill and can be null if the death occurred without a skill being involved. `_deathTile` is the tile on which this actor was present when the death occurred and is never null. `_corpseTile` is the tile on which the corpse spawned and can be null if no valid corpse tile existed. `_fatalityType` is the fatality type that occurred.

This function is called for all actors on the tactical map when an actor dies. Note that this function is only called when the tactical state is not `Fleeing` and when the `_deathTile` is not null i.e. the dying actor `isPlacedOnMap()`. This function is called via a hook into the `onDeath()` function of the dying actor and hence is called before the `onOtherActorDeath` functions of the actors on the battlefield are called.

### Damage
- `onAfterDamageReceived()`

This function is called after the actor has received damage.

### Time of Day
- `onNewMorning()`

This function is called when the time of day reaches Morning. This is different from `onNewDay()` which runs at noon.

### Leveling up
- `onUpdateLevel()`

This function is called when the player character levels up.

### Tooltips
`onQueryTooltip( _skill, _tooltip )`

`_skill` is the skill for which the tooltip has been queried. `_tooltip` is the tooltip returned by `_skill`'s `getTooltip()` function.

This function is called for all skills the character has when the tooltip for any skill is queried. This allows other skills to modify the tooltip before it is displayed to the user.

`onGetHitFactors( _skill, _targetTile, _tooltip )`

`_skill` is the skill being used on `_targetTile` and `_tooltip` is what is generated by the `getHitFactors(_targetTile)` function of `skill.nut`.

This function is called for all skills the character has when the hit factors tooltip is displayed. This allows individual skills to modify and/or add entries to the hit factors tooltip before it is displayed to the user.