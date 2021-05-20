# Summary of week 9 sprint

## Alvaro

This week I worked on the backend of the weather widget. This was not a trivial task, especially considering that it had to be asynchronous and that using the "previous location" was not good enough. I encountered some problems using the GPS location as it would not update correctly, but switching to the network locations solved this issue. I also encountered a lot of issues while testing this code since cirrus does not have network location capabilities. I was eventually able to fix this. Overall, it was a very busy week but this was expected. 

## Arnaud

This week, I added a filter to the list of games. You can type any string in a field and find available games that contain the given string. I also implemented the fact that games that are too far away from the user are not displayed in the list of games. The implementation of functionalities went smoothly, but It took a huge amount of time to debug tests. Tests on Cirrus always failed because of Localization problems, whereas tests on a local emulator worked fine. 
I added an attribute to the User class that defines a list of friends. This will be useful for the following tasks, where the goal is to be able to see friends and join their games. I also added tests related to this part.

## Gauthier
This week I started by making the coin's value change in function of it's distance to the center of the game, I then added a leaderboard inside the game so that players can see each other scores. I had still 1 hour left so I fixed visual bugs inside the game lobby.

## Johann
This week, I wanted to adapt the codebase so that the testing would not pollute the database. For that I wanted to make the Database go offline. I ran into a lot of problems and couldn't have a satisfying result by the end of the sprint.

## Stefan
This week I started by finishing last week's work, that is to make the non-hosts go to the map that the host launched, there was a bit of an issue with non-hosts not seeing coins that were present. Then I spent a huge amount of time trying to add a circle around the players that indicates the perimeter of the game, that is inside which the coins are generated, I thought this would be a fairly easy task since we should draw the circle at every update, and make it shrink by a certain factor, turns out this is way harder since the layering is not quite trivial to understand and once the circle appears the coins disappear, and shrink is not dynamic but stop the flow of execution and this took way for time then necessary, so maybe this nice to have feature will be discarded if I don't come up with a more trivial solution.

## Rafael
This week I implemented the Weather Widget front-end. That is, Alvaro did everything that had to do with connecting to the server with HTTP and getting back the json and deserializinh it. I had to setup the UI and actually display the weather, as well as handle the asynchronicity of the display. The difficult part was that I had just one day to do it since Alvaro finished his code late into the week. In all fairness I don't blame him, since he clearly had the harder part of the code to write and test. It was mostly easy, except for the image. I had to dig around a lot and I spent a lot of time trying to get it until the end when I gave up, I'll do it next week.