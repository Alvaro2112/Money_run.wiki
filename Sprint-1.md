# Summary of week 1 sprint


## Alvaro

I implemented the main menu interface where the user will be able to start a game and see different things, such as his stats or his profile. I struggled a bit implementing the sliding menu for this interface and I found it especially complicated to test the activities. Finally, I was not able to link this interface with the login interface as the login interface has not been merged yet with the master branch. I think for next time we should try to coordinate better to avoid these kinds of bottlenecks.

## Arnaud
This week, I added a class that implements a permission requester for the user. I also added some instrumented tests related to this class. It took me a lot of time to figure out how to add these tests and code coverage still does not reach the threshold. I was not able to link the authentication service to the database because the code was not yet merged with the master branch.

## Gauthier
I implemented the login interface where the user will input its login and password, he can also go to a signup page from there. The testing took a lot of time since testing activities was new for me.

## Rafael
This week I started working on the google authentication service and got it working, but due to starting the work late in the week, I was not able to merge it in time for the demo.

## Stefan
This week I created a first draft class Player that will, later on, be revisited, but should represent a user playing the game. I also created an interface for the player profile where all the attributes of the player are present, for now, there is not much only name address, game played, and the number of died games but all this should be revisited and reevaluated it is only a first taste of what a player class should look like.

