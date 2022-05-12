* [log2int](#log2int)
* [normalDist](#normaldist)
* [normalDistNorm](#normalDistNorm)
* [randf](#randf)

File path: `scripts/config/msu/math.nut`

### log2int
```squirrel
::MSU.Math.log2int( _num );
// _num is a float or integer
```
Returns the base 2 logarithm of `_num` floored as an int.

### normalDist
```squirrel
::MSU.Math.normalDist( _x, _mean, _std )
// _x, _mean and _std are floats or integers
```
Returns the value of the Normal Distribution for `_x`
for the provided mean value of `_mean` and standard deviation `_std`.

### normalDistNorm
```squirrel
::MSU.Math.normalDistNorm( _x, _mean, _std )
// _x, _mean and _std are floats or integers
```
Returns the normalized (divide by maximum) value of the Normal Distribution 
for `_x` for the provided mean value of `_mean`
and standard deviation `_std`.

### randf
```squirrel
::MSU.Math.randf( _min, _max )
// _min and _max are floats
```
Returns a random float between `_min` and `_max`,
inclusive of both.
