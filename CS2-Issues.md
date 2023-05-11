# This is a list of current CS2 issues that we'd like Valve to fix:

## Critical or security-related
* `LoadKeyValues()` vscript function can load a file from anywhere on the disk by using `..`, rather than being restricted to the game filesystem.

## High priority for mappers / community servers
* [`sv_downloadurl`](https://developer.valvesoftware.com/wiki/Sv_downloadurl) does not exist, nor any sort of downloadtable, this means we cannot use FastDL which is vital for maps and version control (the Steam Workshop sadly is not sufficient enough as is for community servers).
* There is currently no way to edit the properties of existing entities: The [`AddOutput`](https://developer.valvesoftware.com/wiki/AddOutput) hammer output does not support keyvalues, and there is no vscript API to do the same (like `__KeyValueFromInt` in Source1).
* The `player_chat` game event does not fire when players send chat messages.
* The [`game_ui`](https://developer.valvesoftware.com/wiki/game_ui), [`player_speedmod`](https://developer.valvesoftware.com/wiki/player_speedmod), [`game_score`](https://developer.valvesoftware.com/wiki/game_score), and [`game_money`](https://developer.valvesoftware.com/wiki/game_money) entities are missing with seemingly no equivalent available as hammer entities or in the vscript API.
* Attempting to pick up a weapon placed in a map or spawned via vscript will hit an assert in the client that exits the game.
* If any player on a server is underwater, the underwater sound is played to everyone regardless of whether they're in water.
* ([Video](https://streamable.com/jivyr2)) A player's ground velocity is always clamped to the max speed of their weapon, this clamp was added to CS:GO's `CGameMovement::WalkMove`. As a result, pushing players on the ground via triggers is severely limited which hurts various modes such as zombies and surf/bhop. This used to be remedied via a plugin that patches out the clamp but a replicated cvar would be ideal to enable prediction.
* ([Video](https://streamable.com/z147wr)) Players get stuck on moving objects if they touch them from the sides (i.e. standing on top of them is fine).
* ([Video](https://streamable.com/kt3jwq)) Players lose movement prediction while standing on an object that is moving downwards.
* ([Video](https://streamable.com/8jbwgr)) The edges of sloped surfaces can often stop players, as if there is protruding geometry.
* ([Video](https://streamable.com/lfrnn5)) Players ducking or unducking inside a trigger will re-touch it, firing `OnEndTouch` and `OnStartTouch` in the process.
* ([Video](https://streamable.com/hgtf6r)) Players become unable to swim up if they touch the ground underwater.

[Map with the above issues](https://github.com/Source2ZE/ZombieReborn/files/11365324/issues_map.zip)

## Medium priority for mappers / community servers
* [`ambient_generic`](https://developer.valvesoftware.com/wiki/Ambient_generic) Volume control is broken, and will only play defined sound events, rather than a raw .mp3/.wav file as in Source1.
* Both the [`game_text`](https://developer.valvesoftware.com/wiki/game_text) entity and `UTIL_MessageText` in the vscript API do not work, possibly due to the removal of vgui elements.
* The `IgniteLifetime` hammer input (which was used to burn players) no longer works when fired via vscript, and it seemingly crashes the client if fired using `ent_fire`.
* `UserIDToControllerHScript` has an off-by-one error (needing to add 1 to the input ID) and occasionally does not work at all.
* Entities don't remove their allocated `EntityNames` string when killed, even when the entity is part of a template with name fixup enabled. This can cause an overflow after many rounds on an entity-heavy map.
* There is currently no flashlight or any equivalent available to players.
* HUD health does not properly show more than 3 digits.
* `sv_autobunnyhopping 1` does not function correctly
## Minor inconveniences
* HTML formatting is broken in center hud message when displayed using `ScriptPrintMessageCenter`.
* Firing `KillHierarchy` at a player pawn crashes the server. It should behave like `Kill` and kick the player instead.
* The [`game_round_end`](https://developer.valvesoftware.com/wiki/game_round_end) entity is missing.
* Missing monitor shader for `info_offscreen_panorama_texture`, and missing [`info_offscreen_movie_texture`](https://developer.valvesoftware.com/wiki/Info_offscreen_movie_texture) entity.
* Volumetric fog seemingly does not work at all.
* Right-clicking the ingame console and selecting "Save to log" will error out due to a missing panorama resource.