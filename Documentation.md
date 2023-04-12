This is a small writeup of how to use the various features in Zombie:Reborn.

***
### Respawn Toggle
* In previous iterations of Zombie:Reloaded, "Repeat Killer" would automatically detect the ending of the map and disable respawning, this however caused a lot of false positives. In Zombie:Reborn, we have left it up to the mappers to decide when the plugin should stop zombie respawning.
* Alongside the trigger_hurt for the nuke, or the mappers preferred method of ending the round, they will need to fire an additional output to a logic_relay Zombie:Reborn creates with the targetname "zr_toggle_respawn" (such as seen below):

![image](https://user-images.githubusercontent.com/47224085/231277918-4bdc8c52-30eb-4231-9746-8c8a61608469.png)

_It will appear as an invalid output, but it will work on a live server._

***
### Convars
* zr_infect_spawn_type - The spawn type for MotherZombies (0 - Crowdspawn, 1 - Teleport to spawn)
* zr_infect_spawn_time_min - The minimum time in which MotherZombies can spawn after roundstart
* zr_infect_spawn_time_max - The maximum time in which MotherZombies can spawn after roundstart
* zr_infect_spawn_mz_ratio - The ratio of all players to MotherZombies to be spawned
* zr_infect_spawn_mz_min_count - The minimum number of MotherZombies that can be spawned
* zr_knockback_scale - Global knockback scale

***