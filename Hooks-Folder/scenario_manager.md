* [Description](#description)

## Description
The hooked file is `scripts/scenarios/scenario_manager.nut`.

The purpose of this hook is to change the scenarios themselves. Specifically, `onUpdateLevel` of each scenario is hooked to call `onUpdateLevel` on the `skill_container` of the brother.
