* [Description](#description)
* [Fields](#fields)
* [Added Functions](#added-functions)
* [Hooked Functions](#hooked-functions)
* [Overwritten Functions](#overwritten-functions)


## Description
MSU adds a robust movement speed system for parties on the world map. This is accomplished via new fields, new functions as well as some modified vanilla functions. The goal is to make party movement speed more modular, at it is buried in big function calls and hardcoded values in vanilla.

## Fields
MSU adds the following new fields to `party`:
- `VanillaBaseMovementSpeed`: Equal to `BaseMovementSpeed` and records the vanilla movement speed of a party.
- `BaseMovementSpeedMult`: Equal to 1.0. This is changed based on the `MovementSpeedMult` of party templates derived from the spawnlists.
- `MovementSpeedMult`: Equal to 1.0. This field will be changed by further functions.
- `MovementSpeedFunctions`: An array of functions changing `MovementSpeedMult`

## Added Functions
MSU adds the following new functions to `party`:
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
getBaseMovementSpeedMult()
{
return this.m.BaseMovementSpeedMult;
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
::MSU.Mod.Debug.printLog("Checking Party: " + this.getName() + " Player Party: " + this.m.IsPlayer, "movement");
local mult = 1.0;
foreach (key, func in this.m.MovementSpeedMultFunctions)
{
	local funcResult = func();
	::MSU.Mod.Debug.printLog("Function " + key + " returned a mult of: " + funcResult + " , mult is now: " + mult * funcResult, "movement");
	mult *= funcResult;
}
return mult;
}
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
## Hooked Functions
MSU hooks the following functions to `party`:

- `onSerialize( _out )`

Sets flags `VanillaBaseMovementSpeed` and `BaseMovementSpeedMult`.

- `onDeserialize( _out )`

Calls `this.setVanillaBaseMovementSpeed(this.getFlags().get("VanillaBaseMovementSpeed"))` and `this.setBaseMovementSpeedMult(this.getFlags().get("BaseMovementSpeedMult"))`. Calls `resetBaseMovementSpeed` to reset `this.m.BaseMovementSpeed` back to 100.

## Overwritten Functions
MSU overwrites the following functions to `party`:
- `getMovementSpeed( _update = false)`

If `_update` is true, first calls `updateMovementSpeedMult`. 
Now returns `getBaseMovementSpeed * getMovementSpeedMult`. 

- `onUpdate()`

Now gets the speed of the party via calling `this.getMovementSpeed(true) * delta`, where `delta` is the result of `getTimeDelta()`. Thus, all the movement speed multiplier functions will be called to update to the correct movement speed of the party.