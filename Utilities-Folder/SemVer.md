* [isSemver](#issemver)
* [getTable](#getTable)
* [compare](#compare)
* [compareVersionWithOperator](#compareversionwithoperator)
* [compareMajorVersionWithOperator](#comparemajorversionwithoperator)
* [compareMinorVersionWithOperator](#compareminorversionwithoperator)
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
Returns the equivalent of `_version1 <=> _version2` if they were integers:\
Returns -1 if `_version1 < _version2`.\
Returns 1 if `_version1 > _version2`.\
Returns 0 if they are equal.

## compareVersionWithOperator
```squirrel
::MSU.Semver.compareVersionWithOperator( _version1, _operator, _version2 )
// _version1 and version2 are tables or strings
// _operator is a string or null
```
`_version1` and `_version` are either SemVer tables returned by [getTable](#getTable),
or Semantic Version strings.\
`_operator` is one of the following symbols:
`<` `<=` `=` `null` `>=` `>`\
The function returns `_version1 _operator _version2`,
`null` is considered equivalent to `=`.

### Example
```squirrel
local table1 = ::MSU.Semver.getTable("1.0.0");
local table2 = ::MSU.Semver.getTable("1.0.2");
::logInfo(::MSU.compareVersionWithOperator(table1, "<", table2)); // prints true
::logInfo(::MSU.compareVersionWithOperator(table1, "=", table2)); // prints false
::logInfo(::MSU.compareVersionWithOperator(table1, ">", table2)); // prints false
```

## compareMajorVersionWithOperator
```squirrel
::MSU.Semver.compareMajorVersionWithOperator( _version1, _operator, _version2 )
// _version1 and version2 are tables or strings
// _operator is a string or null
```
`_version1` and `_version` are either SemVer tables returned by [getTable](#getTable),
or Semantic Version strings.\
`_operator` is one of the following symbols:
`<` `<=` `=` `null` `>=` `>`\
The function compares the MAJOR sections of the Semantic Versions
and returns true or false depending on the operator.

## compareMinorVersionWithOperator
```squirrel
::MSU.Semver.compareMinorVersionWithOperator( _version1, _operator, _version2 )
// _version1 and version2 are tables or strings
// _operator is a string or null
```
`_version1` and `_version` are either SemVer tables returned by [getTable](#getTable),
or Semantic Version strings.\
`_operator` is one of the following symbols:
`<` `<=` `=` `null` `>=` `>`\
The function compares the MAJOR and MINOR sections of the Semantic Versions
and returns true or false depending on the operator.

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
