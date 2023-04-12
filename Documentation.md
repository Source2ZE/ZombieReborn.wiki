This is a small writeup of how to use the various features in Zombie:Reborn.

***
## RespawnToggle
* In previous iterations of Zombie:Reloaded, "Repeat Killer" would automatically detect the ending of the map and disable respawning, this however caused a lot of false positives. In Zombie:Reborn, we have left it up to the mappers to decide when the plugin should stop zombie respawning.
* Alongside the trigger_hurt for the nuke, or the mappers preferred method of ending the round, they will need to fire an additional output to a logic_relay Zombie:Reborn creates with the targetname "zr_toggle_respawn" (such as seen below):

![image](https://user-images.githubusercontent.com/47224085/231277918-4bdc8c52-30eb-4231-9746-8c8a61608469.png)

_It will appear as an invalid output, but it will work on a live server._

***
## Convars
* zr_infect_spawn_type - (default 1) | The spawn type for MotherZombies (0 - Crowdspawn, 1 - Teleport to spawn)
* zr_infect_spawn_time_min - (default 15) | The minimum time in which MotherZombies can spawn after roundstart in seconds
* zr_infect_spawn_time_max - (default 15) | The maximum time in which MotherZombies can spawn after roundstart in seconds
* zr_infect_spawn_mz_ratio - (default 7) | The ratio of all players to MotherZombies to be spawned
* zr_infect_spawn_mz_min_count - (default 2) | The minimum number of MotherZombies that can be spawned
* zr_knockback_scale - (default 5) | Global knockback scale applied to all weapons

_Default values are shipped, but they can be easily changed_

***
## Config files
### weapons.cfg
* In this file, you can specify the knockback per weapon, which is multiplied by the existing global knockback scale.
* We package some default knockback values, such as below, but these can be changed at ease

![image](https://user-images.githubusercontent.com/47224085/231470137-00beea0f-c236-44ff-987c-d508ad46105f.png)

### playerclass.cfg
* This file allows you to edit the "classes" as previously seen in Zombie:Reloaded. It is a significantly more flexible approach, allowing inheritence from the default class.
* Each team has a base class, Humans and Zombies, several properties can be edited in each "Base" class, alongside other variations of the "Base" class (for different models, health values, etc.)
* Multiple models are allowed per class/subclass, where if multiple are specified, one will be chosen at random per player

![image](https://user-images.githubusercontent.com/47224085/231471307-4e06f890-942c-49ed-95f0-781727d7a7f7.png)

* We have several properties that can be applied to both Humans and Zombies

![image](https://user-images.githubusercontent.com/47224085/231471723-119d65e3-491d-4df8-b223-c3edb45b116b.png)


* And some properties that _should_ only be applied to Zombies, but it is not limited to only Zombies

![image](https://user-images.githubusercontent.com/47224085/231471966-a38a8fa7-c293-4d87-bf44-060dfa49e2d6.png)

* Alongside that, we apply a default MotherZombie class to all those who are picked to be the first infected

![image](https://user-images.githubusercontent.com/47224085/231472257-2c3afe91-1a0a-4ce4-8844-cd44e13a7b6c.png)


_All of these values can be easily edited, the .cfg files can be found in cfg/zr/_

***