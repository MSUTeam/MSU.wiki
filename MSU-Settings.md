* [Description](#description)
* [Settings](#settings)
	* [ExpandedSkillTooltips](#expandedskilltooltips)
	* [ExpandedItemTooltips](#expandeditemtooltips)

## Description
Some features of MSU, such as [ItemType names](Items#create-a-new-item-type) and skill [DamageType names](Damage-Type#create-a-new-damage-type) only appear in tooltips if certain MSU [settings](mod-settings) are enabled. Therefore, if your mod depends on this information, you should require that the respective setting be enabled using the [requireSettingValue](Mod-Settings#requireSettingValue) function.

## Settings

### ExpandedSkillTooltips
Enables showing of [[Damage Type]] in skill tooltips and allows [[Affordability Preview]] to work in skill tooltips. This setting is disabled by default.
```squirrel
<Mod>.ModSettings.requireSettingValue(::getModSetting("mod_msu", "ExpandedSkillTooltips"), true);
```

### ExpandedItemTooltips
Enables showing of [Item Type](Items#item-types) in item tooltips. This setting is disabled by default.
```squirrel
<Mod>.ModSettings.requireSettingValue(::getModSetting("mod_msu", "ExpandedItemTooltips"), true);
```
