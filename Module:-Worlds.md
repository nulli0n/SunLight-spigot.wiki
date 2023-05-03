# Commands
The main module command name can be changed in the `SunLight/commands.yml`. By default it's `worlds` or `worldmanager`.  
Also, you can create a shortcut for each sub-command in that config.

**[]** - Optional, **<>** - Required

* `/worlds [help]` - List of all module commands.
* `/worlds editor` - Open Worlds Editor GUI.
* `/worlds create <name>` - Create a new world config.
* `/worlds delete <name> [-f]` - Delete specified world config. **-f** flag will also delete world's folder.
* `/worlds load <name>` - Load world to the server.
* `/worlds unload <name>` - Unload world from the server.

# Permissions
* `sunlight.worlds.*` - Full access to the Worlds module.
    * `sunlight.worlds.command.*` - Access to all Worlds module commands.
        * `sunlight.worlds.command.worlds` - Access to the main **/worlds** command (without sub-commands).
            * `sunlight.worlds.command.worlds.create` - Access to the **/worlds create** sub-command.
            * `sunlight.worlds.command.worlds.delete` - Access to the **/worlds delete** sub-command.
            * `sunlight.worlds.command.worlds.load` - Access to the **/worlds load** sub-command.
            * `sunlight.worlds.command.worlds.unload` - Access to the **/worlds unload** sub-command.
            * `sunlight.worlds.command.worlds.editor` - Access to the **/worlds editor** sub-command.
    * `sunlight.worlds.bypass.*` - Bypasses all Worlds module restrictions.
        * `sunlight.worlds.bypass.commands` - Bypass command restrictions.
        * `sunlight.worlds.bypass.fly` - Bypass fly restrictions.