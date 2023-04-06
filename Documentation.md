This is a small writeup of how to use the various features in Zombie:Reborn.

***
### Repeat Killer
* In previous iterations of Zombie:Reloaded, "Repeat Killer" would automatically detect the ending of the map and disable respawning, this however caused a lot of false positives. In Zombie:Reborn, we have left it up to the mappers to decide when the plugin should stop zombie respawning.
* Alongside the trigger_hurt for the nuke, or the mappers preferred method of ending the round, they will need to fire an additional output to a logic_relay Zombie:Reborn creates with the targetname "zr_toggle_repeatkiller" (such as seen below):

![image](https://user-images.githubusercontent.com/47224085/230257894-30f6bb8c-6c86-4d77-86b0-7eea81a92f60.png)

_It will appear as an invalid output, but it will work on a live server._

***
