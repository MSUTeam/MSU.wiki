## Injuries 🟢
MSU adds a system to exclude certain sets of injuries from certain entities easily. MSU comes with the following sets of injuries built-in (only include vanilla injuries):
- Hand
- Arm
- Foot
- Leg
- Face
- Head

### Creating a new set of excluded injuries or expanding an existing set
`this.Const.Injury.ExcludedInjuries.add( _name, _injuries, _include = [] )`

`_name` is a string that will become a key in the `this.Const.Injury.ExcludedInjuries` table. `_injuries` is an array containing skill IDs of injuries. `_include` is an array of slots from the `this.Const.Injury.ExcludedInjuries` table.

Creates an entry in the `this.Const.Injury.ExcludedInjuries` table with `_name` as key and `{ Injuries = _injuries, Include = _include }` as value. The slots passed in the `_include` array must already exist.

If the key `_name` already exists in `this.Const.Injury.ExcludedInjuries` then its associated `Injuries` and `Include` are expanded to include `_injuries` and `_include`.

#### Example
```
this.Const.Injury.ExcludedInjuries.add(
    “Hand”,
    [
        “injury.fractured_hand”,
        “injury.crushed_finger”
    ]
);

this.Const.Injury.ExcludedInjuries.add(
    “Arm”, 
    [
        “injury.fractured_elbow”
    ],
    [
        this.Const.Injury.ExcludedInjuries.Hand
    ]
);
```

### Getting a set of excluded injuries
`this.Const.Injury.ExcludedInjuries.get( _injuries )`

`_injuries` is a slot in the `this.Const.Injury.ExcludedInjuries` table.

Returns an array including the skill IDs of all the injuries associated with that slot. The array is expanded using the all the sets of injuries defined in the associated `Include` of that set.

#### Example
```
this.Const.Injury.ExcludedInjuries.add(
    “Hand”,
    [
        “injury.fractured_hand”,
        “injury.crushed_finger”
    ]
);

this.Const.Injury.ExcludedInjuries.add(
    “Arm”, 
    [
        “injury.fractured_elbow”
    ],
    [
        this.Const.Injury.ExcludedInjuries.Hand
    ]
);

local result = this.Const.Injury.ExcludedInjuries.get(this.Const.Injury.ExcludedInjuries.Arm);
```
In this example `result` will be equal to `["injury.fractured_elbow", “injury.fractured_hand”, “injury.crushed_finger”]`.

### Adding excluded injuries to actors
`<actor>.addExcludedInjuries( _injuries )`

`_injuries` is a slot in the `this.Const.Injury.ExcludedInjuries` table.

Uses the `this.Const.Injury.ExcludedInjuries.get` function using the passed parameter and adds the entries in the returned array to the `this.m.ExcludedInjuries` array of `<actor>`. Entries already present in `this.m.ExcludedInjuries` are not duplicated.

#### Example
In order to prevent Serpents from gaining Arm related injuries, hook the `onInit` function of serpent and add the following line of code:
```
this.addExcludedInjuries(this.Const.Injury.ExcludedInjuries.Arm);
```