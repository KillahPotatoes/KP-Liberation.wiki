## Liberation Devkit

The Liberation Devkit mission.sqm contains all needed markers etc. to create a new Liberation map. In this article I'll explain for what each object is needed and what you've to do with them.

### Content of the Devkit
![Liberation Devkit Content](https://www.killahpotatoes.de/images/arma/libdevkitcontent.png)

### Group 1
Spawn grasscutters for the basic mission functionalities.

#### startbase
Spawnpoint for players if they spawn at the startbase (on the Freedom for example). Also the camera target for the first flyby of the intro cinematic.

#### huronspawn
Spawnpoint for the Huron transport helicopter.

#### base_boxspawn
Spawnpoint for the first FOB container at campaign start.

#### littlebird_0
Spawnpoints for the starting Little Birds. You can copy paste this one after you placed it to create multiple spawnpoints. So if you want to provide 3 Little Birds at the start you place three of them via copy/paste. Just ensure, that they're then named `littlebird_0`, `littlebird_1` and `littlebird_2` (which will happen automaticly if you copy/paste the 0 one)

#### boat_0
Same like the littlebird_0 spawnpoint, but for the boats at start. You don't have to place it if you don't want to have boats at the start, then just delete it or don't place it on your map.

### Group 2
Mod specific things

#### Medical Building for ACE
This building has the variable declaration for the medical facility attribute in its init line. Place that building at the starting point to provide ACE players a place where they can heal their friends (if they play with the provided userconfig from our community). You can also use a medic tent or similar which may fit better in your setting. Then you have to copy the code from the init to the new building.

### Group 3
Basic map markers

#### startbase_marker
Place this marker at your starting base for the players.

#### huronmarker
This marker should be placed near the huronspawn. It will adjust automaticly at mission start, but placing it directly near the spawn will avoid a weird "jumping marker" at mission start.

### Group 4
Invisible and very important markers

#### ghost_spot
At this invisible marker the "preview objects" will spawn during building etc. So you should place it somewhere where players wouldn't see it and on a nearly flat ground. Mostly it's placed near the spawn area (group 6) just outside the trigger zones at a suitable position.

#### opfor_airspawn
At this point are spawning the enemy air vehicles which may come as reinforcements etc.. You should (via copy/paste) place about 8 - 10 of them on the map. Common places are at the edges of the map and about 2 - 3 on each side. You should keep a "safety distance" in the area of the startbase of about 3 - 4km. Just have a look at the finished map to get the idea maybe.

#### opfor_point
These are some kind of the "annoying part". With this markers you set positions where secondary missions, battlegroups, reinforcements and also "preplaced start FOBs" will be placed. So you will have to place around 100 - 150 of them mostly all across the map. Keep in mind when placing them, that they should be on flat terrain with about 50x50 size as there will be also spawn the enemy FOB templates for FOB hunting. It should be best to have a look at finished maps to get a feeling where and how many you should place around your map.

### Group 5
Sector map markers

#### tower
With this markers you define where the Radio Towers will spawn. At each marker position there will spawn a Radio Tower inGame, so no need to have a look for towers on the map. I've provided also a area marker in the devkit which shows the range of the radio towers for showing enemy map markers and also provide reinforcement capabilities to sectors within the Radio Tower range. Personally I place the "range help markers" around the map, so they cover all terrain and the ranges of the towers will overlap sometimes. Also keeping some capitals in a overlapping area of 2 - 3 towers, so that players can't cut the capital sector from any reinforcements by only taking one tower. After I've placed the "help markers" I copy the tower marker to the clipboard, delete a help marker and set via paste a tower marker directly on the center of the deleted help marker.

#### military
Markers for the military bases which are also lock certain vehicles. Place them on military camps which are preplaced on the map first. You should have at least 20 military sectors on the map to have enough for the locked vehicles. If there aren't enough military sites on the map you could place some basic custom structures via the editor and place the military marker there.