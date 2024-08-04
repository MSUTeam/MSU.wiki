* [color](#color)
* [colorRed](#colorRed)
* [colorGreen](#colorGreen)
* [colorPositive](#colorPositive)
* [colorNegative](#colorNegative)
* [colorDamage](#colorDamage)

File path: `msu/utils/text.nut`

Functions related to manipulating text e.g. in tooltips.

### color
```squirrel
::MSU.Text.color( _color, _string );
// _color and _string are strings
```
`_color` must either be a hexadecimal color string, e.g. `#ffffff`, or one of the following keywords:  
`red green blue orange yellow black white brown gray silver purple maroon fushsia lime olive navy teal aqua`  
`_string` is the string which should be colored.  
This is equivalent to calling `::Const.UI.getColorized(_string, _color)`.  As such, the element will be wrapped by the following [BBCode](https://en.wikipedia.org/wiki/BBCode) expression: `[color = _color]_string[/color]`. In JS, the expression will then be transformed into a `span` element with the `color` being passed as the CSS `color` style value.

### colorRed
```squirrel
::MSU.Text.colorRed( _string );
// _string is a string
```
Returns `_string` colored red (`::MSU.Text.Color.Red` with hex `#8f1e1e`).

### colorGreen
```squirrel
::MSU.Text.colorGreen( _string );
// _string is a string
```
Returns `_string` colored green (`::MSU.Text.Color.Green` with hex `#135213`).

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

### colorDamage
```squirrel
::MSU.Text.colorNegative( _string );
// _string is a string
```
Returns `_string` colored using the vanilla `::Const.UI.Color.DamageValue`.
