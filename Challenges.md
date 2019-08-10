# Introduction
This page contains everything you'd want to know about challenges and how to use the "challenge.yml" config file in your BattlePass folder.
# Creating and configuring challenge periods
There is a wide span of challenges that you can use, but first, it is important to understand how they are set up. If you open your "challenge.yml" file you should see a bunch of already setup sections that you just have to fill in.
## Challenge periods
Above everything, you should see the challenge periods "daily" or "weekly" these correspond to how long a challenge is active before it resets all progress. See [rotate periods]() in configs for how and when these are triggered.
## Challenge properties
Underneath the Challenge Periods, you should find the properties of that period.
### "max-challenges":
These are the maximum amount of active challenges that are active at once. Any challenges beyond the index of this numeric value will not be loaded. This works in tandem with ["challenge-gui-slots"](#challenge-gui-slots) and determines the number of pages to be created (Example: If "max-challenges" is 18 and "challenge-gui-slots" is 9, there will be created two pages of 9 challenges).
### "challenge-gui-slots":
The number of slots in the inventory used to illustrate the pool of challenges for this challenge period. See ["max-challenges"](#max-challenges) for how these work together.
### "slots"
# All Challenges
These are all the challenges that you can put in the active daily or weekly pool. 