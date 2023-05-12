# ⚠ Read before install!
Make sure your server is _compatible_ and you have all _hard dependencies_ installed: [Compatibility Info](https://github.com/nulli0n/SunLight-spigot/wiki/Compatibility).

# 🪜 Installation Steps
ExcellentShop installation is simple:
1. Download the plugin from the official [SpigotMC](https://www.spigotmc.org/resources/67733/) page.
2. Stop the server with `stop` command.
3. Drop the plugin and all dependencies to the `/plugins/` folder.
4. Run the server.
5. Make sure there are no errors on the startup.

<blockquote>
<b>Note:</b> Make sure you don't have duplicated .jars of previous plugin versions.
</blockquote>

<blockquote>
⚠ <b>Important:</b> Make sure all optional dependencies are loaded and works without errors. Otherwise the plugin may also fail to load.
</blockquote>

<blockquote>
⚠ <b>Warning:</b> Never use <code>/reload</code> or <code>PlugMan</code> to (un)install plugins! This will break the things until a proper reboot.
</blockquote>

# 🔧 Setup
After the plugin install, it's highly recommended for you to get [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) (if you still don't have it installed) and install a few of its expansions:
```
/papi ecloud download player
/papi ecloud download server
/papi ecloud download statistic
/papi ecloud download localtime
/papi ecloud download vault
```
Otherwise some modules will become pretty useless (such as Tab, Scoreboard) without extra placeholders. PlaceholderAPI is a must have thing for any server, so no internal placeholders will be added to replace it.

All configuration files have comments describes what each option does and how to use it properly. It may take a while to understand how something works, but after all you will see how actually it all is easy.