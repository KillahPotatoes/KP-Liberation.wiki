This FAQ section will be expanded depending on upcoming frequently asked questions.

## Overview
* [How can I enable full zeus?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#how-can-i-enable-full-zeus)
* [Why do I spawn on the spawn island with no functions?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#why-do-i-spawn-on-the-spawn-island-with-no-functions)
* [Why there are no enemies spawning at the sectors?](https://github.com/Wyqer/kp_liberation/wiki/EN:FAQ#why-there-are-no-enemies-spawning-at-the-sectors)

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

### Why do I spawn on the spawn island with no functions?
This happens if you've edited a preset or something for example and missed a `,` or placed one too much in one of the arrays.

Have a look at your edits again and make sure that after every element of an array is a `,` and after the last element of an array isn't a `,`.

Something like:

    array = [
        "classname1",
        "classname2",
        "classname3"
    ];

### Why there are no enemies spawning at the sectors?
No enemy spawn will occur, when you've not loaded the needed mods for the preset or preconfigured mission you've chosen.

So make sure the server and all clients have the needed mods loaded. The needed mods for the preconfigured missions can be seen everywhere, where you can get the missionfiles. And in the presets there is always a comment at the beginning which mods are needed for that preset.