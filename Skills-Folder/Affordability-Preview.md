* [Description](#description)
* [onAffordablePreview](#onAffordablePreview)
* [modifyPreviewField](#modifyPreviewField)
* [modifyPreviewProperty](#modifyPreviewProperty)
* [addPreviewApplicableFunction](#addPreviewApplicableFunction)
* [Example](#example)

## Description

Thanks to the flexibility of the [base values saving](skill-base-values) feature in MSU, it is possible to implement skills which incrementally modify the Action Point and Fatigue costs of skills based on their usage. For example, let's imagine a case where every use of the Thrust skill reduces the Fatigue Cost of the next Thrust attack by 15% or each tile moved reduces the Action Point cost of the next attack by 1.

While this is implementable in code, this leads to an issue: while the player is previewing the use of a skill, or a movement, the UI updates the affordability prediction of the skills. For example if a skill costs 6 AP, and if the player is moving 2 tiles, this will reduce the AP cost of the skill to 4, but after having completed the move the player will be left with 4 AP, even though the skill will be affordable, the UI will predict the skill to be not affordable as it assumes that the skill costs 6 AP. Only after having completed the move will the UI update properly as the skill's cost is reduced to 4 AP at that time. This is highly misleading for the player. MSU solves this problem by allowing you to specify in such skills how they should modify the affordability preview.

![preview2](https://user-images.githubusercontent.com/55047920/163661185-48792d67-cff5-42c7-b43a-964e59dcc988.png)
![preview3](https://user-images.githubusercontent.com/55047920/163661187-e4ab0e33-ec81-4bbe-8617-57da377053a1.png)

### onAffordablePreview
```squirrel
function onAffordablePreview( _skill, _movementTile )
// _skill is a BB object
// _movementTIle is a C++ tile object
```
While a player is previewing the use of a skill, the previewed skill will be passed as `_skill` and `_movementTile` will be null. While the player is previewing a movement, the furthest possible tile that is affordable to be moved to in the currently attempted movement is passed as `_movementTile` and `_skill`  will be null.

This function is called for all skills whenever a preview is initiated as long as the `ExpandedSkillTooltips` [MSU Setting](msu-settings) is enabled. You can use this function to modify the affordability preview of skills.

### modifyPreviewField
```squirrel
<skill>.modifyPreviewField( _field, _currChange, _newChange, _multiplicative )
// _field is a string that is a key in the m table of <skill>
// _currChange should be an integer, float or boolean
// _newChange should be an integer, float or boolean
// _multiplicative is a boolean
```
This function can be used during [onAffordablePreview](#onAffordablePreview) of any skill to modify the value of `_field` in the `m` table of `<skill>` while viewing the predicted affordability of `<skill>`. It is entirely the modder's responsibility to provide the correctly calculated values for `_currChange` and `_newChange`. The former should be the value of the `_field` as modified by this skill currently and the latter is the value that should be after having completed the previewed action. If `_multiplicative` is true then the changes are applied multiplicatively, otherwise additively.

### modifyPreviewProperty
```squirrel
<skill>.modifyPreviewProperty( _field, _currChange, _newChange, _multiplicative )
// _field is a string that is a key in ::Const.CharacterProperties
// _currChange should be an integer, float or boolean
// _newChange should be an integer, float or boolean
// _multiplicative is a boolean
```
This function can be used during [onAffordablePreview](#onAffordablePreview) of any skill to modify the value of `_field` in the `CurrentProperties` of the character while viewing the predicted affordability of `<skill>`. It is entirely the modder's responsibility to provide the correctly calculated values for `_currChange` and `_newChange`. The former should be the value of the `_field` as modified by this skill currently and the latter is the value that should be after having completed the previewed action. If `_multiplicative` is true then the changes are applied multiplicatively, otherwise additively.

### addPreviewApplicableFunction
```squirrel
::MSU.Skills.addPreviewApplicableFunction( _name )
// _name is a string which is the name of a function in skill.nut
```
Makes this function subject to MSU's affordability preview modifications. This is essential, for example, for mods which may want to add new kinds of affordability calculation functions e.g. `<skill>.isAffordableBasedOnMana()` etc.

### Example
Let's say we have a perk called MSU-Assault which reduces the Action Point cost of every melee attack skill by 1 and Fatigue cost by 10% for every 2 tiles moved. However, upon using a skill, the bonus should be reset. In order to apply these changes to the affordability preview of such skills, we write the following code in the MSU-Assault script:
```squirrel
function onAffordablePreview ( _skill, _movementTile )
{
    if (_movementTile != null) // i.e. the character is previewing a movement
    {
        local predictedBonus = _movementTile.getDistanceTo(this.m.StartingTile) / 2;
        local currBonus = this.getContainer().getActor().getTile().getDistanceTo(this.m.StartingTile) / 2;

        if (predictedBonus - currBonus > 0)
        {
            foreach (skill in this.getContainer().getAllSkillsOfType(::Const.SkillType.Active))
            {
                if (skill.isAttack() && !skill.isRanged())
                {
                    // Note how currBonus and predictedBonus are passed as negatives
                    // because the "change" they do is that they reduce the ActionPointCost
                    skill.modifyPreviewField("ActionPointCost", -currBonus, -predictedBonus, false);
                    skill.modifyPreviewField("FatigueCostMult", 1 - currBonus * 0.1, 1 - predictedBonus * 0.1, true);
                }
            }
        }
    }

    if (_skill != null) // i.e. the character is previewing a skill usage
    {
        local currBonus = this.getContainer().getActor().getTile().getDistanceTo(this.m.StartingTile) / 2;
        if (currBonus > 0)
        {
            foreach (skill in this.getContainer().getAllSkillsOfType(::Const.SkillType.Active))
            {
                if (skill.isAttack() && !skill.isRanged())
                {
                    skill.modifyPreviewField("ActionPointCost", -currBonus, 0, false);
                    skill.modifyPreviewField("FatigueCostMult", 1 - currBonus * 0.1, 1, true);
                }
            }
        }
    }
}
```
![previewcost](https://user-images.githubusercontent.com/55047920/163661102-c090e19c-5da2-4e1d-bcd6-6fb5822b6669.png)