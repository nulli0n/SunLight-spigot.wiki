# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/deletespawn (spawnId) | Delete specified or default spawn. | No | sunlight.spawn.cmd.deletespawn
/spawn (spawnId)/spawn [player] (spawnId) | Teleport on specified or default spawn. | No | sunlight.spawn.cmd.spawnsunlight.spawn.cmd.spawn.others
/setspawn (spawnId) | Create specified or default spawn. | Yes | sunlight.spawn.cmd.setspawn
/spawneditor | Open spawn editor. | Yes | sunlight.spawn.cmd.spawneditor

# Permissions

    sunlight.spawn - Full access to Spawn module.
        sunlight.spawn.spawn.[spawnId] - Access to certain spawn.
        sunlight.spawn.cmd - Access to all Spawn commands.
            sunlight.spawn.cmd.spawn - Access to /spawn command.
            sunlight.spawn.cmd.spawn.others - Access to /spawn command on other players.
            sunlight.spawn.cmd.deletespawn - Access to /deletespawn command.
            sunlight.spawn.cmd.setspawn - Access to /setspawn command.
            sunlight.spawn.cmd.spawneditor - Access to /spawneditor command.
