# Misc 🟢
MSU adds useful functionality to various miscellaneous classes.

## `turn_sequence_bar`
### Getting the active entity
`isActiveEntity( _entity )`

Returns true if the current active entity is not null and is `_entity`.

## `tactical_entity_manager`
### Getting all actors allied with a given faction
`getInstancesAlliedWithFaction( _faction )`

Returns an array containing all actors on the tactical map who are allied with `_faction`.

### Getting all actors hostile to a given faction
`getInstancesHostileWithFaction( _faction )`

Returns an array containing all actors on the tactical map who are hostile to `_faction`.