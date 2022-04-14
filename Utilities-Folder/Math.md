* [log2int](#log2int)
* [normalDistDensity](#normaldistdensity)
* [normalDist](#normaldist)

File path: `msu/utilities/math.nut`

### log2int
```squirrel
::MSU.Math.log2int( _num );
// _num is a float or integer
```
Returns the base 2 logarithm of `_num` floored as an int.

### normalDistDensity
```squirrel
::MSU.Math.normalDistDensity( _x, _mean, _stddev )
// _x, _mean and _stddev are floats or integers
```
Returns the probability density of `_x`
using the Normal Distribution for the provided mean value of `_mean`
and standard deviation `_stdev`.


### normalDist
```squirrel
::MSU.Math.normalDist( _x, _mean, _stdev )
// _x, _mean and _stddev are floats or integers
```
Returns the value of the Normal Distribution for `_x`
for the provided mean value of `_mean` and standard deviation `_stdev`.
