This FAQ section will be expanded depending on upcoming frequently asked questions.

## Overview
* [How can I build my FOBs closer to sectors?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#how-can-i-build-my-fobs-closer-to-sectors)
* [How can I enable full zeus?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#how-can-i-enable-full-zeus)
* [Parameters set correctly but non-medics can't revive with medikit?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#parameters-set-correctly-but-non-medics-cant-revive-with-medikit)
* [Why can I don't make changes to the parameters in the lobby?](https://github.com/Wyqer/kp_liberation/wiki/EN%3AFAQ/_edit#why-can-i-dont-make-changes-to-the-parameters-in-the-lobby)
* [Why do I spawn on the spawn island with no functions?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#why-do-i-spawn-on-the-spawn-island-with-no-functions)
* [Why there are no enemies spawning at the sectors?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#why-there-are-no-enemies-spawning-at-the-sectors)

### How can I build my FOBs closer to sectors?
**Warning: There is no promise that this won't cause bugs, because it's not the intended gameplay mechanic.**

Open (with a text editor such as Notepad):

`scripts\client\build\do_build_fob.sqf`

and change this line (line 8 at writing this):

`_minsectordist = GRLIB_capture_size + GRLIB_fob_range;`

to:

`_minsectordist = X;`

where "X" is the minimum distance from the sector marker.

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)

### How can I enable full zeus?
open the mission.sqm

search for:

    property="ModuleCurator_F_Addons";
    expression="_this setVariable ['Addons',_value,true];";
    class Value
    {
        class data
        {
          class type
          {
            type[]=
            {
              "SCALAR"
            };
          };
          value=0;
        };
    };

change

    value=0;

to

    value=3;

in \scripts\server\game\zeus_synchro.sqf change:

    _zgm  setCuratorCoef ["edit", -1e8];
    _zgm  setCuratorCoef ["place", -1e8];
    _zgm  setCuratorCoef ["synchronize", 0];
    _zgm  setCuratorCoef ["delete", 0];
    _zgm  setCuratorCoef ["destroy", -1e8];

to:

    _zgm  setCuratorCoef ["edit", 0];
    _zgm  setCuratorCoef ["place", 0];
    _zgm  setCuratorCoef ["synchronize", 0];
    _zgm  setCuratorCoef ["delete", 0];
    _zgm  setCuratorCoef ["destroy", 0];

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)

### Parameters set correctly but non-medics can't revive with Medikit?
This is a BI fault, not Liberation - A minor conflict in parameter settings really. If you set the required trait to 0 (none) and the required items to 1 (medikit) you're probably confused as to why non-medic roles still only see the "medikit is required" dialogue when aiming at your downed ally, even with a medikit in your backpack. Annoying huh! The only way around this is to set the required item to 2 (first aid kit / medikit) and then your non-medic roles will be able to revive but only if they have a first aid kit available (and it will be used up also). Note: Medics will still be able to revive with medikits!

As an example to the smaller communities:

    Revive Mode = Enabled for all players
    Revive Duration = 8
    Required Trait = None
    Required Trait: Medic Speed Multiplier = 2x
    Require Item = First Aid Kit / Medikit
    Incapacitation Mode = Basic
    Bleed Out Duration = 180
    Force Respawn Duration = 8

Would be that everyone can revive. Non-medic roles take 8 seconds to revive and need a First Aid Kit (will be removed on use) where medics take only 4 seconds and can use a Medikit (not removed on use). You will bleed out in 180 seconds if incapacitated and left to die and it will take 8 seconds of holding the space key to force a respawn.

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)

### Why can I don't make changes to the parameters in the lobby?
The parameters will be locked if the mission is already started. This is a normal and logic behaviour as the parameters are read as soon as the game starts and can't be edited afterwards, as the game already depend on the settings. You can only edit the parameters inside the MP lobby if nobody passed the lobby already. Also starting a server with the `-autoInit` parameter will cause that the mission directly starts and don't wait for players to pass the lobby.

Also only a logged in admin can change the parameters inside the lobby.

So to edit the parameters make sure you don't start with `-autoInit`, nobody proceed further than the lobby and you're logged in as server admin.

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)

### Why do I spawn on the spawn island with no functions?
This happens if you've edited a preset or something for example and missed a `,` or placed one too much in one of the arrays.

Have a look at your edits again and make sure that after every element of an array is a `,` and after the last element of an array isn't a `,`.

Something like:

    array = [
        "classname1",
        "classname2",
        "classname3"
    ];

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)

### Why there are no enemies spawning at the sectors?
No enemy spawn will occur, when you've not loaded the needed mods for the preset or preconfigured mission you've chosen.

So make sure the server and all clients have the needed mods loaded. The needed mods for the preconfigured missions can be seen everywhere, where you can get the missionfiles. And in the presets there is always a comment at the beginning which mods are needed for that preset.

[Top](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#overview)