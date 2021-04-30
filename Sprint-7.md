# Summary of week 7 sprint

## Alvaro

This week I worked on the attributes of the player that are kept locally and not synced with the database, for this, I first tried to use the @Exclude tag but this did not seem to work so I quickly changed course to not waste any time. I implemented a class that will be instantiated locally and that contains all of these attributes. As part of my tasks, I also had to create all the functions necessary for a player to know what coins are available to him, (The list of coins stored in the database will not always match what you are actually allowed to see) some coins that are lost (wrong answer on riddle) by a player will not be seen by this player and the list of coins available to this player should be updated accordingly, for this purpose I created functions in the LocalPlayer class to take care of this. After all of this, I integrated this class and its logic in the MapActivity where all the game logic is currently happening. Finally, after some research and reading some documentation I wrote some rules for the database, these make a lot of tests fail (Expected behavior) and these tests should be modified to respect said rules in the next sprint.

## Arnaud

This week, I implemented a game builder to ease the creation of games, as they began to have a large number of attributes. This task was orthogonal to any other tasks and was fairly easy, so no problems arose. I then implemented a main leaderboard to sort the n first players with highest overall scores. We had a disagreement about some classes named Leaderboard that meant different things to some of us, which led to confusion. At the end, I decided to create a new Leaderboard that had nothing to do with the previous implementations. I did not finish implementing tests, so I will need to continue this during next sprint.

## Gauthier
This week I worked on implementing an offline map so that our app has offline feature. I wrote an activity that downloads the map around the player's location and another one that takes this downloaded map and display it but  I could not finish this task because I didn't manage to test the downloaded map features. I expect to finish it early next week and move on to new tasks then.

## Johann
This week I first completed the task about keeping coins synchronized and then moved on to set up the database for offline uses. Most of the work was reading the documentation understand it and think about which part were to be used for our project. Coding was very minimal. Then problems arose. The first one took me a couple hours to fix which was adapting the tests to the changes. The problem I couldn't solve is Android Studio based. Some tests are not found and I checked that it was also the case (just for me) on master 