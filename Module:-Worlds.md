# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/worldmanager create [world] | Create a new world. | Yes | sunlight.worlds.cmd.worldmanager.create
/worldmanager delete [world] | Delete created world. | No | sunlight.worlds.cmd.worldmanager.delete
/worldmanager load [world] | Load specified world. | No | sunlight.worlds.cmd.worldmanager.load
/worldmanager unload [world] | Unload specified world. | No | sunlight.worlds.cmd.worldmanager.unload
/worldmanager editor | Open world editor. | Yes | sunlight.worlds.cmd.worldmanager.editor
/goto [world] | Teleport to specified world. | Yes | sunlight.worlds.cmd.goto
/move [player] [world] | Teleport player to specified world. | No | sunlight.worlds.cmd.move

# Permissions

    sunlight.worlds - Full access to Worlds module.
        sunlight.worlds.cmd - Access to all Worlds commands.
            sunlight.worlds.cmd.goto - Access to /goto command.
            sunlight.worlds.cmd.move - Access to /move command.
            sunlight.worlds.cmd.worldmanager.create - Access to /worldmanager create command.
            sunlight.worlds.cmd.worldmanager.delete - Access to /worldmanager delete command.
            sunlight.worlds.cmd.worldmanager.load - Access to /worldmanager load command.
            sunlight.worlds.cmd.worldmanager.unload - Access to /worldmanager unload command.
            sunlight.worlds.cmd.worldmanager.editor - Access to /worldmanager editor command.
        sunlight.worlds.bypass.commands - Bypass Worlds command blocker.
