# Commands
The main module command name can be changed in the `SunLight/commands.yml`. By default it's `spawns`.  
Also, you can create a shortcut for each sub-command in that config.

**[]** - Optional, **<>** - Required

* `/spawns [help]` - List of all module commands.
* `/spawns delete <spawn>` - Delete specified spawn point.
* `/spawns create [name]` - Create spawn point at your location. If no name specified, `default` will be used.
* `/spawns teleport [name] [player]` - Teleport (a player) to a specified spawn point. If no name specified, `default` spawn will be used.
* `/spawns editor` - Opens GUI Editor to manage spawns settings.

# Permissions
* `sunlight.spawns.*` - Full access to Spawns module.
    * `sunlight.spawns.command.*` - Access to all Spawns commands.
        * `sunlight.spawns.command.spawns` - Access to **/spawns** command (without sub-commands).
            * `sunlight.spawns.command.spawns.editor` - Access to **/spawns editor** command.
            * `sunlight.spawns.command.spawns.delete` - Access to **/spawns delete** command.
            * `sunlight.spawns.command.spawns.create` - Access to **/spawns create** command.
            * `sunlight.spawns.command.spawns.teleport` - Access to **/spawns telport** command.
            * `sunlight.spawns.command.spawns.teleport.others` - Access to **/spawns telport** command on other players.
    * `sunlight.spawns.spawn.*` - Access to all spawn points.
        * `sunlight.spawns.spawn.[spawnId]` - Access to specified spawn point.