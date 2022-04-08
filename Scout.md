* [Description](#description)
* [Added Functions](#added-functions)

## Description
The hooked file is `scripts/retinue/followers/scout_follower.nut`.
The movement speed boost of the scout follower is extracted to work with the new [MovementSpeedMultFunctions](Party#MovementSpeedFunctions) system.

## Added Functions
MSU adds the following functions to `scout_follower`:
```squirrel
getMovementSpeedMult()
{
    return ::World.Assets.getTerrainTypeSpeedMult(this.World.State.getPlayer().getTile().Type);
}
```
