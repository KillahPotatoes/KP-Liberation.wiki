The following files contain things which you may want to edit to your own likings or the preferences of your group.

### kp_liberation_config.sqf
In this file you'll find all the general settings from the FOB range, production interval, fuel consumption, etc.

Also you set the unit preset and arsenal preset here. The reason because it's here and not a parameter is, that this has to be in general always the same setting during a playthrough to prevent any issues. There are small exceptions, but just set it at the start of your campaign and don't change it unless you wipe or win the campaign to be safe.

All config values are explained with comments, so you should be able to easily understand everything and know for what it's important.

### arsenal_presets\custom.sqf
If you don't want to use a blacklisted arsenal or the items you would want to blacklist are much more than the remaining available ones, you should use a whitelist instead. If you set `KP_liberation_arsenal = 1;` in the `kp_liberation_config.sqf` this would be the file where you can enter the classnames of the items you want to be available in the virtual arsenal.

Keep in mind that you don't need to create a preset if you play with mods or something. If you stick to the blacklist method the mission will automaticly crawl through all mods and add all items from the mods to the virtual arsenal, if they're not entered in the blacklist array. So it adapts fully automaticly to the used mods.

### presets\custom.sqf
If you've chosen `KP_liberation_preset = 0;` you can edit this file as you like. You can edit what's in the build menu, what kind of soldiers are on your side, what soldiers and vehicles are on the enemy side, which vehicles should be locked by bases and even the appearance of the civilians.

You can surely also edit the other files in the presets folder if you've chosen the rhs preset for example, then you can also edit the rhs.sqf.

As always you'll find comments on each area or line with information about what you can edit there.

### whitelist.sqf
There you can enter a clan tag, steamIDs or even names to whitelist people for the commander slot. It's all explained inside via comments. But you've to ensure to enable the whitelist mission parameter.