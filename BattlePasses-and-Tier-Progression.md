# Introduction
Everything that has to do with BattlePass and Tier Progression uses the "tiers.yml" file.

Let's start by creating our own BattlePass.

# Creating and configuring the BattlePass
Opening the "tiers.yml" file is going to greet you with two default BattlePasses. We are now going through their properties, as to make them yours or create one yourself
## Setting "max-battlepasses" and getting ID
The "max-battlepasses"-section at the top is important to registering BattlePasses, since a given ID to a BattlePass will not show in-game if it is greater than the index of the "max-battlepasses" (meaning you can create BattlePass 0 to 8 with "max-battlepasses" being 9). It must be unique and no other BattlePasses may share that ID.

"max-battlepasses" can be any value multiplied by 9, which is not smaller than 9 or greater than 54 (9,18,27,36,45,54). This determines the size of the BattlePass inventory, which is why you would most likely not want to make "max-battlepasses" 54 and then only use a couple of BattlePasses.

You set the ID by simply writing the ID underneath "active-battlepasses" (see here for editing). If your ID is 6 then the path should be "active-battlepasses.6". Remember to put in a colon.

Now that you've chosen the ID we need to start looking at the contents of a BattlePass.

## BattlePass properties
If you've got the default "tiers.yml" file, this is where it gets handy since you can pretty much copy the contens of the "battlepass-template" which should be located at the bottom of the file. If you haven't got it, or want to delete it and keep the file more compact, [check out templates](https://github.com/vict2292/BattlePass/wiki/Templates). I recommend copy-pasting the entire thing and putting it underneath your ID, however I will walk through the configuration entries, so you can fill them step by step.
### "battlepass-settings":
The overall settings of the BattlePass itself.
#### "name":
This is the name that will be used to refer to the BattlePass in server messages as well as GUI. Usable with relevant syntax. This must be in a string (see references)
#### "description":
The description will be the lore of the BattlePass in its GUI showcase. Usable with relevant syntax. This must be in a "StringList" (see references).
#### "missing-perm-description":
This is the description that will be shown to the player if they do not have sufficient permission for the BattlePass. This must be in a "StringList" (see config-terms).
#### "missing-perm-gui-mat":
The Material (see references) that will be used to illustrate the BattlePass for players not having permission for it. Most be all uppercase.
#### "permission":
The required permission to open and progress this BattlePass.
#### "enchanted":
Must be either "true" or "false". Determines whether or not the item will be shown as enchanted in its GUI showcase.
#### "gui-mat":
The Material (see references) that will be used to illustrate the BattlePass for players having permission for it. Most be all uppercase.
### "tiers-amount":
The amount of active tiers.
### "tier-gui-slots":
How many slots must be in each page of the BattlePass. If there are less slots than tiers, there will be scrollable pages, otherwise just a single one.
### "recompile-tiers":
Must be either "true" or "false". It makes the set amount of tiers with the default tier-settings. Can be potentially dangerous as it overrides every tier, however I do recommend running it the first time with your newly created BattlePass if you don't want to make every tier yourself. It toggles itself from true to false, after use.
### "recompile-settings":
These are the settings which will be applied on every tier upon running recompile. See [link](#Creating and configuring tiers) for a walkthrough of their properties.
### "tiers":
This is where tiers are configured. There should be one for every max tier from 1 to the max tier. The tier number should be underneath "tiers", afterwhich [its properties](#Creating and configuring tiers) should be placed underneath.
# Creating and configuring tiers
When running the plugin for the very first time, with ["recompile tiers"](###"recompile-tiers":), you will see the ["tiers"](###"tiers":) section be filled with tiers up to the max amount. Beware that the plugin will not load any tiers beyond the max amount. 