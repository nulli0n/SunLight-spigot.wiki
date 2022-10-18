# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/ban [player/IP] (time) (reason) | Ban specified player/IP for specified time with specified reason. | No | sunlight.bans.cmd.ban
/banip [player/IP] (time) (reason) | Ban specified player/IP for specified time with specified reason. | No | sunlight.bans.cmd.banip
/unban [player/IP] | Unban specified player/IP. | No | sunlight.bans.cmd.unban
/banhistory (player/IP) | List of all bans for specified player/IP. | Yes | sunlight.bans.cmd.banhistorysunlight.bans.cmd.banhistory.others
/mutehistory (player/IP) | List of all mutes for specified player/IP. | Yes | sunlight.bans.cmd.mutehistorysunlight.bans.cmd.mutehistory.others
/warnhistory (player/IP) | List of all warnings for specified player/IP. | Yes | sunlight.bans.cmd.warnhistorysunlight.bans.cmd.warnhistory.others
/banlist | List of all currently active bans. | Yes | sunlight.bans.cmd.banlist
/mutelist | List of all currently active mutes. | Yes | sunlight.bans.cmd.mutelist
/warnlist | List of all currently active warnings. | Yes | sunlight.bans.cmd.warnlist
/mute [player/IP] (time) (reason) | Mute specified player/IP for specified time with specified reason. | No | sunlight.bans.cmd.mute
/unmute [player/IP] | Unmute specified player/IP. | No | sunlight.bans.cmd.unmute
/warn [player] (time) (reason) | Warn specified player for specified time with specified reason. | No | sunlight.bans.cmd.warn
/unwarn [player] | Remove the latest player warning. | No | sunlight.bans.cmd.unwarn

# Permissions

    sunlight.bans - Full access to Bans Module
        sunlight.bans.cmd - Access to all Bans Module commands.
            sunlight.bans.cmd.ban - Access to /ban command.
            sunlight.bans.cmd.banip - Access to /banip command.
            sunlight.bans.cmd.unban - Access to /unban command.
            sunlight.bans.cmd.banhistory - Access to /banhistory command.
            sunlight.bans.cmd.banhistory.others - Access to /banhistory command of other players.
            sunlight.bans.cmd.mutehistory - Access to /mutehistory command.
            sunlight.bans.cmd.mutehistory.others - Access to /mutehistory command of other players.
            sunlight.bans.cmd.warnhistory - Access to /warnhistory command.
            sunlight.bans.cmd.warnhistory.others - Access to /warnhistory command of other players.
            sunlight.bans.cmd.banlist - Access to /banlist command.
            sunlight.bans.cmd.mutelist - Access to /mutelist command.
            sunlight.bans.cmd.warnlist - Access to /warnlist command.
            sunlight.bans.cmd.mute - Access to /mute command.
            sunlight.bans.cmd.unmute - Access to /unmute command.
            sunlight.bans.cmd.warn - Access to /warn command.
            sunlight.bans.cmd.unwarn - Access to /unwarn command.
        sunlight.bans.history - Access to full punishment history management.
            sunlight.bans.history.remove - Allows to delete punishemnt history record.
            sunlight.bans.history.expire - Allows to make expired active punishment.