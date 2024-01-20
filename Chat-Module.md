# 🛠 Known Issues
```
Issue: Players can see my messages even if they're out of range!
Solution: Negate the sunlight.chat.bypass.channel.distance.speak permission for yourself.

Issue: Players can not use Mentions in chat!
Solution: Give them sunlight.chat.mention.* permission.

Issue: I gave players 'sunlight.chat.mention.*' permission, but I don't wanna them to mention certain ranks/players!
Solution: Negate the 'sunlight.chat.mention.[mentionName]' permission for them. Where '[mentionName]' is player or config mention name (under 'Special' section in settings.yml).
```

# 📓 FAQ
### How to disable channels feature?
Pretty simple: Leave only one channel in the `channels.yml` config (delete all others). Then make sure it has `Default: true`, `Radius: -1`, and `Message_Prefix: ''`. Now your chat will act like default game chat.

# 👁 Spy Features
There are **Spy Features** in the **Chat Module**. You can enable **Spy Mode** in game to see all player's **Chat Messages**; **Private Messages** and **Executed Commands**. Also you can attach a **Spy Logger** to certain players to track their chat activity and log into separate file.

## Spy Logger
**Spy Logger** allows you to track certain player actions, such as **Chat Messages**; **Commands**; **Private Messages**, and log them into separate file.  
All **Spy Logger** files are located in `/plugins/SunLight/modules/chat/spy_logs/`. There will be created files for each player and each logger type. Example: `NightExpress_chat.log`.

# ⌨ Commands
All command aliases can be changed in the `commands.yml`.

**[]** - Optional, **<>** - Required
* `/chatchannel join [channelId]` - Join specified chat channel.
* `/chatchannel leave [channelId]` - Leave specified chat channel.
* `/chatchannel set [channelId]` - Set specified chat channel as main channel.
* `/spy [help]` - List of 'Spy' commands.
    * `/spy mode <MODE> [player] [0/1]` - Enable/Disable certain spy mode for a player (if specified).
    * `/spy logger <add/remove> <MODE> <player>` - Adds/Removes specified Spy Logger for a player.
* `/tell <player> <message>` - Send a private message to a player.
* `/reply <message>` - Quick reply to the latest private message.
* `/togglepm [player] [-on] [-off] [-s]` - Disable incoming PMs from all players.
* `/me <action>` - Do something in chat.
* `/mentions [player] [-on] [-off] [-s]` - Disable your mentions in chat.
* `/clearchat` - Clear the chat (fill it with 100 empty lines).

# ⛔ Permissions
* `sunlight.chat` - Access to all the Chat Module functions.
    * `sunlight.chat.color` - Allows to use colors in messages and commands.
    * `sunlight.chat.mention.*` - Allows to mention all players and ranks in chat.
        * `sunlight.chat.mention.[playerName]` - Allows to mention certain player in chat.
        * `sunlight.chat.mention.[mentionName]` - Allows to mention certain rank in chat (Configure mentions in chat settings.yml).
    * `sunlight.chat.command` - Access to all Chat module commands.
        * `sunlight.chat.command.channel.[channelId]` - Allows to use channel command-shortcut alias (Configurable in channels.yml).
        * `sunlight.chat.command.chatchannel` - Allows to use **/chatchannel** command.
        * `sunlight.chat.command.clearchat` - Allows to use **/clearchat** command.
        * `sunlight.chat.command.me` - Allows to use **/me** command.
        * `sunlight.chat.command.mentions` - Allows to use **/mentions** command.
        * `sunlight.chat.command.mentions.others` - Allows to use **/mentions** command on other players.
        * `sunlight.chat.command.tell` - Allows to use **/tell** command.
        * `sunlight.chat.command.reply` - Allows to use **/reply** command.
        * `sunlight.chat.command.togglepm` - Allows to use **/togglepm** command.
        * `sunlight.chat.command.togglepm.others` - Allows to use **/togglepm** command on other players.
        * `sunlight.chat.command.chatspy` - Allows to use **/chatspy** command (without sub-commands).
            * `sunlight.chat.command.chatspy.mode` - Allows to use **/chatpy mode** command.
            * `sunlight.chat.command.chatspy.mode.others` - Allows to use **/chatspy mode** command on other players.
            * `sunlight.chat.command.chatspy.logger` - Allows to use **/chatspy logger** command.
    * `sunlight.chat.channel.hear.[channelId]` - Allows to see messages of certain channel, as well as join it.
    * `sunlight.chat.channel.speak.[channelId]` - Allows to send messages in certain channel.
    * `sunlight.chat.bypass` - Bypasses all the Chat Module restrictions.
        * `sunlight.chat.bypass.pm.disabled` - Bypasses disabled player's Private Messages.
        * `sunlight.chat.bypass.mention.cooldown` - Bypasses Mentions cooldowns.
        * `sunlight.chat.bypass.mention.amount` - Bypasses Mentions amount limit per message.
        * `sunlight.chat.bypass.channel.distance.hear` - Allows to see all channel messages ignoring the channel radius.
        * `sunlight.chat.bypass.channel.distance.speak` - Allows other channel members to see your messages ignoring the channel radius.
        * `sunlight.chat.bypass.cooldown.message` - Bypasses channel messages cooldown.
        * `sunlight.chat.bypass.cooldown.command` - Bypasses the 'AntiSpam' commands cooldown.
        * `sunlight.chat.bypass.anticaps` - Bypasses the Anti-Caps auto-moderation feature.
        * `sunlight.chat.bypass.antispam` - Bypassse the Anti-Spam auto-moderation feature.
        * `sunlight.chat.bypass.rules` - Bypasses all chat regex rules.
