# 🎟 Plugin Events

### Homes
- **PlayerHomeCreateEvent** - Called when player is about to create/override a home. _Cancellable_.
- **PlayerHomeRemoveEvent** - Called when player removed a home.
- **PlayerHomeTeleportEvent** - Called when player is about to teleport to a home (not called for 'force' teleports). __Cancellable__.

### Spawns
- **PlayerSpawnTeleportEvent** - Called when player is about to teleport to a spawn (not called for 'force' teleports). __Cancellable__.

### Warps
- **PlayerWarpTeleportEvent** - Called when player is about to teleport to a warp (not called for 'force' teleports). __Cancellable__.