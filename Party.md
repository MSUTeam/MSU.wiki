* [Description](#description)
* [Fields](#fields)
* [Added Functions](#added-functions)
    * [Utility Functions](#utility-functions)
    * [MovementSpeedMult Functions](#movementspeedmult-functions)
* [Hooked Functions](#hooked-functions)
* [Overwritten Functions](#overwritten-functions)


## Description
MSU adds a robust movement speed system for parties on the world map. This is accomplished via new fields, new functions as well as some modified vanilla functions. The goal is to make party movement speed more modular, at it is buried in big function calls and hardcoded values in vanilla.
The hooked file is `scripts/entity/world/party.nut`.

## Fields
MSU adds the following new fields to `party`:
#### VanillaBaseMovementSpeed
- Equal to `BaseMovementSpeed` and records the vanilla movement speed of a party.
#### BaseMovementSpeedMult
- Equal to 1.0. This is changed based on the `MovementSpeedMult` of party templates derived from the spawnlists, or otherwise provides a way to more permanently change the speed of a party. This value is serialized.
#### MovementSpeedMult
- Equal to 1.0. This field will be changed by the [MovementSpeedMult functions](#movementspeedmult-functions)
#### MovementSpeedFunctions [ how to add link so that other pages can refer to this? ]
- An array of [functions](#movementspeedmult-functions) changing `MovementSpeedMult`

## Added Functions
MSU adds the following new functions to `party`:

### Utility Functions:
```squirrel
getVanillaBaseMovementSpeed()
{
    return this.m.VanillaBaseMovementSpeed;
}
```
```squirrel
setVanillaBaseMovementSpeed( _speed )
{
    this.m.VanillaBaseMovementSpeed = _speed;
}
```
```squirrel
setBaseMovementSpeed ( _speed )
{
    this.m.BaseMovementSpeed = _speed;
}
```
```squirrel
resetBaseMovementSpeedfunction()
{
    this.setBaseMovementSpeed(100);
}
```
```squirrel
setBaseMovementSpeedMult( _mult )
{
    this.m.BaseMovementSpeedMult = _mult;
}
```
```squirrel
getMovementSpeedMult()
{
    return this.m.MovementSpeedMult;
}
```
```squirrel
setMovementSpeedMult( _mult )
{
    this.m.MovementSpeedMult = _mult;
}
```
```squirrel
setMovementSpeed( _speed )
{
    this.setBaseMovementSpeedMult(_speed / 100.0);
}
```
```squirrel
getFinalMovementSpeedMult()
{
    local mult = 1.0;
    foreach (key, func in this.m.MovementSpeedMultFunctions)
    {
	local funcResult = func();
	mult *= funcResult;
    }
    return mult;
}
```
```squirrel
updateMovementSpeedMult()
{
    this.setMovementSpeedMult(this.getFinalMovementSpeedMult());
}
```
```squirrel
getMovementSpeed( _update = false )
{
    if (_update)
    {
	this.updateMovementSpeedMult();
    }
    local speed = this.getBaseMovementSpeed() * this.getMovementSpeedMult();
    return speed;
}
```
```squirrel
getTimeDelta() 
{
    local delta = ::Math.maxf(0.0, this.Time.getVirtualTimeF() - this.m.LastUpdateTime);
    return delta;
}
```
#### MovementSpeedMult Functions:
These functions extract out some factor that was previously either fetched in `onUpdate` or hardcoded somewhere else in the code.
```squirrel
getBaseMovementSpeedMult()
{
    return this.m.BaseMovementSpeedMult;
}
```
```squirrel
getSlowdownPerUnitMovementSpeedMult()
{
    return (1.0 - ::Math.minf(0.5, this.m.Troops.len() * ::Const.World.MovementSettings.SlowDownPartyPerTroop));
}
```
```squirrel
getGlobalMovementSpeedMult()
{
    return ::Const.World.MovementSettings.GlobalMult;
}
```
```squirrel
getRoadMovementSpeedMult()
{
    if (this.isIgnoringCollision())
    {
	    return 1.0;
    }
    local myTile = this.getTile();
    if (myTile.HasRoad)
    {
	    return ::Math.maxf(::Const.World.TerrainTypeSpeedMult[myTile.Type] * ::Const.World.MovementSettings.RoadMult, 1.0);
    }
    else
    {
	    return ::Const.World.TerrainTypeSpeedMult[myTile.Type];
    }
   }
```
```squirrel
getNightTimeMovementSpeedMult()
{
    if (!this.m.IsSlowerAtNight || ::World.isDaytime())
    {
    	return 1.0;
    }
    return ::Const.World.MovementSettings.NighttimeMult;
}
```
```squirrel
getRiverMovementSpeedMult()
{
    if (!this.getTile().HasRiver)
    {
    	return 1.0;
    }
    return ::Const.World.MovementSettings.RiverMult;
}
```
```squirrel
getNotPlayerMovementSpeedMult()
{
    if (this.m.IsPlayer)
    {
    	return 1.0;
    }
    return this.m.IsPlayer ? 1.0 :  ::Const.World.MovementSettings.NotPlayerMult;
}
```

## Hooked Functions
MSU hooks the following functions of `party`:
```squirrel
function onSerialize( _out )
{
    this.getFlags().set("VanillaBaseMovementSpeed", this.getVanillaBaseMovementSpeed());
    this.getFlags().set("BaseMovementSpeedMult", this.getBaseMovementSpeedMult());
    onSerialize(_out);
}
```
```squirrel
function onDeserialize( _in )
{
    onDeserialize(_in);
    if (this.getFlags().has("VanillaBaseMovementSpeed"))
    {
    	this.setVanillaBaseMovementSpeed(this.getFlags().get("VanillaBaseMovementSpeed"));
    }
    if (this.getFlags().has("BaseMovementSpeedMult"))
    {
    	this.setBaseMovementSpeedMult(this.getFlags().get("BaseMovementSpeedMult"));
    }
    this.resetBaseMovementSpeed();
}
```

## Overwritten Functions
MSU overwrites the following functions of `party`:
```squirrel
function getMovementSpeed( _update = false )
{
    if (_update)
    {
        this.updateMovementSpeedMult();
    }
    local speed = this.getBaseMovementSpeed() * this.getMovementSpeedMult();
    return speed;
}
```
This makes sure that the movement speed is updated when required, such as when this function is called during `onUpdate`.

- `onUpdate()`
Now gets the speed of the party via calling `this.getMovementSpeed(true) * delta`, where `delta` is the result of `getTimeDelta()`. Thus, all the movement speed multiplier functions will be called to update to the correct movement speed of the party.