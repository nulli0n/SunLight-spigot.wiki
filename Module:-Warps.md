# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/warp (warpId)/warp [player] [warpId] | Teleport on specified warp. | No | sunlight.warps.cmd.warpsunlight.warps.cmd.warp.others
/setwarp [warpId] | Create new warp. | Yes | sunlight.warps.cmd.setwarp
/deletewarp [warpId] | Deletes warp. | No | sunlight.warps.cmd.deletewarpsunlight.cmd.warps.deletewarp.others
/warpeditor | Opens warp editor. | Yes | sunlight.warps.cmd.warpeditor

# Permissions

    sunlight.warps - Full access to Warps module.
        sunlight.warps.warp.[warpId] - Access to certain warp.
        sunlight.warps.cmd - Access to all Warps commands.
            sunlight.warps.cmd.setwarp - Access to /setwarp command.
            sunlight.warps.cmd.warp - Access to /warp command.
            sunlight.warps.cmd.warp.others - Access to /warp command on other players.
            sunlight.warps.cmd.deletewarp - Access to /deletewarp command.
            sunlight.warps.cmd.deletewarp.others - Access to /deletewarp command on other player warps.
            sunlight.warps.cmd.warpeditor - Access to /warpeditor command.
        sunlight.warps.editor - Access to all warp editor features.
            sunlight.warps.editor.others - Allows to edit other player warps.
            sunlight.warps.editor.teleport.cost - Allows to set warp teleport cost.
        sunlight.warps.bypass - Bypass all Warps restrictions.
            sunlight.warps.bypass.editor.description.limit - Bypass warp description limits.
            sunlight.warps.bypass.teleport.cost - Bypass warp teleport cost.
            sunlight.warps.bypass.teleport.unsafe - Bypass teleport to unsafe warp locations.
