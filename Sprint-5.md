# Summary of week 5 sprint


## Johann
This Sprint, I first changed the player methods so that there are setters that change a player attribute in the Database as well. It took me slightly more time than expected mainly because I first thought that I would change the codebase but after seeing potential problems with other people's branches I decided to overload the setters instead.

Secondly, I worked on randomly set coins location for the game. The main difficulty being that the purpose is to avoid putting them in locations that are not available for the user. The main problem is that querying for a feature at a certain location is not possible it must be done at a certain position on the phone screen. So among the problems that took me time to figure out is that the map must be first moved to the location of interest and then some feature can be queried only with a certain level of zoom. When I moved the map during the tests, with Thread.sleep calls. But the map has to be moved in the codebase and it is asynchronous and don't work for now. Having spent more than 10 hours on this task, I couldn't afford to spend more and didn't manage to finish it for the end of this sprint