MSU adds a variety of systems
all of which are interacted with using a [[Mod]] object
and its addons. Systems are accessed from a mod object using `<Mod>.SystemName`.

Currently MSU adds the following systems:
### [[Debug]]
Adds improved debugging functionality allowing the modder to leave
debugging code in their released mod and turn it on/off programmatically
or with user input
### [[Keybinds]]
Allows a mod to easily add a user-configurable function
to be run when a user presses a specific key-combination.

### [[Mod Settings]]
A save-compatible, automated way
of managing and displaying player-configurable mod settings.

### [[Serialization]]
Adds an easy way for a modder to handle serialization changes
across different mod versions.

### [[Tooltips]]
Adds an easy way for a modder to add UI tooltips.

### [[Persistent Data]]
Adds a way to store mod data across saves
with the use of [BBParser](https://github.com/MSUTeam/BBParser) 
developed by the MSU Team ([TaroEld](https://www.github.com/TaroEld)).
