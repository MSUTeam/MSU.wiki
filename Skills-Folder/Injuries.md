* [Create/Expand a Set of Excluded Injuries](#createexpand-a-set-of-excluded-injuries)
* [Get a set of Excluded Injuries](#get-a-set-of-excluded-injuries)
* [Add Excluded Injuries to Actor](#add-excluded-injuries-to-actor)

MSU adds a system to exclude certain sets of injuries from certain entities easily.
MSU comes with the following sets of injuries built-in
(only include vanilla injuries):
- Hand
- Arm
- Foot
- Leg
- Face
- Head

### Create/Expand a Set of Excluded Injuries
```squirrel
::Const.Injury.ExcludedInjuries.add( _name, _injuries, _include = null )
// _name is a string
// _injuries and _include are arrays
```
`_name` will become a key in `::Const.Injury.ExcludedInjuries`.\
`_injuries` contains skillIDs of injuries to add.\
`_include` contains keys in `::Const.Injury.ExcludedInjuries`.
If `_include` is null then it defaults to an empty array.

Creates an entry in the `::Const.Injury.ExcludedInjuries` table
with `_name` as key and `{ Injuries = _injuries, Include = _include }` as value.
The slots passed in the `_include` array must already exist.

If the key `_name` already exists in `::Const.Injury.ExcludedInjuries`
then its associated `Injuries` and `Include` are expanded
to include `_injuries` and `_include`.

#### Example
```squirrel
::Const.Injury.ExcludedInjuries.add(
    “Hand”,
    [
        “injury.fractured_hand”,
        “injury.crushed_finger”
    ]
);

::Const.Injury.ExcludedInjuries.add(
    “Arm”, 
    [
        “injury.fractured_elbow”
    ],
    [
        ::Const.Injury.ExcludedInjuries.Hand
    ]
);
```

### Get a Set of Excluded Injuries
```squirrel
::Const.Injury.ExcludedInjuries.get( _injuries )
// _injuries is a key in ::Const.Injury.ExcludedInjuries
```

Returns an array containing the skill IDs of all the injuries associated with that slot.
The array is expanded using the all the sets of injuries
defined in the associated `Include` of that set.

#### Example
```squirrel
::Const.Injury.ExcludedInjuries.add(
    “Hand”,
    [
        “injury.fractured_hand”,
        “injury.crushed_finger”
    ]
);

::Const.Injury.ExcludedInjuries.add(
    “Arm”, 
    [
        “injury.fractured_elbow”
    ],
    [
        ::Const.Injury.ExcludedInjuries.Hand
    ]
);

local result = ::Const.Injury.ExcludedInjuries.get(::Const.Injury.ExcludedInjuries.Arm);
```
In this example `result` will be equal to `["injury.fractured_elbow", “injury.fractured_hand”, “injury.crushed_finger”]`.

### Add Excluded Injuries to Actor
```squirrel
<actor>.addExcludedInjuries( _injuries )
// _injuries is a key in ::Const.Injury.ExcludedInjuries
```
Adds all the injuries returned from `::Const.Injury.ExcludedInjuries.get(injuries)`
to the `this.m.ExcludedInjuries` array of `<actor>`.
Entries already present in `this.m.ExcludedInjuries` are not duplicated.

#### Example
In order to prevent Serpents from gaining Arm related injuries, hook the `onInit` function of serpent and add the following line of code:
```squirrel
this.addExcludedInjuries(::Const.Injury.ExcludedInjuries.Arm);
```
