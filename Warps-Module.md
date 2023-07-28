# Commands
The main module command name can be changed in the `SunLight/commands.yml`. By default it's `warps`.  
Also, you can create a shortcut for each sub-command in that config.

**[]** - Optional, **<>** - Required

* `/warps [help]` - List of all module commands.
* `/warps list [player]` - Open Warps GUI.
* `/warps delete <warp>` - Delete specified warp.
* `/warps create <warp>` - Create warp at your location.
* `/warps teleport <warp> [player]` - Teleport to a specified warp.
* `/warps resetcooldown <warp> [player] [-s]` - Reset [player's] warp cooldown.
* `/warps setcooldown <warp> <amount> [player] [-s]` - Set [player's] warp cooldown.

# Permissions
* `sunlight.warps.*` - Full access to Warps module.
    * `sunlight.warps.warp.*` - Access to all warps.
        * `sunlight.warps.warp.[warpId]` - Access to specified warp.
    * `sunlight.warps.command.*` - Access to all Warps commands.
        * `sunlight.warps.command.warps` - Access to **/warps** command (without sub-commands).
            * `sunlight.warps.command.warps.list` - Access to **/warps list** command.
            * `sunlight.warps.command.warps.list.others` - Access to **/warps list** command on other players.
            * `sunlight.warps.command.warps.delete` - Access to **/warps delete** command.
            * `sunlight.warps.command.warps.delete.others` - Access to **/warps delete** command on other's warps.
            * `sunlight.warps.command.warps.create` - Access to **/warps create** command.
            * `sunlight.warps.command.warps.create.others` - Access to **/warps create** command on other's warps (relocate them).
            * `sunlight.warps.command.warps.teleport` - Access to **/warps telport** command.
            * `sunlight.warps.command.warps.teleport.others` - Access to **/warps telport** command on other players.
            * `sunlight.warps.command.warps.resetcooldown` - Access to the **/warps resetcooldown** command.
            * `sunlight.warps.command.warps.setcooldown` - Access to the **/warps setcooldown** command.
    * `sunlight.warps.editor.*` - Access to all Warps Editor features.
        * `sunlight.warps.editor.others` - Allows to edit other's warps.
        * `sunlight.warps.editor.visit.cost` - Access to **Visit Cost** feature in editor.
        * `sunlight.warps.editor.visit.cooldown` - Access to **Visit Cooldown** feature in editor.
        * `sunlight.warps.editor.visit.times` - Access to **Visit Times** feature in editor.
        * `sunlight.warps.editor.command.shortcut` - Access to **Command Shortcut** feature in editor.
        * `sunlight.warps.editor.type` - Access to **Warp Type** feature in editor.
        * `sunlight.warps.editor.permission` - Access to **Permission Requirement** feature in editor.
    * `sunlight.warps.bypass.*` - Bypasses all Warps module restrictions.
        * `sunlight.warps.bypass.description.size` - Bypasses warp description size limit.
        * `sunlight.warps.bypass.creation.safe` - Bypasses 'safe' location check on warp creation.
        * `sunlight.warps.bypass.creation.world` - Bypasses world check on warp creation.
        * `sunlight.warps.bypass.visit.cost` - Bypasses warp's visit cost setting.
        * `sunlight.warps.bypass.visit.time` - Bypasses warp's visit times setting.
        * `sunlight.warps.bypass.visit.cooldown` - Bypasses warp's visit cooldown setting.