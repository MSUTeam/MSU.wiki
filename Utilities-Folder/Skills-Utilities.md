* [addEvent](#addEvent)
* [addPreviewApplicableFunction](#addPreviewApplicableFunction)

File path: `msu/utilities/skills.nut`

This page is about Skills Utilities in the `::MSU.Skills` namespace. For detailed features related to **skills modding** see the [[Skills]] page.

### addEvent
```squirrel
::MSU.Skills.addEvent( _name, _function = null, _update = true, _aliveOnly = false )
// _name is a string
// _function is a function
// _update is a boolean
// _aliveOnly is a boolean
```
The above code will create a new event function in `skill.nut` and `skill_container.nut` with the name of `_name`. For details and an example, see [creating a new skill event](new-onxyz-functions#create-a-new-skill-event).

### addPreviewApplicableFunction
```squirrel
::MSU.Skills.addPreviewApplicableFunction( _name )
// _name is a string which is the name of a function in skill.nut
```
Makes this function subject to MSU's affordability preview modifications. This is essential, for example, for mods which may want to add new kinds of affordability calculation functions e.g. `<skill>.isAffordableBasedOnMana()` etc. See [[Affordability Preview]] for details and an example.
