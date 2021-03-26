# Summary of week 3 sprint

## Alvaro

This week I worked on the logic and the interface behind the riddles the player will have to solve. First, I had to find a database of questions that had both the questions, the answer, and the dummy answers. Once I found an appropriate database of questions I looked at how they were structured and thought about how they would be stored in the database so that I could implement an efficient Riddle class. Then I started implementing the interface the player will see when asked to solve the riddle, the implementation itself was not very complicated but as usual, tests took most of my time. Then I finally made the interface display the correct question and answers (ie. the number of answers can also change so there is sometimes fewer buttons than usual) depending on the Riddle and have the correct behavior (ie. the correct answer button dismissed the popup, but it's not always the same button, it depends on ton the Riddle). This last part when quite smoothly and I did not encounter any major issues


## Arnaud
This week I implemented a way to create a new instance of a game into the database, given some principal game attributes. When trying to join a game, the user can see a list of all currently opened games. The implementation is working fine, but I still need to add tests related to the work done this week as the basic implementation took some time.
We did not thought into much details about tasks related to the database, which made us rethink the tasks we had to do for the week. Because my work was dependent of other tasks, we had to modify some tasks and this process made me loose some time, having to reorganize code. Next time, I will try to break my work into smaller tasks.

## Gauthier
This week I implemented the leaderboard interface, it took some time until I found out about ListViews, testing also took some time as always. I then moved on to continue working on the map features, I have added functions that let us interact with it easily for example to add coins on it. I have tested it on my computer and the tests pass but on GitHub, they don't pass for some reason. I also spent some time refactoring small things in the menu

## Johann
This week I implemented the sign-in logic and finished the basic database proxy for players. The sign-in went without any problem whatsoever and as such was completed in very little time. On the other hand, the database proxy was extremely laborious, and solving testing problems and problems generally took a lot of time. Surprisingly, some of the problems I met while trying to implement it are still inexplicably there like for example some onCompleteListeners seems never to complete their tasks

## Rafael
This week I meant to work on the game lobby UI, whereby clicking on a game in the join game popup, you get transported to a lobby where you can see other players waiting and launch the game once there are enough players. The biggest problem I encountered was not realizing that in order to do this, we needed a multitude of dependencies which had not been coded yet. Therefore I started working on one of those which is being able to push all the critical game data to a database and get it back, I implemented a proxy to allow you to to this, as well as separating the Game class into two classes, notably Game and GameData which is a data structure for Game. I will have to start testing both classes next week as this week involved a lot of theoretical and conceptual work.


## Stefan

This week I have created an interface for registering the player after one has just signed in, that is after the check that the email and password are valid and putting them into the database a new window appears where the user can input his name address... on submit (and after checking the fields are all filled) the user should arrive in the game's main menu and have a player object associated to it identifiable in the database by his unique id that is generated on upon registering, now all this info can be view in the previously implemented profile page.
