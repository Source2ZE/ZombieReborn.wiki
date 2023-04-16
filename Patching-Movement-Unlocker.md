# DO NOT RUN ANY OF THIS WITHOUT `-insecure`, YOU WILL RISK A VAC BAN

## What is this?

Both CS:GO and the private CS:2 test add an additional clamp to player move velocity, unlike other source titles like CS:S. This means that players will not be pushed when certain maps or game modes apply velocity, e.g. pushes on Surf ramps or when applying knock back force on zombies. The current solution, using [Sourcemod plugins](https://forums.alliedmods.net/showthread.php?t=255298), has been to remove the clamping altogether. The patch below is a workaround in CS:2, overriding server.dll to disable the clamping. Given that this is crucial for community game modes like Surf, KZ, and Zombie Escape, the ideal way going forward would be that Valve provides a server cvar.

## Working Movement Unlocked patch on CS:2

Long term we'll need Valve to implement a cvar, or in the worst case some plugin system to implement this patch at runtime as currently happens in CS:GO. For now:
- Patch `\x0F\x28\xC3\xF3\x0F\x59\xE3\xF3\x0F\x59\x47\x34\xF3\x0F\x59\x5F\x38\xF3\x0F\x11\x47\x34\xF3\x0F\x11\x67\x30\xF3\x0F\x11\x5F\x38` as all NOP (`\x90`) in server.dll

**OR**
- Patch the first byte of `\x76\x2A\xF2\x0F\x10\x57\x30` to `\xEB` (alternate method by xen that skips some more instructions)

We're not uploading any pre-patched .dll here just to avoid problems with this & mismatched game versions, if you can patch you should know what you're doing.

If either of these signatures break in the future, we can find WalkMove (or whatever they named it in Source 2) again by:
- Finding the xref to the `sv_accelerate` string, finding the sv_accelerate unk RegisterConvar stores into and checking xrefs to it ![](https://cdn.discordapp.com/attachments/1088140213496328195/1089736667205738566/image.png)
![](https://cdn.discordapp.com/attachments/1088140213496328195/1089736799913529384/image.png)
- Finding one of the xrefs to the `FullWalkMovePreMove` string, WalkMove is the second call after one of the xrefs that appears twice in the same function ![](https://cdn.discordapp.com/attachments/256806394462732288/1089794019946664006/image.png)