* [Description](#description)
* [Fields](#fields)
* [Added Functions](#added-functions)
* [Hooked Functions](#hooked-functions)
* [Overwritten Functions](#overwritten-functions)

## Description
The hooked file is `scripts/scenarios/world/rangers_scenario.nut`.

This updates the scenario to work with the new [MovementSpeedMultFunctions](Party#MovementSpeedFunctions) system.

## Added Functions
MSU adds the following function to `rangers_scenario`:

```squirrel
getMovementSpeedMult()
{
    // The magic number is the result of dividing the rangers movementspeed (111) by the player party movement speed (105)
    return 1.057;
}
```

## Hooked Functions
MSU hooks the following functions of `abc`:
#### `onInit`
- Calls [setVanillaBaseMovementSpeed](Party#Utility-Functions) to record the vanilla base movement speed with the rangers scenario of 111.
- Then calls [resetBaseMovementSpeed](Party#Utility-Functions) to reset the movement speed back to 100.

## Overwritten Functions
MSU overwrites the following functions of `abc`: