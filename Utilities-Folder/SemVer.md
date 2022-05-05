* [isSemver](#issemver)
* [getTable](#getTable)
* [compare](#compare)
* [compareStrings](#comparestrings)
* [compareWithOperator](#comparewithoperator)
* [compareStringsWithOperator](#comparestringswithoperator)
* [getVersionString](#getversionstring)
* [getShortVersionString](#getshortversionstring)

File path:  `scripts/config/msu/semver.nut`

Functions relating to semantic versioning,
used by MSU when working with mod versions.

## isSemver
```squirrel
::MSU.SemVer.isSemver( _string )
// _string is a string
```
Return `true` if `_string` is a valid semantic version.\
Returns `false` otherwise.

## getTable
```squirrel
::MSU.Semver.getTable( _version )
// _version is a string
```
`_version` must be a semver version.\
Returns a table representation of `_version`,
with separate `Version`, `PreRelease` and `Metadata` arrays as values.

## compare
```squirrel
::MSU.Semver.compare( _version1, _version2 )
// _version1 and _version2 are tables
```
`_version1` and `_version` are SemVer tables returned by [getTable](#getTable).\
Returns the equivalent of `_version1 <=> _version2` if they were integers:
Returns -1 if `_version1 < _version2`.\
Returns 1 if `_version1 > _version2`.\
Returns 0 if they are equal.

## compareStrings
```squirrel
::MSU.Semver.compareStrings( _version1, _version2 )
// _version1 and _version2 are strings
```
`_version1` and `_version2` are Semantic Version strings.\
Returns [compare](#compare) on the two versions after converting them to tables.

## compareWithOperator
```squirrel
::MSU.Semver.compareWithOperator( _version1, _operator, _version2 )
// _version1 and version2 are tables
// _operator is a string or null
```
`_version1` and `_version` are SemVer tables returned by [getTable](#getTable).\
`_operator` is one of the following symbols:
`<` `<=` `=` `null` `>=` `>`\
The function returns `_version1 _operator _version2`,
`null` is considered equivalent to `=`.

### Example
```squirrel
local table1 = ::MSU.Semver.getTable("1.0.0");
local table2 = ::MSU.Semver.getTable("1.0.2");
::logInfo(::MSU.compareWithOperator(table1, "<", table2)); // returns true
::logInfo(::MSU.compareWithOperator(table1, "=", table2)); // returns false
::logInfo(::MSU.compareWithOperator(table1, ">", table2)); // returns false
```

## compareStringsWithOperator
```squirrel
::MSU.SemVer.compareStringsWithOperator( _version1, _operator, _version2)
// _version1, _operator and _version2 are strings
```
`_version1` and `_version2` are Semantic Version strings.\
Returns [compareWithOperator](#compareWithOperator) on the two versions
after converting them to tables.

## getVersionString
```squirrel
::MSU.Semver.getVersionString( _version )
// _version is a table
```
`_version` is a table returned by [getTable](#getTable).\
Returns the string version of the Semantic Version stored in the table.

## getShortVersionString
```squirrel
::MSU.Semver.getShortVersionString( _version )
// _version is a table
```
`_version` is a table returned by [getTable](#getTable).\
Returns the string version of the Semantic Version stored in the table,
without including the prerelease and metadata portions.
