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

- `setVanillaBaseMovementSpeed`:

Sets `this.m.VanillaBaseMovementSpeed`.

- `setBaseMovementSpeed ( _speed )`

Sets `this.m.BaseMovementSpeed` to `_speed`.

- `resetBaseMovementSpeed()`

Sets `this.m.BaseMovementSpeed` to `100`.

- `getBaseMovementSpeedMult()`

Returns `this.m.BaseMovementSpeedMult`.

- `setBaseMovementSpeedMult( _mult )`

Sets `this.m.BaseMovementSpeedMult` to `_mult`.

- `getMovementSpeedMult()`

Returns `this.m.MovementSpeedMult`.

- `setMovementSpeedMult( _mult )`

Sets `this.m.MovementSpeedMult` to `_mult`.

- `setMovementSpeed( _speed )`

Calls `this.setBaseMovementSpeedMult` with `_speed/100`.

- `getFinalMovementSpeedMult()`

Calls all the functions in the `this.m.MovementSpeedFunctions` array and multiplies the returned values together. Then returns this resulting multiplier.

- `updateMovementSpeedMult()`

Sets `this.m.MovementSpeedMult` to the return value of `getFinalMovementSpeedMult()` by calling `setMovementSpeedMult`. Intended to be called after any movement speed factors might have changed.

- `getSlowdownPerUnitMovementSpeedMult`, `getGlobalMovementSpeedMult`, `getRoadMovementSpeedMult`, `getNightTimeMovementSpeedMult`, `getRiverMovementSpeedMult`, `getNotPlayerMovementSpeedMult`:

These functions individually extract factors out of `onUpdate`.

- `getTimeDelta`

Calculates and returns the time delta since `this.m.LastUpdateTime`.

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