* [Description](#description)
* [Added Functions](#added-functions)
* [Hooked Functions](#hooked-functions)
    * [MovementSpeedMult Functions](#movementspeedmult-functions)

## Description

## Added Functions
#### MovementSpeedMult Functions:
This refers to the 105 movement speed that player parties have by default.
```squirrel
getPlayerPartyMovementSpeedMult()
{
    return 1.05;
}
```
```squirrel
getRosterMovementSpeedMult()
{
    local mult = 1.0;
    local roster = ::World.getPlayerRoster().getAll();
    foreach (bro in roster)
    {
        if ("getMovementSpeedMult" in bro)
        {
            mult *= brgetMovementSpeedMult();
        }
    }
    return mult;
}
```
```squirrel
getStashMovementSpeedMult()
{
    local mult = 1.0;
    local inventory = ::World.Assets.getStash();
    foreach (item in inventory.getItems())
    {
        if ("getMovementSpeedMult" in item)
        {
            mult *= item.getMovementSpeedMult();
        }
    }
    return mult;
}
```
```squirrel
getOriginMovementSpeedMult()
{
    local mult = 1.0;
    local origin = ::World.Assets.getOrigin();
    if ("getMovementSpeedMult" in origin)
    {
        mult *= origin.getMovementSpeedMult();
    }
    return mult;
}
```
```squirrel
getRetinueMovementSpeedMult()
{
    local mult = 1.0;
    local retinue = ::World.Retinue;
    foreach (follower in retinue.m.Followers)
    {
        if ("getMovementSpeedMult" in follower)
        {
            mult *= follower.getMovementSpeedMult();
        }
    }
    return mult;
}
```
```squirrel
getTerrainTypeSpeedMult()
{
    return ::World.Assets.getTerrainTypeSpeedMult(this.getTile().Type);
}
```
## Hooked Functions
#### create()
- Calls `resetBaseMovementSpeed()` to set the `this.m.BaseMovementSpeed` to 100.. Calls `setVanillaBaseMovementSpeed(105)` to record the vanilla player party base movement speed of 105.
- Pushes the [MovementSpeedMult functions](#movementspeedmult-functions) to the [this.m.MovementSpeedMultFunctions](Party#MovementSpeedFunctions) array.

