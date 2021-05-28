
# Summary of week 11 sprint

## Alvaro
This week I worked on the location, I made the location uses the GPS sensor instead of the wifi so that it also works in offline mode. This also makes the location more accurate. Next, I worked on the transitions between activities, added buttons to go back to the main menu when there were none, and disabled the back button for all activities. In the process of doing these tasks, I also managed to solve some bugs, refactor code, remove unused code, and add documentation to undocumented functions.

## Arnaud
This week, I continued working on the friend list, add some new features and improving the overall implementation. I added user informations about the user's friends such as their score and the number of played games. The biggest part of this week's work was to be able to add a button next to each friend who is currently hosting a game near the user, given a threshold distance. I also implemented a new Location service to be able to mock the location provider to be able to only show games that are near the user in the game list. The tests then were simpler to code.

## Gauthier
This week I started to solve bugs that we caught last week, for example, the remaining time not resetting after each game or the multiple coins showing their questions at the same time... I then went on to make sure that the offline mode worked as well as the offline mode, this took a lot of time as there was a lot of testing to do.

## Johann
This week I first merged my task from the previous week which took a bit more time than expected because of some unplanned cirrus errors. Then I added some more detailed explanation to the user in case of refused authentication from Firebase. Lastly, I added a listener that detects when disconnected from the Firebase database and displays a toast to the user.

## Rafael
This week I did a lot of different things. I finally pushed a PR that had a dependency on an abstracted LocationService (as in, we finally made the abstraction this week, so I could use it on my code and push the PR). Then I removed useless attributes such as: address, animal and color from the User creation process and I updated the profile Activity to better represent this. Finally I created a small information dialogue box with some simple and arguably trivial instructions on how to play the game, meant for any lost souls who have no idea. 
On a last note, I know it technically doesnt count for the sprint, cause I did this after lunch on friday, but I made a whole animated splashscreen that you see when you first open the app, that I think looks pretty sick.

## Stefan
This week I focused first on making the circle shrink in time rather than shrinking each time a coin is removed from the map. I also continued testing the app in-depth and found a few bugs that some of us fixed ( location not updating when we move, the remaining time to play not being the same for everyone to name a few).