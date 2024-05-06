* [canResurrectOnTile](#canresurrectontile)
* [getNeighbors](#getNeighbors)
* [getNeighbor](#getNeighbor)
* [getRandomNeighbor](#getRandomNeighbor)

File path: `scripts/config/msu/tile.nut`

### canResurrectOnTile
```squirrel
::MSU.Tile.canResurrectOnTile( _tile, _force = false)
// _tile is a Battle Brother tile table
// _force is a boolean
```
Returns `true` if there is a corpse on the tile and,
it can be resurrected or if `_force` is set to true.\
Returns `false` otherwise.

This function can be hooked by mods to add additional functionality.

### getNeighbors
```squirrel
::MSU.Tile.getNeighbors( _tile, _function = null )
// _tile is a Battle Brother tile instance
// _function is a function that takes a single parameter (tile) and must return a boolean
```
Iterates on all tiles adjacent to `_tile` and calls `_function` on each. Returns an array containing the tiles for which `_function` returned `true`.

### getNeighbor
```squirrel
::MSU.Tile.getNeighbor( _tile, _function = null )
// _tile is a Battle Brother tile instance
// _function is a function that takes a single parameter (tile) and must return a boolean
```
Iterates on all tiles adjacent to `_tile`, starting north and going clockwise and returns the first tile for which `_function` returns `true`.

### getNeighbor
```squirrel
::MSU.Tile.getNeighbor( _tile, _function = null )
// _tile is a Battle Brother tile instance
// _function is a function that takes a single parameter (tile) and must return a boolean
```
Iterates on all tiles adjacent to `_tile` and calls `_function` on each. Returns a random tile chosen from the tiles for which `_function` returned `true`.
