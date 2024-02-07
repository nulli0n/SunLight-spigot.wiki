In `/custom_text/` folder you can create custom .txt files with any text you want to display by using a command. All text files are registering command with the same as file name (excluding file extension).  
For example, for default `motd.txt` will register `/motd` command.  
Permission for each text file command is `sunlight.command.ctext.[fileName]`. Example: `sunlight.command.ctext.motd`.  
You can use **PlaceholderAPI** placeholders here.

File example:
```txt
&6>&6&m-----------------&e&m-----------&6&m-----------------&r&6<

          &7Welcome &e%player_displayname% &7to &2&lSampleCraft
                 &eUse&6 {json: ~hint: &6Click to teleport; ~chat-type: /wild;}/wild{end-json} &eto get started

         &6Community: &ehttp://samplecraft.com
         &6Store: &ehttp://store.samplecraft.com
         &6Discord: &ehttp://samplecraft.com/discord

&6>&6&m-----------------&e&m-----------&6&m-----------------&r&6<
```