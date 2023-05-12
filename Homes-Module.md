# Commands
The main module command name can be changed in the `SunLight/commands.yml`. By default it's `homes` and `homesadmin`.  
Also, you can create a shortcut for each sub-command in that config.

**[]** - Optional, **<>** - Required

* `/homes [help]` - List of all basic module commands.
* `/homes list [player]` - Open Homes List GUI.
* `/homes delete <home>` - Delete specified home.
* `/homes set [name]` - Create home at your location. If no name specified, `default` will be used.
* `/homes teleport [name]` - Teleport to a specified home. If no name specified, `default` home will be used.
* `/homes visit <player> [home]` - Visit public player's home or a home you have invite to. If no name specified, `default` will be used.

Admin commands:
* `/homesadmin [help]` - List of all admin module commands.
* `/homesadmin create <player> <name>` - Creates a home for specified player.
* `/homesadmin delete <player> <name>` - Removes a home of specified player. When using asterisk `*`, all player homes will be removed.

# Permissions
* `sunlight.homes.*` - Full access to Homes module.
    * `sunlight.homes.command.*` - Access to all Homes commands.
        * `sunlight.homes.command.homes` - Access to **/homes** command (without sub-commands).
            * `sunlight.homes.command.homes.list` - Access to **/homes list** command.
            * `sunlight.homes.command.homes.list.others` - Access to **/homes list** command of other players.
            * `sunlight.homes.command.homes.delete` - Access to **/homes delete** command.
            * `sunlight.homes.command.homes.set` - Access to **/homes set** command.
            * `sunlight.homes.command.homes.teleport` - Access to **/homes telport** command.
            * `sunlight.homes.command.homes.visit` - Access to **/homes visit** command.
            * `sunlight.homes.command.homes.visit.all` - Access to **/homes visit** command for all homes (no public/invite required).
        * `sunlight.homes.command.homesadmin` - Access to **/homesadmin** command (including sub-commands).