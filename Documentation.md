This is a small writeup of how to use the various features in Zombie:Reborn.

***
## RespawnToggle
* In previous iterations of Zombie:Reloaded, "Repeat Killer" would automatically detect the ending of the map and disable respawning, this however caused a lot of false positives. In Zombie:Reborn, we have left it up to the mappers to decide when the plugin should stop zombie respawning
* Alongside the trigger_hurt for the nuke, or the mappers preferred method of ending the round, they will need to fire an additional output to a logic_relay Zombie:Reborn creates with the targetname "zr_toggle_respawn" (such as seen below):

![image](https://user-images.githubusercontent.com/47224085/231277918-4bdc8c52-30eb-4231-9746-8c8a61608469.png)

_It will appear as an invalid output, but it will work on a live server_

***
## Convars
* `zr_infect_spawn_type` (default 1) | The spawn type for MotherZombies (0 - Crowdspawn, 1 - Teleport to spawn)
* `zr_infect_spawn_time_min` (default 15) | The minimum time in which MotherZombies can spawn after roundstart in seconds
* `zr_infect_spawn_time_max` (default 15) | The maximum time in which MotherZombies can spawn after roundstart in seconds
* `zr_infect_spawn_mz_ratio` (default 7) | The ratio of all players to MotherZombies to be spawned
* `zr_infect_spawn_mz_min_count` (default 2) | The minimum number of MotherZombies that can be spawned
* `zr_knockback_scale` (default 5) | Global knockback scale applied to all weapons

_Default values are shipped, but they can be easily changed_

***
## Config files
### MapConfigs
* Essentially the same as in Zombie:Reborn, create a cfg file (inside cfg/zr/mapcfgs/) with the exact mapname and everything inside the file will be executed on map start

### weapons.cfg
* In this file, you can specify the knockback per weapon, which is multiplied by the existing global knockback scale
* We package some default knockback values, such as below, but these can be changed at ease

```
"hegrenade"
{
	"knockback" = 3.0
}
"inferno" // molotov and incgrenade knockback
{
	"knockback" = 5.0
}
```

### playerclass.cfg
* This file allows you to edit the "classes" as previously seen in Zombie:Reloaded. It is a significantly more flexible approach, allowing inheritence from the default class
* Each team has a base class, Humans and Zombies, several properties can be edited in each "Base" class, alongside other variations of the "Base" class (for different models, health values, etc.)
* Alongside that, we apply a default MotherZombie class to all those who are picked to be the first infected
* Multiple models are allowed per class/subclass, where if multiple are specified, one will be chosen at random per player

```
"model"
{
	1 = "characters/models/ctm_swat/ctm_swat_variante.vmdl"
	2 = "characters/models/ctm_swat/ctm_swat_variantf.vmdl"
	3 = "characters/models/ctm_swat/ctm_swat_varianth.vmdl"
	...
}
```

* We have several properties that can be applied to both Humans and Zombies

```
"health" = 100
"speed" = 1.0
"scale" = 1.0
"gravity" = 1.0
"color" = {
	r = 255
	g = 255
	b = 255
}
```

* And some properties that _should_ only be applied to Zombies, but it is not limited to that class

```
"health_regen_count" = 250
"health_regen_interval" = 5
```

_All of these values can be easily edited, the .cfg files can be found in cfg/zr/_

***