* [Description](#description)
* [How to use](#fields)
* [Added Functions](#added-functions)
    * [Utility Functions](#utility-functions)
    * [MovementSpeedMult Functions](#movementspeedmult-functions)
* [Hooked Functions](#hooked-functions)
* [Overwritten Functions](#overwritten-functions)

## Description
MSU adds a robust movement speed system for parties on the world map. This is accomplished via new fields, new functions as well as some modified vanilla functions. The goal is to make party movement speed more modular, at it is buried in big function calls and hardcoded values in vanilla.

In vanilla, the `BaseMovementSpeed` is directly changed to hardcoded values. For example, the Ranger start changes `BaseMovementSpeed` to 111. MSU instead keeps `BaseMovementSpeed` at 100, and instead applies multipliers to it. The main multiplier is `this.m.MovementSpeedMult`. This is multiplied by a number of functions that are called via the `this.m.MovementSpeedMultFunctions` table. All the vanilla factors have been extracted from `onUpdate` of party.nut, such as `getNightTimeMovementSpeedMult`. 

The 'base' multiplier of AI parties that is defined in spawnlists is set in the new `this.m.BaseMovementSpeedMult` variable. You can tune this to make certain parties inherently faster or slower. This value is serialized.

You can add new functions to the `this.m.MovementSpeedMultFunctions` table. The function must return a multiplier, such as `1.1` for a 10% increase. Set it in the table, such as:
 ```squirrel
this.MyMultiplierFunction <- function()
{
    return 1.1
}
this.m.MovementSpeedMultFunctions.MyMultiplier <- this.MyMultiplierFunction;
```
It will be automatically called when `onUpdate` calculates the final movement speed, via `this.getMovementSpeed(true)`, which calls `this.updateMovementSpeedMult()`, which in turn updates the multiplier via `this.getFinalMovementSpeedMult()`. Calling `this.getMovementSpeed()` without the `true` parameter does not update the multiplier.

The `player_party` hook adds some convenience functions to this effect. It will check for functions called `getMovementSpeedMult` in the following entities:
 - brothers / player roster entitites
 - stash items
 - origin
 - retinue

For performance reasons, dummy functions were not added to the classes. To add a new multiplier to one of these entities, simply add the function to it. This is demonstrated in the conversion of the scout follower to the new system:

```squirrel
::mods_hookExactClass("retinue/followers/scout_follower", function(o) {
    o.getMovementSpeedMult <- function()
    {
        return ::World.Assets.getTerrainTypeSpeedMult(this.World.State.getPlayer().getTile().Type);
    }
})
```

Should you need the vanilla movement speed, it is recorded in the `this.m.VanillaBaseMovementSpeed` field. This value is serialized.

