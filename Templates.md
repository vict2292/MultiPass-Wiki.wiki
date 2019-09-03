# Introduction
This page contains all of the default config files.

# challenges.yml
```yaml
daily:
    max-challenges: 9
    challenge-gui-slots: 9
    slots:
        0: {}
        1: {}
        2: {}
        3: {}
        4: {}
        5: {}
        6: {}
        7: {}
        8: {}
weekly:
    max-challenges: 27
    challenge-gui-slots: 27
    slots:
        0: {}
        1: {}
        2: {}
        3: {}
        4: {}
        5: {}
        6: {}
        7: {}
        8: {}
        9: {}
        10: {}
        11: {}
        12: {}
        13: {}
        14: {}
        15: {}
        16: {}
        17: {}
        18: {}
        19: {}
        20: {}
        21: {}
        22: {}
        23: {}
        24: {}
        25: {}
        26: {}
all-challenges:
    challenge$block-break-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for a blockbreakchallenge. %player% has %progress% / %target%."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: STONE_PICKAXE
        repeatable: false
        specific-items:
            - AIR
    challenge$block-place-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for a block-place-challenge. %player% has %progress% / %target%."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: STONE
        repeatable: false
        specific-items:
            - AIR
    challenge$level-gain-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for a level-gain-challenge. %player% has %progress% / %target%."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: EXP_BOTTLE
        repeatable: false
    challenge$enchanment-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the enchanment-challenge. %player% has %progress% / %target%."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: ENCHANTMENT_TABLE
        repeatable: false
        specific-items:
             - AIR
    challenge$play-time-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the play-time-challenge. %player% has %progress% / %target% minutes."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: WATCH
        repeatable: false
    challenge$mob-kill-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the mob-kill-challenge. %player% has %progress% / %target% kills."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: SULPHUR
        repeatable: false
        specific-mobs:
            - AIR
    challenge$player-kill-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the player-kill-challenge. %player% has %progress% / %target% kills."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: DIAMOND_SWORD
        repeatable: false
    challenge$flower-pot-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the flower-pot-challenge. %player% has potted %progress% / %target% flowers."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: RED_ROSE
        repeatable: false
    challenge$fishing-challenge:
        name: "&2Example"
        description:
            - "&2This is a template for the fishing-challenge. %player% has caught %progress% / %target% fish."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: RAW_FISH
        repeatable: false
        specific-items:
            - AIR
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
    challenge$player-death-challenge:
        name: "&2Example"
        description: 
            - "&2This is a template for the player-death-challenge. %player% has died %progress% / %target% times."
        target: 300.0
        reward: 200.0
        reward-message: "&2You have completed the %name% challenge! You receive %reward% XP toward your battle-pass."
        gui-mat: SKULL_ITEM
        repeatable: false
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
# tiers.yml
```yaml
max-battlepasses: 9.0
active-battlepasses:
    0:
        battlepass-settings:
            name: "&2Free BattlePass"
            description:
                - "&2Tier %tier% / 50"
            missing-perm-description:
                - "&2You do not own this BattlePass"
                - "&2You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: 
            enchanted: false
            gui-mat: DIRT
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: "&2%tier%."
            default-description:
                - "&2Gives you nothing"
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bppoof %player%'
            default-reward-message: "&2You completed level %tier% in the %pass%!"
        tiers:
    8:
        battlepass-settings:
            name: "&2Premium BattlePass"
            description:
                - "&2Tier %tier% / 50"
            missing-perm-description:
                - "&2You do not own this BattlePass"
                - "&2You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: bp.premium
            enchanted: false
            gui-mat: STONE
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: "&2%tier%."
            default-description: 
                - "&2Gives you nothing"
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bppoof %player%'
            default-reward-message: "&2You completed level %tier% in the %pass%!"
        tiers:
battlepass-template:
        battlepass-settings:
            name: "&2BattlePass"
            description: 
            - "&2Tier %tier% / 50"
            missing-perm-description:
            - "&2You do not own this BattlePass"
            - "&2You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: 
            enchanted: false
            gui-mat: STONE
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: "&2%tier%."
            default-description: 
                - "&2Gives you nothing"
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bppoof %player%'
            default-reward-message: "&2You completed level %tier% in the %pass%!"
        tiers:
```
# config.yml
```yaml
runnable-interval: 12000
gui-settings:
    daily-challenge:
        button-name: Daily Challenges
        button-lore: $daily-challenges$.
        button-material: BOOK
        enchanted: false
    weekly-challenge:
        button-name: Weekly Challenges
        button-lore: $weekly-challenges$.
        button-material: BOOK
        enchanted: false
    tiers:
        button-name: Tiers
        button-lore: 
            - View the different BattlePasses and your progression.
        button-material: GOLD_NUGGET
        enchanted: true
    backward-button:
        name: Backward
        lore: 
            - Go one page to the left.
        gui-mat: ARROW
    forward-button:
        name: Forward
        lore: 
            - Go one page to the right.
        gui-mat: ARROW
titles:
    fade-in-time: 0.5
    fade-out-time: 0.5
    showTime: 3.0
rotation:
    daily:
        rotations-minute: 0
        rotation-hour: 20
    weekly:
        rotation-minute: 0
        rotation-hour: 20
        rotation-day: SUNDAY
tier-complete-message-type: TITLE
challenge-complete-message-type: CHAT
commands:
    admin:
        bpadd:
            message: Added $add-progress$ to $player$! 
            help: Command not formatted correctly. Should be either '/bpadd <progress> <pass-id>' for you as target, or '/bpadd <player> <progress> <pass-id>' for target player. ('/bpcheck' to view all BattlePasses and their respective IDs).
            battle-pass-id-not-found: The ID provided does not refer to any BattlePasses.
            target-receive-message: $player$ has sent you $add-progress$ progression towards the $pass$!
        bpreload:
            message: Reloading the configs
        bppoof:
            message: Poof! 
    user:
        bp:
            message: 
        bpcheck:
            message: The active BattlePasses and their retrospective IDs are:
        bpopen:
            message:
            help: Command not formatted correctly. Should be '/bpcheck <pass-id>' ('/bpcheck' to view all BattlePasses and their respective IDs)
            missing-permission: $player$ does not own $pass$ with the ID $pass-id.
            battle-pass-id-not-found: The ID provided does not refer to any BattlePasses.
```