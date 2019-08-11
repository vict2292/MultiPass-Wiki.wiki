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
        name: Example
        description: 
            - This is a template for a blockbreakchallenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: STONE_PICKAXE
        repeatable: false
        specific-items:
            - AIR
    challenge$block-place-challenge:
        name: Example
        description: 
            - This is a template for a block-place-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: STONE
        repeatable: false
        specific-items:
            - AIR
    challenge$level-gain-challenge:
        name: Example
        description: 
            - This is a template for a level-gain-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: EXP_BOTTLE
        repeatable: false
    challenge$enchanment-challenge:
        name: Example
        description: 
            - This is a template for the enchanment-challenge. $player$ has $progress$ / $target$.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: ENCHANTMENT_TABLE
        repeatable: false
        specific-items:
             - AIR
    challenge$play-time-challenge:
        name: Example
        description: 
            - This is a template for the play-time-challenge. $player$ has $progress$ / $target$ minutes.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: WATCH
        repeatable: false
    challenge$mob-kill-challenge:
        name: Example
        description: 
            - This is a template for the mob-kill-challenge. $player$ has $progress$ / $target$ kills.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: SULPHUR
        repeatable: false
        specific-mobs:
            - AIR
    challenge$player-kill-challenge:
        name: Example
        description: 
            - This is a template for the player-kill-challenge. $player$ has $progress$ / $target$ kills.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: DIAMOND_SWORD
        repeatable: false
    challenge$flower-pot-challenge:
        name: Example
        description: 
            - This is a template for the flower-pot-challenge. $player$ has potted $progress$ / $target$ flowers.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: RED_ROSE
        repeatable: false
    challenge$fishing-challenge:
        name: Example
        description:
            - This is a template for the fishing-challenge. $player$ has caught $progress$ / $target$ fish.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: RAW_FISH
        repeatable: false
        specific-items:
            - AIR
    challenge$smelting-challenge:
        name: Example
        description: 
            - This is a template for the smelting-challenge. $player$ has smelted $progress$ / $target$ items.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: IRON_INGOT
        repeatable: false
        specific-items: 
            - AIR
    challenge$crafting-challenge:
        name: Example
        description: 
            - This is a template for the crafting-challenge. $player$ has crafted $progress$ / $target$ items.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: WORKBENCH
        repeatable: false
        specific-items:
            - AIR
    challenge$travel-challenge:
        name: Example
        description: 
            - This is a template for the travel-challenge. $player$ has walked $progress$ / $target$ blocks.
        target: 300.0
        reward: 200.0
        reward-message: You have completed the $name$ challenge! You recieve $reward$ XP toward your battle-pass.
        gui-mat: LEATHER_BOOTS
        repeatable: false
        movement-statistics:
            - WALK_ONE_CM
            - CROUCH_ONE_CM
            - SPRINT_ONE_CM
```
# config.yml
```yaml
max-battlepasses: 9.0
active-battlepasses:
    0:
        battlepass-settings:
            name: Free BattlePass
            description:
            missing-perm-description:
                - "You do not own this BattlePass"
                - "You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: 
            enchanted: false
            gui-mat: DIRT
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: $tier$.
            default-description:
                - Gives you nothing
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bppoof $player$'
            default-reward-message: You have recieved absolutely nothing for completing this challenge.
        tiers:
    8:
        battlepass-settings:
            name: Premium BattlePass
            description: 
            missing-perm-description:
                - "You do not own this BattlePass"
                - "You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: bp.premium
            enchanted: false
            gui-mat: STONE
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: $tier$.
            default-description: 
                - Gives you nothing
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bppoof $player$'
            default-reward-message: You completed level $tier$ in the $pass$!
        tiers:
battlepass-template:
        battlepass-settings:
            name: BattlePass
            description: 
            missing-perm-description:
            - "You do not own this BattlePass"
            - "You can buy it at www.ourstore.com"
            missing-perm-gui-mat: BARRIER
            permission: 
            enchanted: false
            gui-mat: STONE
        tiers-amount: 50.0
        tier-gui-slots: 36.0
        recompile-tiers: true
        recompile-settings:
            default-tiercap: 200.0
            default-name: $tier$.
            default-description: 
                - Gives you nothing
            default-gui-mat: GOLD_BLOCK
            default-locked-mat: BARRIER
            default-reward: 'bbpoof $player$'
            default-reward-message: You completed level $tier$ in the $pass$!
        tiers:
```