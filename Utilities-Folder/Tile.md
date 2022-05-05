* [canResurrectOnTile](#canresurrectontile)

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
