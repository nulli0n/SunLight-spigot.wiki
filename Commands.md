# Commands.yml
Main config file for all the plugin commands and settings. Here you can add/remove/edit command aliases, disable certain commands, edit command settings, create custom command shortcuts, command cooldowns and other thins.

# Command Flags
Some commands has a support for the custom optional flags to provide extra details. Flags can be added anywhere in the command and they do not affect the final command string. But it's more preferable to put them at the end of the command.

The flag syntax is as following: `~flagName{flagValue}`. Where `flagName` is the flag name, `flagValue` is the flag value.  

Command Example: `/item get diamond 1 ~name{&b&lDiamond!} ~lore{&aA custom diamond|&awith lore and enchants.} ~enchants{fortune:1,unbreaking:5}`

# List of commands
Command aliases can be changed in the `commands.yml` config file (see above).  
Permissions for each command you can find on **Permissions** page.  

**[]** - Optional, **<>** - Required

## Ender Chest
<details><summary>Expand</summary>
A set of commands to manage player's ender chests with <b>offline players</b> support.  

**List of sub-commands:**
* `/enderchest [help]` - Display all enderchest sub-commands.
* `/enderchest clear [player]` - Cleans your own or specified player's ender chest.
* `/enderchest copy <from> [to]` - Copies ender chest of specified player to your own or other player ender chest.
* `/enderchest fill <player> <item1> [item2] [item]...` - Fills ender chest of specified player with specified item(s).
* `/enderchest open <player>` - Opens mutable (editable) ender chest of specified player.
</details>

## Inventory
<details><summary>Expand</summary>
A set of commands to manage player's inventories with <b>offline players</b> support.  

**List of sub-commands:**
* `/inventory [help]` - Display all inventory sub-commands.
* `/inventory clear [player]` - Cleans your own or specified player's inventory.
* `/inventory copy <from> [to]` - Copies inventory of specified player to your own or other player inventory.
* `/inventory fill <player> <item1> [item2] [item]...` - Fills inventory of specified player with specified item(s).
* `/inventory open <player>` - Opens mutable (editable) inventory of specified player.
</details>

## Item
<details><summary>Expand</summary>
A set of commands to create and edit item stacks.

**List of flags:**
* `name` - Sets the name for the item.
* `lore` - Sets the lore for the item. Use `|` to break the line.
* `enchants` - Sets the enchantments for the item. Syntax: `enchant:level,enchant2:level,etc`, Example: `sharpness:1,knockback:2`

**List of sub-commands:**
* `/item [help]` - Display all item sub-commands.
* `/item amount [amount]` - Changes amount of the item in hand.
* `/item enchant <enchantment> <level>` - (Dis)Enchants the item in hand with the specified enchantment and level. Use 0 for a level value to disenchant.
* `/item flag` - A set of commands to manage [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).
    * `/item flag [help]` - Display all flag sub-commands.
    * `/item flag add <ItemFlag>` - Adds the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) to the item in hand.
    * `/item flag remove <ItemFlag>` - Removes the specified [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
    * `/item flag clear` - Removes all the [ItemFlags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) from the item in hand.
* `/item get <material> [amount] (flags)` - Get an item with the specified material and amount to your inventory. Allowed flags: `name`, `lore`, `enchants`.
* `/item give <player> <material> [amount] (flags)` - Gives an item with the specified material and amount to the specified player. Allowed flags: `name`, `lore`, `enchants`.
* `/item lore` - A set of commands to manage item lore.
    * `/item lore [help]` - Display all lore sub-commands.
    * `/item lore add <text> [line]` - Adds the specified lore text at the specified position to the item in hand.
    * `/item lore remove <line>` - Removes the specified lore line from the item in hand. Lore indexes starts from 0 (not 1).
    * `/item lore clear` - Removes all lores from the item in hand.
* `/item model <model data>` - Sets the **CustomModelData** value for the item in hand.
* `/item name <custom name>` - Sets the display name for the item in hand.
* `/item spawn <material> <amount> [world] [x] [y] [z] (flags)` - Spawns an item with the specified material and amount at the specified location (or on the block you're looking at, if no location is specified). Allowed flags: `name`, `lore`, `enchants`.
* `/item take <player> <material> [amount] (flags)` - Takes the item with the specified material and amount from the specified player's inventory. Allowed flags: `name`, `lore`, `enchants`.
</details>

## Teleport
<details><summary>Expand</summary>
A set of various teleport commands.

**List of sub-commands:**
* `/teleport [help]` - Display all teleport sub-commands.
* `/teleport accept [player]` - Accept teleport request from a specified player or the latest one if none specified.
* `/teleport decline <player>` - Decline teleport request from a specified player.
* `/teleport invite <player>` - Send a teleport invite to a specified player to teleport to you.
* `/teleport request <player>` - Send a teleport request to a specified player to teleport to him.
* `/teleport location <x> <y> <z> [player]` - Teleport (a player) to the specified location in the world.
* `/teleport settings [player]` - Open Teleport Settings menu (of a specified player).
* `/teleport summon <player>` - Teleport a specified player to you.
* `/teleport to <who> [target]` - Teleport to a specified player, or teleport one player to another.
* `/teleport top [player]` - Teleport (a specified player) to the highest block at the current location.
</details>