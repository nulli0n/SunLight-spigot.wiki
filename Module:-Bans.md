# Commands
Command names/aliases can be changed in the `SunLight/commands.yml`.  

**[]** - Optional, **<>** - Required

* `/ban <player/IP> <time> [reason]` - Ban specified player/IP for specified time with specified reason.
* `/banip <player/IP> <time> [reason]` - Ban specified player/IP for specified time with specified reason.
* `/unban <player/IP>` - Unban specified player/IP.
* `/banhistory <player/IP>` - List of all bans for specified player/IP.
* `/mutehistory <player/IP>` - List of all mutes for specified player/IP.
* `/warnhistory <player/IP>` - List of all warnings for specified player/IP.
* `/banlist` - List all server bans.
* `/mutelist` - List all server mutes.
* `/warnlist` - List all server warns.
* `/mute <player/IP> <time> [reason]` - Mute specified player/IP for specified time with specified reason.
* `/unmute <player/IP>` - Unmute specified player/IP.
* `/warn <player> <time> [reason]` - Warn specified player for specified time with specified reason.
* `/unwarn <player>` - Remove the latest player warning.

# Permissions

* `sunlight.bans.*` - Access to all Bans module functions.
    * `sunlight.bans.command.*` - Access to all Bans module commands.
        * `sunlight.bans.command.ban` - Access to **/ban** command.
        * `sunlight.bans.command.banip` - Access to **/banip** command.
        * `sunlight.bans.command.unban` - Access to **/unban** command.
        * `sunlight.bans.command.banhistory` - Access to **/banhistory** command.
        * `sunlight.bans.command.mutehistory` - Access to **/mutehistory** command.
        * `sunlight.bans.command.warnhistory` - Access to **/warnhistory** command.
        * `sunlight.bans.command.banlist` - Access to **/banlist** command.
        * `sunlight.bans.command.mutelist` - Access to **/mutelist** command.
        * `sunlight.bans.command.warnlist` - Access to **/warnlist** command.
        * `sunlight.bans.command.mute` - Access to **/mute** command.
        * `sunlight.bans.command.unmute` - Access to **/unmute** command.
        * `sunlight.bans.command.warn` - Access to **/warn** command.
        * `sunlight.bans.command.unwarn` - Access to **/unwarn** command.
    * `sunlight.bans.history.*` - Access to all history management functions.
        * `sunlight.bans.history.remove` - Allows to delete punishemnt history record.
        * `sunlight.bans.history.expire` - Allows to make expired active punishment.
    * `sunlight.bans.bypass.*` - Bypasses all Bans module restrictions.
        * `sunlight.bans.bypass.duration.limit` - Bypasses rank based duration limits.