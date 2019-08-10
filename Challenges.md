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
While this may easily be confused with the name of the challenge, this is a value that MUST remain untouched. This is an identifier for the plugin to see that a certain challenge event must be checked and it's, therefore, crucial that they are not switched around or messed with at all. This challenge type is written as "challenge$CHALLENGETYPENAME" and must be directly underneath [the "slots"-section of the challenge periods](#slots) (Example: the Block Break Challenge's challenge type is called "challenge$block-break-challenge".).
# All Challenges
These are all the challenges that you can put in the active daily or weekly pool. 
# FAQ
## What does "index" or "index of" mean?
When referring to every number leading to the index of a number, I'm referring to a list of numbers up until said number minus 1. (Example: The index of the number 9 is 8, meaning that every number leading to that index is 0,1,2,3,4,5,6,7,8.