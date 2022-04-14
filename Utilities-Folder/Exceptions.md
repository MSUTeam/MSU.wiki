* [KeyNotFound](#keynotfound)
* [NotConnected](#notconnected)
* [AlreadyInState](#alreadyinstate)
* [InvalidValue](#invalidvalue)
* [InvalidType](#invalidtype)
* [DuplicateKey](#duplicatekey)

File path: `msu/utilities/exceptions.nut`

MSU defines some exceptions to be thrown when appropriate,
these are used widely within the MSU codebase
to make it easier to debug issues in implementations.

These are all functions in the table `::MSU.Exception`
and accept a single argument
which is then converted to a string via `.tostring()`
and printed in the exception's text.

### <a name=keynotfound>`KeyNotFound( _key )`</a>
Thrown when attempting to access a value of a table/instance
when the key doesn't exist.

### <a name=notconnected>`NotConnected( _screen = "" )`</a>
Thrown by a `ui_screen` if attempting to interact with a JSHandle
that hasn't been initialized yet.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### <a name=alreadyinstate>`AlreadyInState( _screen = "" )`</a>
Thrown by a `ui_screen` if attempting to show a screen that is already shown
or hide a screen that is already hidden.
Vanilla fails silently in these situations which can be undesirable
when trying to debug a mod.

### <a name=invalidvalue>`InvalidValue( _string = "" )`</a>
Thrown when the type of a passed argument is correct
but its value is unacceptable.

### <a name=invalidtype>`InvalidType( _string = "" )`</a>
Thrown when the type of a passed argument doesn't match
the type expected by the function.

### <a name=duplicatekey>`DuplicateKey( _key )`</a>
Thrown when trying to add a value to a table at a key
that already has a value assigned to it,
and the table is designed to rely on a single assignment to a key.
