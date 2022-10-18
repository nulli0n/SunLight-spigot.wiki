# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/home (home)/home (player) (home) | Teleport to specified home. | Yes | sunlight.homes.cmd.homesunlight.homes.cmd.home.others
/homes/homes (player) | List of all homes. | Yes | sunlight.homes.cmd.homessunlight.homes.cmd.homes.others
/deletehome (home)/deletehome (player) (home) | Delete specified home. | No | sunlight.homes.cmd.deletehomesunlight.homes.cmd.deletehome.others
/sethome (home) | Create a new home. | Yes | sunlight.homes.cmd.sethome

# Permissions
    sunlight.homes - Full access to Homes module.
        sunlight.homes.cmd - Access to all Homes commands.
            sunlight.homes.cmd.homes - Access to /homes command.
            sunlight.homes.cmd.homes.others - Access to /homes command of other players.
            sunlight.homes.cmd.home - Access to /home command.
            sunlight.homes.cmd.home.others - Access to /home command of other players.
            sunlight.homes.cmd.deletehome - Access to /deletehome command.
            sunlight.homes.cmd.deletehome.others - Access to /deletehome command of other players.
            sunlight.homes.cmd.sethome - Access to /sethome command.
        sunlight.homes.bypass - Bypass all Homes restrictions.
            sunlight.homes.bypass.set.worlds - Bypass homes world blacklist.
            sunlight.homes.bypass.set.regions - Bypass homes WorldGuard region blacklist.
