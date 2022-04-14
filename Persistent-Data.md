* [Description](#description)
* [Mod Settings and Keybinds](#mod-settings-and-keybinds)
* [Writing commands](#writing-commands)
    * [writeToLog](#writeToLog)
    * [String ID](#string-id)
* [Reading commands](#reading-commands)
    * [loadFile](#loadFile)
    * [loadAllFiles](#loadAllFiles)
* [Example](#example)

## Description
Persistent Data refers to data
that the modder and users wish to retain between between campaigns.
This includes [[Mod Settings]] and [[Keybinds]], 
but can be extended to other mod functionality as well.
For example, 
the user of [Plan your Perks](https://www.nexusmods.com/battlebrothers/mods/452)
might want to keep his planned builds between campaigns.
It relies on [BBParser](https://github.com/MSUTeam/BBParser)
to read through the log.html file 
and find specific commands.
Parsed commands will be saved in a `Battle Brothers\data\mod_config\<modID>\<fileID>.nut` file.
For example: `Battle Brothers\data\mod_config\mod_msu\ModSetting.nut`

## Mod Settings and Keybinds
The [[Mod Settings]] and [[Keybinds]] systems are integrated with PersistentData.
If a Mod Setting or Keybind is changed,
a command will automatically be printed to the log.
This will include the ID of the mod the setting belongs to.

## Writing commands
#### writeToLog
```squirrel
<Mod>.PersistentData.writeToLog( _fileID, _payload )
```
With this function, 
the modder can instruct the PersistentDataSystem 
to write a command to the log.
`_fileID` is a string variable.
`_payload` can be either a string, 
or an array of variables that will be transformed to strings.

`_fileID` can be any string. 
It refers to the type of command.
It is used to identify commands 
for the purpose of [reading](#reading-commands) them, 
as well as for instructing BBParser to treat the command in a specific way.

At this time, BBParser recognizes the following fileIDs:
* `ModSetting`: Used automatically by the [[Mod Settings]] system.
* `Keybind`: Used automatically by the [[Keybinds]] system.
* `String` / `*`: Any ID that is not one of the above is treated as a String ID.

#### String ID
The `String` ID takes either one `_payload` argument of type string, 
or an array of values of types `string, boolean, integer, float` that will be transformed to string.
By default, any string setting will overwrite the settings file of that type.
This will avoid the settings file filling up with functionally equivalent commands.

To demonstrate, here is a possible command:
```squirrel
<Mod>.PersistentData.writeToLog("Greeting", "this.logInfo('Welcome to my mod!')")
```
When this setting is being [read](#reading-commands), 
it will print 'Welcome to my mod!' to the log.
Should you then add another command,
such as
```squirrel
<Mod>.PersistentData.writeToLog("Greeting", "this.logInfo('Goodbye!');")
```
then only 'Goodbye!' will print to the log.
To overwrite this behaviour, 
add `:APPEND` to the `_settingID`:
```squirrel
<Mod>.PersistentData.writeToLog("Greeting:APPEND", "this.logInfo('Welcome to my mod!');")
<Mod>.PersistentData.writeToLog("Greeting:APPEND", "this.logInfo('Goodbye!');")
```
Now, both strings will be printed.
`:APPEND` will be removed from the ID.

If you pass an array for `_payload`, each entry will be added to the file with a linebreak inbetween.
```squirrel
<Mod>.PersistentData.writeToLog("Test", ["array", "of", "strings"]);
```
will translate to
```
array
of
strings
```

## Reading commands
Every command can only be read and executed once per game start.
This is a limitation of the `include()` function 
that is used to read and execute the files. 

#### loadSetting
```squirrel
<Mod>.PersistentData.loadSetting( _fileID )
```
This will load and execute the file with the ID `_fileID` belonging to your mod.

#### loadAllSettings
```squirrel
<Mod>.PersistentData.loadAllSettings()
```
This will load and execute every file belonging to your mod.

## Example
```squirrel
// this will write the command to the log
myMod.PersistentData.writeToLog("VerboseMode", "this.Const.AI.VerboseMode = true;");

// this will read and execute the command with ID `VerboseMode`
myMod.PersistentData.loadSetting("VerboseMode");
// VerboseMode will now be set to 'true'
```