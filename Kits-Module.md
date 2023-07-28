# Setup Kits
Creating and editing your kits is very easy! Simply run `/kits editor` command, and a GUI editor will pop up. There you can select a kit to modify, or create a new one. Every button/option has a description what does it do, and how to use it properly. Good luck!

## Armor & Items Slots
In case, if you're confused a bit with which slots are for what items, here is a brief image-guide:  
![](https://iili.io/Hc6pf8Q.png) 
![](https://iili.io/Hc6pKcx.png)

# Bound Items to Player
When enabling this feature, all kit items will be bound to the player, who used/received a kit (no matter how). Items, that are bound to a player, can not be picked up / used / clicked in chests by other players. This might be useful if you want to prevent items share from donor kits.

# Compatibility & Issues
* For the **Money Cost** feature to work, you must have **Vault** with **Economy** plugin installed.

# Commands
The main module command name can be changed in the `SunLight/commands.yml`. By default it's `kits`.

**[]** - Optional, **<>** - Required

* `/kits [help]` - List of all module commands.
* `/kits editor` - Open Kits Editor GUI.
* `/kits get <kit>` - Get specified kit.
* `/kits give <kit> <player> [-s]` - Give specified kit to a player.
* `/kits list [player]` - Open Kits GUI.
* `/kits preview <kit> [player]` - Preview specified Kit in GUI.
* `/kits resetcooldown <kit> [player] [-s]` - Reset [player's] kit cooldown.
* `/kits setcooldown <kit> <amount> [player] [-s]` - Set [player's] kit cooldown.

# Permissions
* `sunlight.kits.*` - Full access to the Kits module.
    * `sunlight.kits.kit.*` - Access to all the kits.
        * `sunlight.kits.kit.[kitId]` - Access to certain kit only.
    * `sunlight.kits.command.*` - Access to all the module commands.
        * `sunlight.kits.command.kits` - Access to the **/kits** command (without sub-commands).
            * `sunlight.kits.command.kits.editor` - Access to the **/kits editor** command.
            * `sunlight.kits.command.kits.preview` - Access to the **/kits preview** command.
            * `sunlight.kits.command.kits.preview.others` - Access to the **/kits preview** command on other players.
            * `sunlight.kits.command.kits.get` - Access to the **/kits get** command.
            * `sunlight.kits.command.kits.give` - Access to the **/kits give** command.
            * `sunlight.kits.command.kits.list` - Access to the **/kits list** command.
            * `sunlight.kits.command.kits.list.others.` - Access to the **/kits list** command on other players.
            * `sunlight.kits.command.kits.resetcooldown` - Access to the **/kits resetcooldown** command.
            * `sunlight.kits.command.kits.setcooldown` - Access to the **/kits setcooldown** command.
    * `sunlight.kits.bypass.*` - Bypasses all the module restrictions.
        * `sunlight.kits.bypass.cost.money` - Bypasses kit money cost requirements.
        * `sunlight.kits.bypass.cooldown` - Bypasses kit cooldowns.