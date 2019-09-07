# Introduction

This page explains the properties and different sections of the "config.yml" file. 

# Runnable and rotations

On the top of the "config.yml" file you'll find the "runnable-interval" and further down you should see the "rotation"-section. The runnable-interval determines how often a check should be triggered in ticks (1 second = 20 ticks, usually). Setting too few ticks to the "runnable-interval" can be harsh on the server, so be careful as to not lower it too much (I recommend 10-15 minutes in ticks). Setting the value to, for example, 12000, will make it so that every 12000 ticks, aka. 10 minutes, the plugin will check if you exceeded the rotation time.

## Rotation time

The rotation time is determined in the "rotations"-section. There will, underneath that, be a "daily"-section and a "weekly"-section. These determine the time of each of the [Challenge Periods](D:\Github\BattlePass.wiki\Challenges.md). They are in a 24-hour-clock format. Days are in a string format. Every time the runnable-interval is reached, the plugin will go ahead and check if the server passed the rotation hour and if so, reset all player progress.

## Runnable challenges

Some challenges (notably the Play Time Challenge and the Travel Challenge) are statistics which are checked periodically with the "runnable-interval" as well.

# GUI-Settings

In the plugin when you execute command "/bp", you'll be greeted with the menu. Here you can configurate the different buttons and their contents as well as some general configurations.

## Daily, Weekly and Tiers

These three buttons are all shown in the same menu and share similar properties. 

### "button-name":

The name of the button. ChatColor can be applied.

### "button-lore":

The lore of the button. ChatColor can be applied as well as the [challenges syntax](#challenges-syntax) for each of their retrospective challenges.

### "button-material":

The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the button. Must be all uppercase.

### "enchanted":

Must be either true or false. Determines whether or not the button material is enchanted.

## Scrolling buttons

Throughout the plugin, you'll find multiple places where there might be a multipage setup (Daily/Weekly Challenges, BattlePasses, Tiers). To scroll through these pages, there will be located two buttons in the lower left and lower right corner. The buttons are named "backward-button", which is the one that will go to the previous page, and "forward-button", which is the one that will go to the next one. The properties beneath are used commonly for all of them:

### "name":

The name of the button. ChatColor can be applied.

### "lore":

The lore of the button. ChatColor can be applied.

### "gui-mat":

The [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) that will be used to illustrate the button. Must be all uppercase.

# Message Types and Titles

In the file "config.yml", you'll find a "title"-section as well as two values named "tier-complete-message-type" and "challenge-complete-message-type". These can be set to "TITLE" (without quotations) if you want the message to be through a title, or "CHAT" (without quotations) if you want the message to be sent as a chat message. Can also be set as nothing or anything else really, if you don't want to show it at all.

## Title properties

In regards to showing titles, there are a couple of settings that can be configured as to how they behave under the "title"-section. 

### "fade-in-time":

The amount of time it takes for the title to fade in.

### "show-time":

The amount of time the title is active after fade-in before it fades out.

### "fade-out-time":

The amount of time the title takes to fade out.

# Commands continued...

Check out the [commands page](https://github.com/vict2292/MultiPass/wiki/Commands) for a guide of the "commands"-section of the "config.yml" file.