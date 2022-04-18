* [Description](#description)
* [Settings](#settings)
	* [ExpandedSkillTooltips](#expandedskilltooltips)
	* [ExpandedItemTooltips](#expandeditemtooltips)

## Description
Some features of MSU, such as [ItemType names](Items#create-a-new-item-type) and skill [DamageType names](Damage-Type#create-a-new-damage-type) only appear in tooltips if certain MSU [settings](mod-settings) are enabled. Therefore, if your mod depends on this information, you should [enable](mod-settings#set-value) the setting and [lock](mod-settings#lockingunlocking) it to prevent it from getting disabled.

## Settings

### ExpandedSkillTooltips
```squirrel
local setting = ::MSU.getMod("mod_msu").ModSettings.getSetting("ExpandedSkillTooltips");
setting.set(true);
setting.lock("Locked by xyz mod for xyz reason");
```
This setting enables showing of [[Damage Type]] in skill tooltips and allows [[Affordability Preview]] to work in skill tooltips.

### ExpandedItemTooltips
```squirrel
local setting = ::MSU.getMod("mod_msu").ModSettings.getSetting("ExpandedItemTooltips");
setting.set(true);
setting.lock("Locked by xyz mod for xyz reason");
```
This setting enables showing of [Item Type](Items#item-types) in item tooltips.
