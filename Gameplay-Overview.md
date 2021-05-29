tl;dr--Squad meets C&C Renegade

# Gameplay

When a round begins, as usual, players will volunteer to be a Squad Leader, or the Commander of their team. All other players will simply join a squad. 

Each team starts with a headquarters with a command room. After the Commander is selected by vote, the Commander is teleported to the command room.

Commanders can use a terminal to get an overhead "RTS" view of the battlefield. From a UI, they can construct buildings and vehicles, select Squad Leaders to give them orders, and attack enemies with commander abilities (air strike, artillery barrage, etc). Each team has a Headquarters that stores "construction" and "ammo" credits used for these tasks. Defensive squads can also use these credits create deployables (sandbags, machine gun emplacements, etc) near the Headquarters.

Credits can be earned by using a Logistics truck to collect resources on the map, and bringing them back to your base.

Both teams must attack the other base while defending their own. The first team to destroy the enemy headquarters (or breach it and destroy the SATCOM terminal) wins.

# Collecting Resources

Resource gathering is like doing a "logi run" in reverse. Logistics trucks start empty and players take them to shipping depots throughout the map. 
Logis collect resources and bring them back to the main base.

# Base Structures

Teams start off with a headquarters. Each Commander can build a number of additional base structures. In a first iteration of this mod, each team will be able to build:

* **Barracks:** Players can use this as a spawn point and rearm
* **Vehicle Factory:** Allows players to purchase vehicles
* **Automated Base Defense:** Anti-infantry defenses that must be destroyed with vehicles and other anti-armor. This must actually be working before game testing!
* **Powerplant:** Needed to power base defenses. If a base has insufficient power, vehicle purchases will be more expensive.
* **Passive Income:** Allows a slow trickle of build and ammo credits.

The Commander building style resembles the Soviet team from Red Alert 3: You click on a button, which will activate a building preview that follows your mouse. The preview turns green when the placement is valid, and red when something is in the way. When the Commander left clicks, a construction zone (not the building) appears. The construction zone has lower health than the normal building. Build/ammo credits will then be withdrawn at a steady rate until the building is complete. At which point the building is functional and upgraded to full health. During construction, spawning additional building (construction zones) should be disabled.

# Winning the Game
In a first iteration, you will technically be able to enter and exit HQ and get to the command room. There are no blast doors to destroy. With automatic base defenses (that give out a team-wide “Enemy Unit Sighted” announcement) will give plenty of notice. If needed, a team-wide "Headquarters breached" announcement could also be implemented. Finally, if games are ending too quickly, blast doors could be added after all.

You win by destroying the HQ. You can also win the game by entering the HQ and destroying the SATCOM control terminal.

# Issues with Imperium Gameplay that this is addressing

These features would provide a good foundation for a complete game loop. From here, this project could be forked into something else as people see fit, or people could add custom factions. Follow the fun. However, as-is, this gameplay offers solutions to a few problems noted with Imperium gameplay.

* Imperium has a high learning curve for Squad players. In a first iteration, some elements should be cut, or made to resemble vanilla Squad. Many of these features can still be added on top of this existing framework. For example:
  * Instead of blast doors, let SLs build HESCOS and existing deployables in the main base. This also gives defensive squads something to do in the beginning of the game. Blast doors could always be added later as a feature or forked project, and they would be much less necessary if there were functional automatic base defenses.
  * Harvesting requires explanation unless you have played C&C, Starcraft, etc. -- Collecting resources should build on the existing logi run mechanic (but in reverse)
  * Don’t include Forward Outpost Vehicles (FOVs / deployable spawn trucks). Players already know how logi trucks and FOBs work. Undeploying your FOV also destroyed every deployable attached to it, with no warning to the player. FOVs could always be added later as a feature or forked project. 
  * Combining separate “build” and “ammo” credits into a generic “credit” could actually end up being more confusing to Squad players. Keeping them separated is also necessary for using the existing FOB / Ammo crate system.
  * Get rid of spawning directly on SL. This feature could always be added later as a forked project. While I personally like this feature, it was buggy in Imperium and the UI did not make it obvious when a Commander Spawn was available.
* Teams can never lose by simply never electing a Commander (though, there were plans to automatically end the round if a team goes without Commander for x seconds). The game would also “forget” who the commander was and killing them would not end the round. While this was a bug, it should still be noted that tracking the destruction of a couple Unreal “Actors” that aren’t children of existing Squad classes will be easier to implement without bugs.
* After increasing rounds from 60 to 90 minutes, most rounds would still end in a draw. Rounds would end in a draw even when one team destroyed more blast doors.

