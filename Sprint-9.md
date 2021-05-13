# Summary of week 9 sprint

## Alvaro

This week I worked on the backend of the weather widget. This was not a trivial task, especially considering that it had to be asynchronous and that using the "previous location" was not good enough. I encountered some problems using the GPS location as it would not update correctly, but switching to the network locations solved this issue. I also encountered a lot of issues while testing this code since cirrus does not have network location capabilities. I was eventually able to fix this. Overall, it was a very busy week but this was expected. 

## Arnaud

This week, I added a filter to the list of games. You can type any string in a field and find available games that contain the given string. I also implemented the fact that games that are too far away from the user are not displayed in the list of games. The implementation of functionalities went smoothly, but It took a huge amount of time to debug tests. Tests on Cirrus always failed because of Localisation problems, whereas tests on a local emulator worked fine. 
I added an attribute to the User class that defines a list of friends. This will be useful for the following tasks, where the goal is to be able to see friends and join their games. I also added tests related to this part.

## Gauthier
This week I started by making the coin's value change in function of it's distance to the center of the game, I then added a leaderboard inside the game so that players can see each other scores. I had still 1 hour left so I fixed visual bugs inside the game lobby.