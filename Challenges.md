# Introduction
This page contains everything you'd want to know about challenges and how to use the "challenge.yml" config file in your BattlePass folder.
# Creating and configuring challenge periods
There is a wide span of challenges that you can use, but first, it is important to understand how they are set up. If you open your "challenge.yml" file you should see a bunch of already setup sections that you just have to fill in.
## Challenge periods
Above everything, you should see the challenge periods "daily" or "weekly" these correspond to how long a challenge is active before it resets all progress. See [rotate periods]() in configs for how and when these are triggered.
## "max-challenges":
These are the maximum amount of active challenges that are active at once. Any challenges beyond the index of this numeric value will not be loaded. This works in tandem with ["challenge-gui-slots"](#challenge-gui-slots) and determines the number of pages to be created (Example: If "max-challenges" is 18 and "challenge-gui-slots" is 9, there will be created two pages of 9 challenges).
## "challenge-gui-slots":
The number of slots in the inventory used to illustrate the pool of challenges for this challenge period. See ["max-challenges"](#max-challenges) for how these work together.
## "slots":
These are all the different challenge slots, which is where you will be placing the challenges. Not to be confused with the inventory slots, these slots correspond to the numbers leading up to the index of ["max-challenges"](#max-challenges). How challenges are configured and setup is explained beneath.
# Creating and configuring Challenges
Now that we know where the challenges are supposed to go, we can proceed by creating some. Under [All Challenges](#all-challenges), you will find all of the configuration sections of each individual challenge. Here we will explore the properties of the challenge:
## Challenge Type
While this may easily be confused with the name of the challenge, this is a value that MUST remain untouched. This is an identifier for the plugin to see that a certain challenge event must be checked and it's, therefore, crucial that they are not switched around or messed with at all. This challenge type is written as "challenge$CHALLENGETYPENAME" and must be directly underneath [the "slots"-section of the challenge periods](#slots) (Example: the Block Break Challenge's challenge type is called "challenge$block-break-challenge".) after which all of the challenge properties must be located beneath that (For example, the path for the Block Break Challenge as a daily challenge in the 3rd slot should be: "daily.slots.2.challenge$block-break-challenge).
## Challenge properties
Here is where you're able to change and tweak properties.
### "name":
The name that is given to the challenge. This can be identical to another. Relevant [syntax](#syntax) can be applied.
### "description":
The description given to the challenge. It must be formatted as a String List and can apply relevant [syntax](#syntax).
### "target":
This is the target amount to complete the challenge. See [All Challenges](#all-challenges) for the format of each challenge's target. This value must be numeric or the challenge will be completed immediately.
### "reward-message":
The message that will be relayed to the player completing the challenge upon completion. It can be either a title or a chat message determined on the [config entry](). Relevant syntax can be applied here.
### "gui-mat":
The Material which will be used in the GUI to illustrate this challenge. Must be all uppercase. See [this SpigotMC for a comprehensive list of all possible inputs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
### "repeatable":
It must be either true or false. This determines whether or not the challenge will be able to be continuously beaten after completion, thereby creating an always completable challenge, although it will still be reset upon [rotation time]().
### Specifics and unique entries
In a lot of cases, these previously mentioned properties aren't all the challenges entail. There may be another one listed below everything else. What these entries mean will be explored under the corresponding challenge in [All Challenges](#all-challenges).
## Important!!!
Do NOT move, remove or rename ANYTHING beneath the "all-challenges" section in the bottom of the _challenges.yml_ file. These can be used as templates to COPY up and be put in the active slot pool, but not anything else.
# All Challenges
These are all the challenges that you can put in the active daily or weekly pool.
## Block Break Challenge
This challenge is progressed by the player breaking a block. Each time a block is broken, the plugin will register one progress towards the target and add it to [that players progress]().
### Template
~~~~
     challenge$block-break-challenge:
        name: Example
        description: 
            - This is a template for a blockbreakchallenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You receive $reward$ XP toward your battle-pass.
        gui-mat: STONE_PICKAXE
        repeatable: false
        specific-items:
            - AIR	
~~~~
### Specific materials
If you only want to progress this challenge when the player breaks certain blocks, there is a String List located at the bottom of the Block Break Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player breaks ANY block, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) you wish the player to destroy.
## Block Place Challenge
This challenge is progressed by the player placing a block. Each time a block is placed, the plugin will register one progress towards the target and add it to [that players progress]().
### Template
~~~~
    challenge$block-place-challenge:
        name: Example
        description: 
            - This is a template for a block-place-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You receive $reward$ XP toward your battle-pass.
        gui-mat: STONE
        repeatable: false
        specific-items:
            - AIR	
~~~~
### Specific materials
If you only want to progress this challenge when the player places certain blocks, there is a String List located at the bottom of the Block Place Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player places ANY block, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) you wish the player to place.
## Level Gain Challenge
This challenge is progressed by the player gaining and progressing a level with the in-game XP (not to be confused with gaining tiers or any other plugin-based level gain). When a player levels up, the plugin will register one progress towards the target and add it to [that players progress]().
### Template
~~~~
    challenge$level-gain-challenge:
        name: Example
        description: 
            - This is a template for a level-gain-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You receive $reward$ XP toward your battle-pass.
        gui-mat: EXP_BOTTLE
        repeatable: false
~~~~
## Enchantment Challenge
This challenge is progressed by the player enchanting an item in an enchantment table. When a player enchants, the plugin will register one progress towards the target and add it to [that players progress]().
### Template
~~~~
    challenge$enchanment-challenge:
        name: Example
        description: 
            - This is a template for the enchanment-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You receive $reward$ XP toward your battle-pass.
        gui-mat: ENCHANTMENT_TABLE
        repeatable: false
        specific-items:
             - AIR
~~~~
### Specific items
If you only want to progress this challenge when the player enchants certain items, there is a String List located at the bottom of the Enchantment Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player enchants ANY items, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) you wish the player to enchant.
## Play Time Challenge
This challenge is progressed simply by the player playing a certain amount of time, measured in minutes. This is a rigorous task to be performed every second by the plugin so the [runtime value in the config]() decides how often the played minutes should be added to the player progress towards the target, but it's always added after the player leaves the server.
### Template
~~~~
    challenge$play-time-challenge:
        name: Example
        description: 
            - This is a template for the play-time-challenge. $player$ has $progress$ / $target$ minutes.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You receive $reward$ XP toward your battle-pass.
        gui-mat: WATCH
        repeatable: false
~~~~
## Mob Kill Challenge
This challenge is progressed by the player killing mobs.
# FAQ
## What does "index" or "index of" mean?
When referring to every number leading to the index of a number, I'm referring to a list of numbers up until said number minus 1. (Example: The index of the number 9 is 8, meaning that every number leading to that index is 0,1,2,3,4,5,6,7,8.