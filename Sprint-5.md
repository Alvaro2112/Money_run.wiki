# Summary of week 5 sprint

## Arnaud
This week, I modified the game class to be able to define a host player. This host player will have access to custom methods to setup, edit, start the game for example. For this to be able to work, I figured out that we need to have an instance of a player for the application's user, which was never implemented. This player instance must be consistent with the firebase authentication, and I started to implement it. This will take more time to be fully operational.

I also finished to refactorize the implementations of the opened games list and new game creation, and added tests related to this part.

## Gauthier
This week I began by refactoring the map activity by creating parent classes to reduce the amount of functions in the map activity we use. Then, I added a way to see if we are near coins or other landmarks in the map, this was done thanks to the callback that is called every time we update the player's position so there will be no latency in the game. I then added a end of game screen where the player's score of the game, which is the sum of the values of the coins the player collected, is shown then the player's score and other values are updated in the database. This took me more time then I had planned for because the database is a bit tricky to test and use but it was a good introduction to it.

## Johann
This Sprint, I first changed the player methods so that there are setters that change a player attribute in the Database as well. It took me slightly more time than expected mainly because I first thought that I would change the codebase but after seeing potential problems with other people's branches I decided to overload the setters instead.

Secondly, I worked on randomly set coins location for the game. The main difficulty being that the purpose is to avoid putting them in locations that are not available for the user. The main problem is that querying for a feature at a certain location is not possible it must be done at a certain position on the phone screen. So among the problems that took me time to figure out is that the map must be first moved to the location of interest and then some feature can be queried only with a certain level of zoom. When I moved the map during the tests, with Thread.sleep calls. But the map has to be moved in the codebase and it is asynchronous and don't work for now. Having spent more than 10 hours on this task, I couldn't afford to spend more and didn't manage to finish it for the end of this sprint