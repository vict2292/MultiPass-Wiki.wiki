# Introduction
This page contains everything that has to do with BattlePass and Tier Progression uses the "tiers.yml" file.
# Creating and configuring the BattlePass
Opening the "tiers.yml" file is going to greet you with two default BattlePasses. We are now going through their properties, as to make them yours or create one yourself. They can be deleted at any time, however, be careful as to not delete any entries above that.
## Setting "max-battlepasses" and getting ID
The "max-battlepasses"-section at the top is important to registering BattlePasses since a given ID to a BattlePass will not show in-game if it is greater than the index of the "max-battlepasses" (meaning you can create BattlePass 0 to 8 with "max-battlepasses" being 9). It must be unique and no other BattlePasses may share that ID.

"max-battlepasses" can be any value multiplied by 9, which is not smaller than 9 or greater than 54 (9,18,27,36,45,54). This determines the size of the BattlePass inventory, which is why you would most likely not want to make "max-battlepasses" 54 and then only use a couple of BattlePasses.

You set the ID by simply writing the ID underneath "active-battlepasses". If your ID is 6 then the path should be "active-battlepasses.6". Remember to put in a colon.

Now that you've chosen the ID we need to start looking at the contents of a BattlePass.

## BattlePass properties
If you've got the default "tiers.yml" file, this is where it gets handy since you can pretty much copy the contents of the "battlepass-template" which should be located at the bottom of the file. If you haven't got it, or want to delete it and keep the file more compact, [check out templates](https://github.com/vict2292/BattlePass/wiki/Templates). I recommend copy-pasting the entire thing and putting it underneath your ID, however, I will walk through the configuration entries, so you can fill them step by step.
### "battlepass-settings":
The overall settings of the BattlePass itself.
#### "name":
This is the name that will be used to refer to the BattlePass in server messages as well as GUI. Usable with relevant [syntax](#battlepass-syntax). 
#### "description":
The description will be the lore of the BattlePass in its GUI showcase. It must be formatted as a String List and can apply relevant [syntax](#battlepass-syntax).
#### "missing-perm-description":
This is the description that will be shown to the player if they do not have sufficient permission for the BattlePass. It must be formatted as a String List and can apply relevant [syntax](#battlepass-syntax).
#### "missing-perm-GUI-mat":
The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the BattlePass for players not having permission for it. Most be all uppercase.
#### "permission":
The required permission to open and progress this BattlePass.
#### "enchanted":
Must be either "true" or "false". Determines whether or not the item will be shown as enchanted in its GUI showcase.
#### "gui-mat":
The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the BattlePass for players having permission for it. Must be all uppercase.
### "tiers-amount"
The number of active tiers. If this value precedes the number of tiers underneath the "tiers"-section, upon runtime, the section will automatically be filled with tiers, much like the recompile settings.
### "tier-gui-slots":
How many slots must be on each page of the BattlePass. If there are fewer slots than tiers, there will be scrollable pages, otherwise just a single one.
### "recompile-tiers":
Must be either "true" or "false". It makes the set amount of tiers with the default tier-settings. It can be potentially dangerous as it overrides every tier, however, I do recommend running it the first time with your newly created BattlePass if you don't want to make every tier yourself. It toggles itself from true to false, after use.
### "recompile-settings":
These are the settings that will be applied to every tier upon running recompile or when the number of registered tiers precedes the set amount of tiers. See [Tier Properties](#tier-properties) for a walkthrough of their properties.
### "tiers":
This is where tiers are configured. There should be one for every max tier from 1 to the max tier. The tier number should be underneath "tiers", after which [its properties](#creating-and-configuring tiers) should be placed underneath.
## BattlePass Syntax
These are keywords that you are able to use within the relevant section. You can also use ChatColor on top of everything.

| Syntax  | Translations |
| ------------- | ------------- |
| $player$  | The display name of the player viewing the tier. |
| $progress$  | The amount of XP the player has towards the tier. |
| $tier$  | The current tier of the player. |
# Creating and configuring tiers
When running the plugin for the very first time (with "recompile-tiers" as true), you will see the "tiers"-section be filled with tiers up to the max amount. Here you can see each and every tier and change each and every single of their properties.
## Tier properties
Here is a thorough explanation of each tier property.
### "tiercap":
The tiercap is the amount of XP that the player will have to gain in order to progress this tier and in turn, receive the rewards and get the player to that tier. (Example: Player gains 300 XP towards tier 45 with a tiercap of 200 and completes the tier as well as gaining 100 XP on the next. They receive the reward). This value will be 0 if not a numeral.
### "name":
The name of the tier as it will be referred to in the tier-menu. Usable with relevant [syntax](#tier-syntax).
### "description":
The description will be the lore of the tier in its GUI showcase. Usable with relevant [syntax](#tier-syntax) and must be a String List.
### "gui-mat":
The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the tier for players having unlocked it (reached its tiercap). Must be all uppercase.
### "locked-mat":
The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the tier for players who haven't unlocked it. Must be all uppercase and of type Material.
### "reward":
The reward is a command which will be run upon completion of the tier. Here you can put in any command and use relevant [syntax](#tier-syntax) to add complexity.
### "reward-message":
This is the message that will be relayed to the player when they progress the tier. This can both be a title as well as a chat message, which can be configured in the [config file](https://github.com/vict2292/BattlePass/wiki/Configs#message-types-and-titles).
## Tier Syntax
These are keywords that you are able to use within the relevant section. You can also use ChatColor on top of everything.

| Syntax  | Translations |
| ------------- | ------------- |
| %player% | The display name of the player viewing the tier. |
| %tier% | The tier number. Quality of life. |
***
