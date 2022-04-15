MSU adds useful functionality to various miscellaneous classes.

* [turn_sequence_bar](#turn-sequence-bar)
	* [Check active entity](#check-active-entity)
* [tactical_entity_manager](#tactical_entity_manager)
	* [Get all actors allied with a given faction](#get-all-actors-allied-with-a-given-faction)	
	* [Get all actors hostile to a given faction](#get-all-actors-hostile-to-a-given-faction)

## turn_sequence_bar
### Check active entity
```squirrel
`isActiveEntity( _entity )
// _entity is a BB object
```
Returns true if the current active entity is not null and is `_entity`.

## tactical_entity_manager
### Get all actors allied with a given faction
```squirrel
`getInstancesAlliedWithFaction( _faction )
// _faction is a BB faction
```
Returns an array containing all actors on the tactical map who are allied with `_faction`.
As opposed to the vanilla `getAllInstances` function, this function returns a new array,
therefore, any manipulation of this array is safe and does not affect the array in
the tactical_entity_manager.

### Get all actors hostile to a given faction
```squirrel
`getInstancesHostileWithFaction( _faction )
// _faction is a BB faction
```
Returns an array containing all actors on the tactical map who are allied with `_faction`.
As opposed to the vanilla `getAllInstances` function, this function returns a new array,
therefore, any manipulation of this array is safe and does not affect the array in
the tactical_entity_manager.