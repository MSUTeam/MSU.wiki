* [color](#color)
* [colorRed](#colorRed)
* [colorGreen](#colorGreen)
* [colorPositive](#colorPositive)
* [colorNegative](#colorNegative)

File path: `msu/utils/text.nut`

Functions related to manipulating text e.g. in tooltips.

### color
```squirrel
::MSU.Text.color( _color, _string );
// _color and _string are strings
```
`_color` must be a hexadecimal color string e.g. `#ffffff`. `_string` is the string which should be colored.

### colorRed
```squirrel
::MSU.Text.colorRed( _string );
// _string is a string
```
Returns `_string` colored red.

### colorGreen
```squirrel
::MSU.Text.colorGreen( _string );
// _string is a string
```
Returns `_string` colored green.

### colorPositive
```squirrel
::MSU.Text.colorPositive( _string );
// _string is a string
```
Returns `_string` colored using the vanilla `::Const.UI.Color.PositiveValue`.

### colorNegative
```squirrel
::MSU.Text.colorNegative( _string );
// _string is a string
```
Returns `_string` colored using the vanilla `::Const.UI.Color.NegativeValue`.
