# Introduction
This page contains everything you'd want to know about challenges and how to use the "challenge.yml" config file in your BattlePass folder.
# Creating and configuring challenge periods
There is a wide span of challenges that you can use, but first, it is important to understand how they are set up. If you open your "challenge.yml" file you should see a bunch of already setup sections that you just have to fill in.
## Challenge periods
Above everything, you should see the challenge periods "daily" or "weekly" these correspond to how long a challenge is active before it resets all progress. See [challenge periods](https://github.com/vict2292/BattlePass/wiki/Configs#runnable-and-rotations) in configs for how and when these are triggered.
## "max-challenges":
These are the maximum amount of active challenges that are active at once. Any challenges beyond the index of this numeric value will not be loaded. This works in tandem with ["challenge-gui-slots"](#challenge-gui-slots) and determines the number of pages to be created (Example: If "max-challenges" is 18 and "challenge-gui-slots" is 9, there will be created two pages of 9 challenges).
## "challenge-gui-slots":
The number of slots in the inventory used to illustrate the pool of challenges for this challenge period. See ["max-challenges"](#max-challenges) for how these work together.
## "slots":
These are all the different challenge slots, which is where you will be placing the challenges. Not to be confused with the inventory slots, these slots correspond to the numbers leading up to the index of ["max-challenges"](#max-challenges). How challenges are configured and setup is explained beneath.
# Creating and configuring Challenges
Now that we know where the challenges are supposed to go, we can proceed by creating some. Under [All Challenges](#all-challenges), you will find all of the configuration sections of each challenge. 
![](https://media.giphy.com/media/jO1qnYfFnhac1P3ySS/giphy.gif)

Here we will explore the properties of the challenge:
## Challenge Type
While this may easily be confused with the name of the challenge, this is a value that MUST remain untouched. This is an identifier for the plugin to see that a certain challenge event must be checked and it's, therefore, crucial that they are not switched around or messed with at all. This challenge type is written as "challenge$CHALLENGETYPENAME" and must be directly underneath [the "slots"-section of the challenge periods](#slots) (Example: the Block Break Challenge's challenge type is called "challenge$block-break-challenge".) after which all of the challenge properties must be located beneath that (For example, the path for the Block Break Challenge as a daily challenge in the 3rd slot should be: "daily.slots.2.challenge$block-break-challenge).
## Challenge properties
Here is where you're able to change and tweak properties.
### "name":
The name that is given to the challenge. This can be identical to another. Relevant [syntax](#syntax) can be applied.
### "description":
The description is given to the challenge. It must be formatted as a String List and can apply relevant [syntax](#syntax).
### "target":
This is the target amount to complete the challenge. See [All Challenges](#all-challenges) for the format of each challenge's target. This value must be numeric or the challenge will be completed immediately.
### "reward-message":
The message will be relayed to the player completing the challenge upon completion. It can be either a title or a chat message determined on the [config entry](). The relevant syntax can be applied here.
### "gui-mat":
The [Material](https://helpch.at/docs/1.8/org/bukkit/Material.html) will be used in the GUI to illustrate this challenge. Must be all uppercase.
### "repeatable":
It must be either true or false. This determines whether or not the challenge will be able to be continuously beaten after completion, thereby creating an always completable challenge, although it will still be reset upon [rotation time](https://github.com/vict2292/BattlePass/wiki/Configs#runnable-and-rotations).
### Specifics and unique entries
In a lot of cases, these previously mentioned properties aren't all the challenges entail. There may be another one listed below everything else. What these entries mean will be explored under the corresponding challenge in [All Challenges](#all-challenges).
## Important!!!
Do NOT move, remove or rename ANYTHING beneath the "all-challenges" section in the bottom of the _challenges.yml_ file. These can be used as templates to COPY up and be put in the active slot pool, but not anything else.
# All Challenges
These are all the challenges that you can put in the active daily or weekly pool.
## Block Break Challenge
This challenge is progressed by the player breaking a block. Each time a block is broken, the plugin will register one progress towards the target and add it to that player's progress.
### Template
~~~~yaml
  challenge$block-break-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for a blockbreakchallenge. %player% has %progress% / %target%.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: STONE_PICKAXE
    repeatable: false
    specific-items:
    - AIR
~~~~
### Specific materials
If you only want to progress this challenge when the player breaks certain blocks, there is a String List located at the bottom of the Block Break Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player breaks ANY block, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to destroy.
## Block Place Challenge
This challenge is progressed by the player placing a block. Each time a block is placed, the plugin will register one progress towards the target and add it to that player's progress.
### Template
~~~~yaml
challenge$block-place-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for a block-place-challenge. %player% has %progress% /
      %target%.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: STONE
    repeatable: false
    specific-items:
    - AIR
~~~~
### Specific materials
If you only want to progress this challenge when the player places certain blocks, there is a String List located at the bottom of the Block Place Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player places ANY block, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to place.
## Level Gain Challenge
This challenge is progressed by the player gaining and progressing a level with the in-game XP (not to be confused with gaining tiers or any other plugin-based level gain). When a player levels up, the plugin will register one progress towards the target and add it to that player's progress.
### Template
~~~~yaml
    challenge$level-gain-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for a level-gain-challenge. %player% has %progress% /
      %target%.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: EXP_BOTTLE
    repeatable: false
~~~~
## Enchantment Challenge
This challenge is progressed by the player enchanting an item in an enchantment table. When a player enchants, the plugin will register one progress towards the target and add it to that players progress.
### Template
~~~~yaml
challenge$enchanment-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the enchanment-challenge. %player% has %progress%
      / %target%.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: ENCHANTMENT_TABLE
    repeatable: false
    specific-items:
    - AIR
~~~~
### Specific items
If you only want to progress this challenge when the player enchants certain items, there is a String List located at the bottom of the Enchantment Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player enchants ANY items, simply write AIR as the only entry into the list. Otherwise, add [the Materials](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to enchant.
## Play Time Challenge
This challenge is progressed simply by the player playing a certain amount of time, measured in minutes. This is a rigorous task to be performed every second by the plugin so the [runtime value in the config]() decides how often (in [ticks](https://minecraft.gamepedia.com/Tick)) the played minutes should be added to the player progress towards the target, but it's always added after the player leaves the server.
### Template
~~~~yaml
challenge$play-time-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the play-time-challenge. %player% has %progress% /
      %target% minutes.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: WATCH
    repeatable: false
~~~~
## Mob Kill Challenge
This challenge is progressed by the player killing mobs. When the player kills one mob, the plugin will register one progress towards the target and add it to that player's progress.

### Template

```yaml
challenge$mob-kill-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the mob-kill-challenge. %player% has %progress% /
      %target% kills.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: SULPHUR
    repeatable: false
    specific-mobs:
    - AIR
```
### Specific Mobs

If you only want to progress this challenge when the player kills certain mobs, there is a String List located at the bottom of the Mob Kill Challenge properties named "specific-mobs". If you intend the challenge to be progressed every time the player kills ANY mobs, simply write AIR as the only entry into the list. Otherwise, add [the EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) you wish the player to kill.

## Player Kill Challenge

This challenge is progressed by the player killing another. Each time a player is killed, the plugin will register one progress towards the target to the killer and add it to that player's progress.

### Template

```yaml
challenge$player-kill-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the player-kill-challenge. %player% has %progress%
      / %target% kills.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: DIAMOND_SWORD
    repeatable: false
```
## Flower Pot Challenge

This challenge is progressed by the player potting a flower. Whenever a flower is potted, the plugin will register one progress towards the target and add it to that player's progress.

### Template

```yaml
challenge$flower-pot-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the flower-pot-challenge. %player% has potted %progress%
      / %target% flowers.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: RED_ROSE
    repeatable: false
```
## Fishing Challenge
This challenge is progressed by the player catching fish with a fishing rod. Whenever the player catches a fish, the plugin will register progress towards the target and add it to that player's progress.

### Template
```yaml
    challenge$fishing-challenge:
    name: '&2Example'
    description:
    - '&2This is a template for the fishing-challenge. %player% has caught %progress%
      / %target% fish.'
    target: 300.0
    reward: 200.0
    reward-message: '&2You have completed the %name% challenge! You receive %reward%
      XP toward your battle-pass.'
    gui-mat: RAW_FISH
    repeatable: false
    specific-items:
    - AIR
```
### Specific items
If you only want to progress this challenge when the player catches certain items, there is a String List located at the bottom of the Fishing Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player catches ANY item, simply write AIR as the only entry into the list. Otherwise, add [the Material](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to catch.

## Smelting Challenge

This challenge is progressed by the player smelting an item in a furnace. Whenever an item is grabbed from the cooked slot of the furnace, the plugin will register the number of items gathered to the progress towards the target and add it to that player's progress.

### Template

```yaml
    challenge$smelting-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the smelting-challenge. %player% has smelted %progress% / %target% items."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: IRON_INGOT
        repeatable: false
        specific-items: 
            - AIR
```
### Specific items

If you only want to progress this challenge when the player smelts certain items, there is a String List located at the bottom of the Smelting Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player smelts ANY item, simply write AIR as the only entry into the list. Otherwise, add [the Material](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to smelt.

## Crafting Challenge

This challenge is progressed by the player crafting an item in the inventory or a crafting table. Whenever a crafted item is grabbed from the output slot, the plugin will register the number of items gathered to the progress towards the target and add it to that player's progress.

### Template

```yaml
    challenge$crafting-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the crafting-challenge. %player% has crafted %progress% / %target% items."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: WORKBENCH
        repeatable: false
        specific-items:
            - AIR
```
### Specific items

If you only want to progress this challenge when the player crafts certain items, there is a String List located at the bottom of the Crafting Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player crafts ANY item, simply write AIR as the only entry into the list. Otherwise, add [the Material](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to craft.

## Travel Challenge

This challenge is progressed by the player traveling a certain amount of blocks using the Minecraft Statistics. Much like the [Play Time Challenge](#play-time-challenge), checking every time the player moves can quickly become harsh on the server, so like that, this challenge is checked using the [runtime value in the config]() which decides how often (in [ticks](https://minecraft.gamepedia.com/Tick)) the plugin checks for the number of traveled blocks and adds that add it to [the players progress]() towards the target. The progress is measured in meters (blocks).

### Template

```yaml
challenge$travel-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the travel-challenge. %player% has walked %progress% / %target% blocks."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: LEATHER_BOOTS
        repeatable: false
        movement-statistics:
            - WALK_ONE_CM
```
### Specific statistic

In this challenge, you can and must define what type of movement the plugin should listen for. There are a bunch of different movement-based statistics to be placed under "movement-statistics".

#### Movement-based Statistics:

| Statistics              | Descriptions                                |
| ----------------------- | ------------------------------------------- |
| BOAT_ONE_CM             | Travel in a boat                            |
| CLIMB_ONE_CM            | Travel by climbing                          |
| CROUCH_ONE_CM           | Travel while sneaking                       |
| FALL_ONE_CM             | Travel while falling                        |
| FLY_ONE_CM              | Travel while flying                         |
| HORSE_ONE_CM            | Travel while riding on a horse              |
| MINECART_ONE_CM         | Travel in a minecart                        |
| PIG_ONE_CN              | Travel while riding on a pig                |
| SPRINT_ONE_CM           | Travel while sprinting                      |
| SWIM_ONE_CM             | Travel while swimming                       |
| WALK_ON_WATER_ONE_CM    | Travel while walking on water               |
| WALK_ONE_CM             | Travel while walking, sprinting or sneaking |
| WALK_UNDER_WATER_ONE_CM | Travel while walking underwater             |

## Player Damage Challenge

This challenge is progressed by the player getting damaged by various vanilla causes. As the player receives damage, they will be granted the **final** amount (meaning that armor and potion effects **will** apply towards the amount of added progress).

### Template

```yaml
challenge$player-damage-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the player-damage-challenge. %player% has taken %progress% / %target% points of damage."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: ROTTEN_FLESH
        repeatable: false
        capped: true
        damage-causes:
        - AIR
```
### Specific causes

If you only want to progress this challenge when the player takes damage in a certain way, there is a String List located at the bottom of the Player Damage properties named "damage-causes". If you intend the challenge to be progressed every time the player takes ANY type, simply write AIR as the only entry into the list. Otherwise, add [the DamageCause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) you wish the player to cause.

### Capping damage

The "capped"-section, explains whether or not the added progress should be capped at zero health or if it should be the total damage value. Example: Player jumps from a height that gives player 170 damage. Player has a total of 14 health (7 hearts) and therefore dies since 170 - 14 < 0. If "capped" is true, then the player will receive 170 progress towards the challenge. If "capped" is false, then the player will receive 14 progress, since that was the amount of actual health subtracted.

## Player Death Challenge

This challenge is progressed by the player dying. Anytime a player dies, 1 point of progress is added towards the Player Death Challenge. 

### Template

```yaml
challenge$player-death-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the player-death-challenge. %player% has died %progress% / %target% times."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: SKULL_ITEM
        repeatable: false
```

## Consume Challenge

This challenge is progressed by the player eating or drinking an item. Anytime a player does so, 1 point of progress is added to their BattlePass progress.

### Template

```yaml
    challenge$consume-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for a consume-challenge. %player% has eaten %progress% / %target%."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: GRILLED_PORK
        repeatable: false
        specific-items:
            - AIR
```

### Specific items
If you only want to progress this challenge when the player catches consumes certain items, there is a String List located at the bottom of the Consume Challenge properties named "specific-items". If you intend the challenge to be progressed every time the player consumes ANY item, simply write AIR as the only entry into the list. Otherwise, add [the Material](https://helpch.at/docs/1.8/org/bukkit/Material.html) you wish the player to consume.

## Chat Challenge

This challenge is progressed by the player writing a message in chat (no commands). Anytime a player does so, 1 point of progress is added to their BattlePass progress.

### Template

```yaml
  challenge$chat-challenge:
    name: "&2Example"
    description:
      - "&2This is a template for the chat-challenge. %player% has chatted %progress% / %target% times."
    target: 300.0
    reward: 200.0
    reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
    gui-mat: PAPER
    repeatable: false
```

## Milking Challenge

This challenge is progressed by the player milking a cow. Anytime a player does so, 1 point of progress is added to their BattlePass progress.

### Template

```yaml
challenge$milking-challenge:
    name: "&2Example"
    description:
      - "&2This is a template for the milking-challenge. %player% has milked %progress% / %target% cows."
    target: 300.0
    reward: 200.0
    reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
    gui-mat: MILK_BUCKET
    repeatable: false
```

## Shearing Challenge

This challenge is progressed by the player shearing a Mushroom Cow or Sheep. Anytime a player does so, 1 point of progress is added to their BattlePass progress.

### Template

```yaml
    challenge$shearing-challenge:
    name: "&2Example"
    description:
      - "&2This is a template for the shearing-challenge. %player% has sheared %progress% / %target% sheep."
    target: 300.0
    reward: 200.0
    reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
    gui-mat: WOOL
    repeatable: false
    specific-mobs:
        - SHEEP
        - MUSHROOM_COW
```

### Specific items

If you only want to progress this challenge when the player shears a certain mob, there is a String List located at the bottom of the Shearing Challenge properties named "specific-mobs". If you intend the challenge to be progressed every time the player shears any mob, write SHEEP and MUSHROOM_COW into the list. If not, remove them accordingly to what you want the player to shear.

# Dependency Challenges

The challenges below are all dependent on other plugins and are therefore purely optional. To run each of these challenges, their retrospective plugin **must** be present in the server, although you can set them up without it, albeit without much function.

## Vote Challenge

This challenge ties in with the [Votifier](https://dev.bukkit.org/projects/votifier)-plugin by [_ForgeUser7829585](https://dev.bukkit.org/members/_ForgeUser7829585/reputation) and its VotifierEvent. VotifierEvent is run every time a player votes on your server and adds 1 progress towards the Vote Challenge for each vote. This can be done offline and online. 

### Template

```yaml
challenge$vote-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the vote-challenge. %player% has voted %progress% / %target% times."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: BEACON
        repeatable: false
```
# Example Adding a Block Break Challenge to the daily rotation

# Syntax

These are keywords that you are able to use within the relevant section. You can also use ChatColor on top of everything.

| Syntax     | Translations                                                 |
| ---------- | ------------------------------------------------------------ |
| %player%   | The player that is viewing, or completing the challenge.     |
| %progress% | The amount of progress the player has towards the challenge target. |
| %target%   | The target value of the challenge.                           |
| %name%     | The name of the challenge.                                   |
| %reward%   | The reward command of the challenge.                         |

# Example - Adding a Block Break Challenge:
In this gif below, I showcase a scenario in which I add the Block Break Challenge to the daily challenges and configure it:

# FAQ

## What does "index" or "index of" mean?
When referring to every number leading to the index of a number, I'm referring to a list of numbers up until said number minus 1. (Example: The index of the number 9 is 8, meaning that every number leading to that index is 0,1,2,3,4,5,6,7,8.

## What is player progress and where is it stored?
When progressing a challenge, the amount of progress will be added to the _data.yml_ file, which is where it will be stored for use.