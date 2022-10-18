# Commands
Command | Description | Player only | Permission(s)
-- | -- | -- | --
/chatchannel join [channelId] | Join specified channel. | Yes | sunlight.chat.cmd.chatchannel
/chatchannel leave [channelId] | Leave specified channel. | Yes | sunlight.chat.cmd.chatchannel
/chatchannel set [channelId] | Set specified channel as main channel. | Yes | sunlight.chat.cmd.chatchannel

# Permissions
    sunlight.chat - Full access to Chat module.
        sunlight.chat.color - Allows to send colored messages.
        sunlight.chat.cmd - Access to all Chat module commands.
            sunlight.chat.cmd.channel.[channelId] - Allows to use channel command alias.
            sunlight.chat.cmd.chatchannel - Allows to use /chatchannel command.
        sunlight.chat.channel - Access to all Chat channels.
            sunlight.chat.channel.hear.[channelId] - Allows to see channel messages.
            sunlight.chat.channel.speak.[channelId] - Allows to send messages in channel.
        sunlight.chat.bypass - Bypasses all chat restrictions.
            sunlight.chat.bypass.channel.distance - Ignore chat channel radius.
            sunlight.chat.bypass.cooldown.message - Bypass messages cooldown.
            sunlight.chat.bypass.cooldown.command - Bypass commands cooldown.
            sunlight.chat.bypass.anticaps - Bypass Anti-Caps system.
            sunlight.chat.bypass.antispam - Bypass Anti-Spam system.
            sunlight.chat.bypass.rules - Bypass all chat rules.
