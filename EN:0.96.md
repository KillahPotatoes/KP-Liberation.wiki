## Overview of tentative ideas for KP Liberation 0.96 (Strategic Overhaul Release)
This isn't a finished "planned features" list and may also be expanded in the next few weeks. Basically it's also no "all which is written here will be in 96 for sure" list, it is more the result of my own brainstorming of ideas and thoughts about improving the mission in a way I personally would appreciate. As I'm generally a "one man army" concerning the coding etc. the development will also take time to finish the 0.96 version (as I've said before). Personally I would expect there could maybe be a "finished 0.96" at the end of September.

You can be sure that I'll provide for each "finished functionality" an experimental pbo, so you can hunt bugs, test it, make suggestions and may also be able to contribute something you would like, so the same procedure as before. :) We (you... and you... also you behind there... and I) will see together how this will behave concerning balance, bugs, stability and performance and we'll see what we can really finish until September and what will be postponed to another version. Basically I want all of it in Liberation but we've to see if it's possible, suitable and how much time it would take to implement.

Also with this list you will have an idea of my thoughts, so you can build upon that concerning suggestions without suggesting something to which I can only say "I've already planned this" in reply. ^^

Well then... let's get started with that list:

*Last updated: 5th July 2017*

### Intel
* Generate intel points via observation of enemy movements or positions.
* Generate intel points via hiring civilian informants.
* Generate intel points via interactions with the local population or guerrilla forces.

### Enemy awareness and strength
* Split the awareness into two values -> enemy strength and awareness.
* Strength will indicate how many assets and men the enemy could send into battle etc.
* Awareness will indicate how much the enemy will see a threat in your progress or actions and if he should react to your action.
* Strength should be lowered by taking bases or interrupting enemy supply lines. It should be raised over time via some kind of "the enemy can still reinforce through that way" or something similar.
* Awareness should basically still be the "actual awareness" concerning raising and lowering.
* So basically awareness will indicate how often the enemy would perform any actions against the players and the strength would indicate how many vehicles and men they would be able to send for each action.

### Enemy behaviour and capabilities
* FOBs should be "unknown" to the enemy after they're established.
* The enemy should send some kind of recon team or may be informed by civilians about blufor FOBs and/or capabilities (resource count, amount of air building, etc.).
* Battlegroups should only spawn at enemy bases and not "somewhere in the open". I think this could bring more strategic gameplay, as you can plan how to cut off enemy reinforcements or battlegroups via ambushes on possible routes etc.
* If you enter enemy radio tower areas they should "know about your presence" (like the players do with blufor RTs) and may react on these approaches.
* The targets of the enemy should be evaluated on the resource count and the distance to opfor sectors. Concerning FOBs it should be also important how many vehicles and "air buildings" are there to evaluate the value of a target.
* There should be no "endless" source of reinforcements for the enemy. Moreover he should have some caps of men, light vehicles, armed vehicles, helicopters, etc. depending on his strength and the caps will be reset after every 3 hours for example.
* Maybe a kind of "high value" enemy instalment at airfields or seaports, which influence these cap reset timer, the enemy capability caps or the enemy strength value in some way.
* More roaming or patrolling enemies in enemy territory, depending on their awareness.
* If playing with the logistics system there will be the possibility that the enemy will perform an ambush on these convoys, depending on the distance to his territory, which will create a time critical task for the players.
* Possibility of enemy mortar sites. These wouldn't fire via normal ArmA behaviour (that would be too OP I guess), but via a script for that.
* Enemy airspace shouldn't be that save anymore as it is at the moment. Still thinking about a suitable AA mechanic inside enemy airspace which would make it more dangerous but not impossible for "behind enemy lines" approaches.

### Guerilla faction
* Adding the guerrilla faction, which can be able to hold own sectors during the game.
* Really just a thought at the moment and I can't promise in any way at the moment that this will make it in to 96 (but I planning it in general): making that faction also playable with 8 player slots.
* At the start the faction won't be very present and more a roaming nomad behaviour.
* If the guerilla will turn against the enemy, they will rarely start to capture sectors on their own.
* You can give the guerilla forces during midgame also sectors, which will increase their strength. But it'll also strengthen a possible enemy if they'll turn against you.
* If they capture sectors on their own, you can also demand these sectors from them. This action will have a negative effect on your reputation.

### Civilian reputation
* A new value will be implemented: Civilian Reputation.
* This value will indicate if the locals are appreciating your efforts or if they don't want you in the area.
* It's positively affected by taking and holding sectors, doing side missions which belong to civilian help, general progression during the campaign, etc.
* It's negatively affected by killing civilians, destroying civil buildings, destroying or stealing civil vehicles, losing sectors to the enemy, etc.
* Range will be from -100 to 100.
* From -25 to 25 it means a neutral state to the player.
* From -50 to -25 it should be possible that civilians could pick up weapons from the ground and shoot at players, inform the enemy about blufor movements or guerrillas may be placing IEDs in blufor territory.
* From 25 to 50 it should be possible to recruit a kind of informant from the civilian sectors. This will create some intel points (which have to be collected from him) and also possible (but rare) time critical tasks like defend or free the informant.
* From -75 to -50 the guerrilla forces will start to help the enemy at sector defense or joining his battlegroups with some men and light vehicles.
* From 50 to 75 the guerrilla forces will sometimes defend blufor sectors if they are under attack and rarely could join blufor attacks on enemy sectors. Side missions to strengthen the guerrilla forces will be available.
* From -100 to -75 they will also start attacking on their own, so the player has some kind of two enemies against him. Also they can ambush and attack roaming players everywhere in blufor territory, lay IEDs more frequently, etc.
* From 75 to 100 they do the opposite. They'll start attacking the enemy on their own, try to intercept enemy reinforcements, may guard logistic convoys (defend them if they're ambushed by the enemy), provide the player with intel about the enemy.

### Sidemissions
* I don't want to implement much "randomness" to the general sidemission types, as this would lower the "planning possibility" for the players.
* So I think about sidemissions types which have to be started and paid with intel like:
    * Destroy enemy Installments (FOBs, etc.)
    * Ambush enemy movements (convoys, etc.)
    * Support local population (supply deliveries, rescue prisoners, evacuate/defend loyal civilians, etc.)
    * Support guerilla forces, if you've a high enough reputation (weapon deliveries, vehicle deliveries, help defending a guerilla camp, etc.)
* Also there should be random time critical sidemissions beside of the "enemy is attacking sector or fob" events like:
    * `Type` -> `What happen if you don't finish it`
    * Ambushed convoy -> could loose a logistic convoy and the ressources
    * Hired informant needs help -> loose the informant and some reputation
    * Enemy Recon Team spotted -> Enemy could gather information about FOB positions etc.
    * Guerilla forces need medical assistance -> could lower their strength and you loose reputation
* I guess there could be some more in the end, but basically I don't want to add these "automatic missions" more rarely and for sure depending on reputation, enemy strength and awareness etc.
* Reason is, that Liberation should keep the focus on planning and a "progress like the players want" and not transform to a "random mission generator" playstyle, where the mission "always" tells the player what he should do now. Hope you all know what I mean.
* At the moment the Sidemissions are very static beside of the location. As already suggested, I'll add more randomization inside the mission types itself concerning enemy strength and type of assets. Even some "random events" which could happen during a sidemission. SondreBrakken made a good suggestions which equals my thoughts basically: https://github.com/Wyqer/kp_liberation/issues/7#issuecomment-311935640