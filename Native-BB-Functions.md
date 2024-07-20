This page contains documentation on the native BB functions and fields which are present in the root table or inside the backend or C++ classes.

* [Native Squirrel](#native-squirrel)
    * [array](#array)
    * [assert](#assert)
    * [callee](#callee)
    * [compilestring](#compilestring)
    * [format](#format)
    * [getconsttable](#getconsttable)
    * [getroottable](#getroottable)
    * [getstackinfos](#getstackinfos)
    * [lstrip](#lstrip)
    * [newthread](#newthread)
    * [print](#print)
    * [rstrip](#rstrip)
    * [setconsttable](#setconsttable)
    * [seterrorhandler](#seterrorhandler)
    * [setroottable](#setroottable)
    * [split](#split)
    * [strip](#strip)
    * [suspend](#suspend)
    * [type](#type)
* [Native Math](#native-math)
    * [abs](#abs)
    * [acos](#acos)
    * [asin](#asin)
    * [atan](#atan)
    * [atan2](#atan2)
    * [ceil](#ceil)
    * [cos](#cos)
    * [exp](#exp)
    * [fabs](#fabs)
    * [floor](#floor)
    * [log](#log)
    * [log10](#log10)
    * [pow](#pow)
    * [rand](#rand)
    * [srand](#srand)
    * [sin](#sin)
    * [sqrt](#sqrt)
    * [tan](#tan)
* [Math](#math)
    * [abs](#abs)
    * [absf](#absf)
    * [ceil](#ceil)
    * [floor](#floor)
    * [getAngleTo](#getangletо)
    * [max](#max)
    * [maxf](#maxf)
    * [min](#min)
    * [minf](#minf)
    * [pow](#pow)
    * [rand](#rand)
        * [rand_0](#rand_0)
        * [rand_2](#rand_2)
    * [round](#round)
    * [seedRandom](#seedrandom)
    * [seedRandomString](#seedrandomstring)
* [Tactical](#tactical]
    * [addEntityToMap](#addEntityToMap)
    * [addResource](#addResource)
    * [calculateTacticalValuesForTerrain](#calculateTacticalValuesForTerrain)
    * [clearBlockedTileHighlights](#clearBlockedTileHighlights)
    * [clearHeat](#clearHeat)
    * [clearScene](#clearScene)
    * [clearVisibility](#clearVisibility)
    * [createBlockedTileHighlights](#createBlockedTileHighlights)
    * [fillHeat](#fillHeat)
    * [fillVisibility](#fillVisibility)
    * [getCamera](#getCamera)
    * [getCasualtyRoster](#getCasualtyRoster)
    * [getEntityByID](#getEntityByID)
    * [getHighlighter](#getHighlighter)
    * [getMapSize](#getMapSize)
    * [getNavigator](#getNavigator)
    * [getRetreatRoster](#getRetreatRoster)
    * [getShaker](#getShaker)
    * [getSurvivorRoster](#getSurvivorRoster)
    * [getTemporaryRoster](#getTemporaryRoster)
    * [getTile](#getTile)
        * [getTile_1](#getTile_1)
        * [getTile_2](#getTile_2)
    * [getTileSquare](#getTileSquare)
    * [getWeather](#getWeather)
    * [isActive](#isActive)
    * [isVisible](#isVisible)
    * [loadResources](#loadResources)
    * [queryActorsInRange](#queryActorsInRange)
    * [queryTilesInRange](#queryTilesInRange)
        * [queryTilesInRange_7](#queryTilesInRange_7)
        * [queryTilesInRange_8](#queryTilesInRange_8)
    * [render](#render)
    * [resizeScene](#resizeScene)
    * [screenToTile](#screenToTile)
    * [setActive](#setActive)
    * [setAmbientColor](#setAmbientColor)
    * [setBlockedTileHighlightsVisibility](#setBlockedTileHighlightsVisibility)
    * [setTransitions](#setTransitions)
    * [spawnAttackEffect](#spawnAttackEffect)
    * [spawnEntity](#spawnEntity)
        * [spawnEntity_1](#spawnEntity_1)
        * [spawnEntity_2](#spawnEntity_2)
        * [spawnEntity_3](#spawnEntity_3)
        * [spawnEntity_4](#spawnEntity_4)
    * [spawnHeadEffect](#spawnHeadEffect)
    * [spawnIconEffect](#spawnIconEffect)
    * [spawnParticleEffect](#spawnParticleEffect)
    * [spawnPoolEffect](#spawnPoolEffect)
    * [spawnProjectileEffect](#spawnProjectileEffect)
        * [spawnProjectileEffect_8](#spawnProjectileEffect_8)
        * [spawnProjectileEffect_9](#spawnProjectileEffect_9)
    * [spawnSpriteEffect](#spawnSpriteEffect)
    * [setVisible](#setVisible)
    * [tileToWorld](#tileToWorld)
        * [tileToWorld_1](#tileToWorld_1)
        * [tileToWorld_2](#tileToWorld_2)
    * [update](#update)
    * [isValidTile](#isValidTile)
    * [isValidTileSquare](#isValidTileSquare)
    * [worldToTile](#worldToTile)

## Tactical

### queryTilesInRange
```squirrel
::Tactical.queryTilesInRange( _tile, _minDistance, _maxDistance, _emptyOnly, _friendlyFactions, _callback, _tag )
// _tile is a BB tile class instance
// _minDistance and _maxDistance are integers
// _emptyOnly is a boolean
// _friendlyFactions is an array
// _callback is a function that takes two parameters
// _tag is any data type
```
Returns null. Calls `_callback` function for all tiles which are not excluded (see below). The `_callback` function takes two parameters: the tile currently being iterated on and `_tag`.

- Tiles at a distance less than `_minDistance` or greater than `_maxDistance` from `_tile` are excluded.
- If `_emptyOnly` is true then blocked or occupied tiles are excluded.
- If `_friendlyTiles` is NOT an empty array, then tiles which are in the zone of control of any faction not in `_friendlyFactions` are excluded.

#### Overloads
There are also two other overloads of this function but they have not been used in the vanilla codebase so we do not have knowledge about them.

#### Example
The following will push all tiles within 1 and 2 distance of `myTile` to the array `tiles`:
```squirrel
local tiles = [];
::Tactical.queryTilesInRange(myTile, 1, 2, false, [], @(_t, _tag) _tag.push(_t), tiles);
```

The function can also be used in a clever way to execute some functionality for a range of tiles:
```squirrel
local function onQueryTile( _tile, _tag )
{
    if (_tile.IsOccupiedByActor)
    {
        _tile.getEntity().killSilently();
    }
}
::Tactical.queryTilesInRange(myTile, 1, 2, false, [], onQueryTile, null);
```

### queryActorsInRange
```squirrel
::Tactical.queryActorsInRange( _tile, _minDistance, _maxDistance, _callback, _tag )
// _tile is a BB tile class instance
// _minDistance and _maxDistance are integers
// _callback is a function that takes two parameters
// _tag is any data type
```
Returns null. Calls `_callback` function for all actors that are at or within `_minDistance` and `_maxDistance` of `_tile`. The `_callback` function takes two parameters: the actor currently being iterated on and `_tag`.

#### Example:
The following push all actors within 1 and 2 distance of `myTile` to the array `actors`.
```squirrel
local actors = [];
::Tactical.queryActorsInRange(myTile, 1, 2, @(_a, _tag) _tag.push(_t), actors);
```

The function can also be used in a clever way to execute some functionality for a range of actors:
```squirrel
local function onQueryActor( _actor, _tag )
{
    if (_actor.getFaction() == _tag)
        _actor.killSilently();
}
::Tactical.queryTilesInRange(myTile, 1, 2, false, [], onQueryActor, someActor.getFaction());
```

### getEntityByID
```squirrel
::Tactical.getEntityByID( _id )
// _id is an integer
```
Returns the entity whose ID is `_id`. If no such entity is found, returns null. This function can also be used on the world map.

