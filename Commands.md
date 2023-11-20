# ⚙ Commands Config
**SunLight** has a dedicated config file to manage command settings called `commands.yml` and located in the root of `SunLight` folder.

There you can edit command **aliases** (add or remove them), create custom **shortcuts**, **disable** certain commands completely, unregister conflicting commands and adjust settings of certain commands. It has comments for each configuration section that explains for what each setting is, and how to use it properly.

# ⛳ Command Flags
Some commands has optional **flags** that allows you to provide extra details. Flags can be added anywhere in the command and they do not affect the final command text. But it's recommended to put them at end of the command.

Flag Syntax: `-flag value`. Where `flag` is the flag name, `value` is the flag value.  
Command Example: `/item get diamond 1 -name &b&lDiamond!`

**Common Flags:**

A list of flags, that are used pretty often in multiple commands.

* `-s`: Silent flag. Prevents target player from being notified about command execution on them.
* `-w`: World flag. Sets the world to execute command in.
* `-all`: All flag. Includes all possible values for the command.
* `-on`: Enables certain user function instead of toggling.
* `-off`: Disables certain user function instead of toggling.

# 📄 List of commands
Command aliases can be changed in the `commands.yml` config file (see above).  
Permissions for each command you can find on **[Permissions](https://github.com/nulli0n/SunLight-spigot/wiki/Permissions)** page.  
Almost every command supports **offline players**!

**[]** - Optional, **<>** - Required

<blockquote>
<b>Note:</b> This page lists only <b>base</b> plugin commands, that are not bound to any SunLight module. For a list of certain module commands, please navigate to the Module Page.
</blockquote>

## Base
* `/anvil [player] [-s]` - Open virtual anvil [to player].
* `/air <action> <amount> [player] [-max] [-s]` - Manager [player's] air level. **-max** flag will affect max. air ticks instead of current ones.
* `/back [player] [-s]` - Teleport [player] to previous location.
* `/condense` - Condense inventory items into their material blocks.
* `/deathback [player] [-s]` - Teleport [player] to death location.
* `/disposal [player] [-s]` - Open disposal GUI [for player].
* `/dimension <world> [player] [-s]` - Teleport [player] to a world.
* `/enchant <slot> <enchantment> <level> [player] [-s]` - Enchant item in specified armor slot with specified enchantment [for player].
* `/enchanting [player] [-s]` - Open virtual enchanting table [for player].
* `/enchantmentseed [player] [-s]` - Update [player's] enchantment seed.
* `/exp <action> <amount> [player] [-l] [-s]` - Manage [player's] exp points. **-l** flag will change whole levels instead of xp.
* `/extinguish [player] [-s]` - Extinguish [player].
* `/equip <slot>` - Equip hand item in specified armor slot.
* `/feed [player] [-sat] [-s]` - Fill [player's] food level. **-sat** flag will also restore saturation level.
* `/fire <action> <amount> [player] [-s]` - Manage [player's] fire ticks.
* `/fly [player] [-on] [-off] [-s]` - Toggle [player's] fly state.
* `/flyspeed <0-10> [player] [-fly] [-s]` - Change [player's] fly speed.
* `/food <action> <amount> [player] [-s]` - Manage [player's] food level.
* `/foodgod [player] [-on] [-off] [-s]` - Toggle Food God [for player]. Locks player's food level.
* `/gamemode <mode> [player] [-s]` - Change [player's] gamemode.
* `/god [player] [-on] [-off] [-s]` - Toggle [player's] God Mode.
* `/grindstone [player] [-s]` - Open virtual grindstone [for player].
* `/heal [player] [-eff] [-s]` - Restore [player's] health. **-eff** flag will remove all active potion effects.
* `/health <action> <amount> [player] [-s]` - Manage [player's] health level.
* `/loom [player] [-s]` - Open virtual loom [for player].
* `/near` - Show a list of nearest players.
* `/nophantom [player] [-on] [-off] [-s]` - Toggle [player's] Anti-Phantom.
* `/nomobtarget [player] [-on] [-off] [-s]` - Toggle [player's] Anti-MobTarget.
* `/playerinfo [player]` - Display player info.
* `/playerlist` - Display a list of online players.
* `/skull [player]` - Get [player's] head.
* `/smite [player] [-s]` - Smite [player] with lightning.
* `/spawner <type>` - Change spawner's type.
* `/speed <0-10> [player] [-s]` - Change [player's] walk speed.
* `/sudo <command> <player> [-c]` - Force player to execute a command or a chat message. **-c** flag will force player to write in chat.
* `/suicide` - Reset your health level.
* `/vanish [player] [-on] [-off] [-s]` - Toggle [player's] Vanish Mode.
* `/weather [type] [-w <world>]` - Set weather in the world.
* `/workbench [player] [-s]` - Open virtual workbench [for a player].

## Ignore
* `/ignore add <player>` - Add player to your ignore list.
* `/ignore remove <player>` - Remove player from ignore list.
* `/ignore list` - Open ignore list GUI.

## Nick
* `/nick set <player> <nick> [-s]` - Set custom nick for a player.
* `/nick change <nick>` - Change your custom nick.
* `/nick clear [player]` - Remove [player's] custom nick.

## Time
* `/time show [-w <world>]` - Display current world's, personal and server time.
* `/time set <ticks> [-w <world>]` - Set time in [specified] world.
* `/time personal <ticks> [player] [-r] [-s]` - Set [player's] personal time. **-r** flag will reset personal time and synchronize it with world time.

## Ender Chest
* `/enderchest [help]` - Display all enderchest sub-commands.
* `/enderchest clear [player]` - Cleans your own or specified player's ender chest.
* `/enderchest copy <from> [to]` - Copies ender chest of specified player to your own or other player ender chest.
* `/enderchest fill <player> <item1> [item2] [item]...` - Fills ender chest of specified player with specified item(s).
* `/enderchest open <player>` - Opens mutable (editable) ender chest of specified player.
* `/enderchest repair [player] [-s]` - Repair all items in [player's] ender chest.

## Inventory
* `/inventory [help]` - Display all inventory sub-commands.
* `/inventory clear [player]` - Cleans your own or specified player's inventory.
* `/inventory copy <from> [to]` - Copies inventory of specified player to your own or other player inventory.
* `/inventory fill <player> <item1> [item2] [item]...` - Fills inventory of specified player with specified item(s).
* `/inventory open <player>` - Opens mutable (editable) inventory of specified player.
* `/inventory repair [player] [-s]` - Repair all items in [player's] inventory.

## Item
A set of commands to create and edit item stacks.

**List of command flags:**
* `name` - Sets the name for the item.
* `lore` - Sets the lore for the item. Use `|` to break the line.
* `ench` - Sets the enchantments for the item. Syntax: `enchant:level enchant2:level etc`, Example: `sharpness:1 knockback:2`
* `model` - Sets the model data for the item.

**List of sub-commands:**
* `/item [help]` - Display all item sub-commands.
* `/item amount [amount]` - Changes amount of the item in hand.
* `/item enchant <enchantment> <level>` - (Dis)Enchants the item in hand with the specified enchantment and level. Use 0 for a level value to disenchant.
* `/item flag` - A set of commands to manage [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).
    * `/item flag [help]` - Display all flag sub-commands.
    * `/item flag add <ItemFlag>` - Adds the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) to the item in hand.
    * `/item flag remove <ItemFlag>` - Removes the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
    * `/item flag clear` - Removes all the [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
* `/item get <material> [amount] [-name] [-lore] [-ench] [-model]` - Get an item with the specified material and amount to your inventory.
* `/item give <player> <material> [amount] [-name] [-lore] [-ench] [-model]` - Gives an item with the specified material and amount to the specified player.
* `/item lore` - A set of commands to manage item lore.
    * `/item lore [help]` - Display all lore sub-commands.
    * `/item lore add <text> [-pos <line>]` - Adds text to item's lore. **-pos** flag will define insert position.
    * `/item lore remove <line>` - Removes the specified lore line from the item in hand. Lore indexes starts from 0 (not 1).
    * `/item lore clear` - Removes all lores from the item in hand.
* `/item model <model data>` - Sets the **CustomModelData** value for the item in hand.
* `/item name <custom name>` - Sets the display name for the item in hand.
* `/item spawn <material> <amount> [world] [x] [y] [z] [-name] [-lore] [-ench] [-model]` - Spawns an item with the specified material and amount at the specified location (or on the block you're looking at, if no location is specified).
* `/item take <player> <material> [amount] [-name] [-lore] [-ench] [-model]` - Takes the item with the specified material and amount from the specified player's inventory.
* `/item damage <amount>` - Damage item for specified amount.
* `/item unbreakable` - Sets item (un)breakable.
* `/item potion <effect> <amplifier> <duration>` - Add effect(s) to potion.

## Mob
* `/mob [help]` - Display all mob sub-commands.
* `/mob kill <type> [-r <radius>] [-w <world>] [-lim <limit>]` - Removes specified mobs [in specified world]. **-r** flag will set radius. **-lim** flag sets limit of removed mobs.
* `/mob clear <radius> [-w <world>]` - Removes all mobs in specified radius [in specified world].
* `/mob spawn <type> [amount] [-name]` - Spawns specified amount (or 1) of mobs on a block you're looking. **-name** flag will set custom name to spawned mob.

## Teleport
* `/teleport [help]` - Display all teleport sub-commands.
* `/teleport accept [player]` - Accept teleport request from a player or the latest one if none specified.
* `/teleport decline <player>` - Decline teleport request from a player.
* `/teleport invite <player>` - Send a teleport invite to a player to teleport to you.
* `/teleport request <player>` - Send a teleport request to a player to teleport to him.
* `/teleport location <x> <y> <z> [player]` - Teleport [player] to specified location in the world.
* `/teleport toggle [player] [-on] [-off] [-s]` - Toggle [player's] Teleport Requests.
* `/teleport summon <player>` - Teleport player to you.
* `/teleport to <target>` - Teleport to player.
* `/teleport send <who> <target>` - Teleport one player to another.
* `/teleport top [player]` - Teleport [player] to the highest block at the current location.