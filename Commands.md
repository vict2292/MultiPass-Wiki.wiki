# Introduction

This page contains information and descriptions of all commands and how to set up their properties.

# All Commands

Commands are separated into an admin and a user pool. The "config properties"-header, points to the commands properties in *config.yml*. If there are different ways to execute a command, it will be separated by a ", ".

## Admin

### /bpreload

**Usage:** /\<command>

**Description:** Reloads the configs. A restart is better, but for small changes to the config, it can be handy.

**Permission:** bp.admin

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the player upon correct execution. ChatColor can be applied.

### /bpadd

**Usage:** /\<command> \<progress> \<pass-id>, /\<command> \<player> \<progress> \<pass-id>

**Description:** Adds \<progress> amount of progress to a player to the BattlePass with the ID \<pass-id>. If a player is not specified, it will default the casting player and add progress to them.

**Permission:** bp.admin

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the player upon correct execution. ChatColor as well as below syntax can be applied.

###### "help":

The message that will be sent to the player upon incorrect execution. ChatColor can be applied.

###### "battle-pass-id-not-found":

The message that will be sent to the player upon trying to add progress to a BattlePass that doesn't exist. ChatColor can be applied.

###### "target-receive-message":

The message sent to \<player> after command execution. ChatColor can be applied as well as relevant syntax. 

##### <u>Syntax:</u>

| Syntax         | Translations                 |
| -------------- | ---------------------------- |
| %add-progress% | The added amount of progress |
| %target%       | The target player            |
| %pass%         | The name of the targetted BattlePass |
| %pass-id%      | The ID of the BattlePasses   |
| %tier%         | The current tier of the target player |
| %progress%     | The current player progress (after activation) |

### /bppoof

**Usage:** /\<command> \<player>

**Description:** Sends the 'poof' message to \<player>. Used as a template in the tier rewards.

**Permission:** bp.admin

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the player upon correct execution. ChatColor can be applied.

### /bprotate

**Usage:** /\<command> \<period>, /\<command> \<period> \<period>

**Description:** Forcibly clears the given periods' progress much like the [periodic rotates]().

**Permission:** bp.admin

**Periods:** 'daily', 'weekly' (any case, without quotations).

**<u>Config properties:</u>**

###### "message":

The message which will be sent to the player upon correct execution. ChatColor can be applied. Below syntax can be applied.
###### <u>Syntax:</u>

| Syntax    | Translations       |
| --------- | ------------------ |
| %periods% | The chosen periods |

###### "no-periods-granted":

The message which will be sent to the player upon not providing any periods.

## User

### /bp

**Usage:** /\<command>

**Description:** Opens the BattlePass GUI.

**Permission:** bp.user

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the player upon correct execution. ChatColor can be applied.

### /bpcheck

**Usage:** /\<command>

**Description:** Shows each and every active BattlePass and their id's. Useful for using commands that require the pass-id's.

**Permission:** bp.user

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the player upon correct execution. ChatColor can be applied.

### /bpopen

**Usage:** /\<command> \<pass-id>

**Description:** Opens the BattlePass with the ID \<pass-id>. Only usable to a player that has said BattlePass.

**Permission:** bp.user

##### <u>Config properties:</u>

###### "message":

The message which will be sent to the casting player upon correct execution. ChatColor and [tier syntax]() can be applied.

###### "help":

The message which will be sent to the casting player upon incorrect execution. ChatColor can be applied.

###### "missing-permission":

The message which will be sent to the casting player upon the other player missing permission. Can use syntax.

###### "battle-pass-id-not-found:"

The message sent to the casting player when the BattlePass ID provided does not exist.

##### <u>Syntax:</u>

| Syntax    | Translations                  |
| --------- | ----------------------------- |
| %player%  | The targeted players          |
| %pass%    | The name of the provided pass |
| %pass-id% | The ID of the provided pass   |