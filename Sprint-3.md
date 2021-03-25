# Summary of week 3 sprint

## Alvaro

This week I worked on the logic and the interface behind the riddles the player will have to solve. First, I had to find a database of questions that had both the questions, the answer, and the dummy answers. Once I found an appropriate database of questions I looked at how they were structured and thought about how they would be stored in the database so that I could implement an efficient Riddle class. Then I started implementing the interface the player will see when asked to solve the riddle, the implementation itself was not very complicated but as usual, tests took most of my time. Then I finally made the interface display the correct question and answers (ie. the number of answers can also change so there is sometimes fewer buttons than ususal) depending on the Riddle and have the correct behavior (ie. the correct answer button dismissed the popup, but it's not always the same button, it depends on ton the Riddle). This last part when quite smoothly and I did not encounter any major issues


## Stefan

This week I have created an interface for registering the player after one has just signed in, that is after the check that the email and password are valid and putting them into the database a new window appears where the user can input his name address... on submit (and after checking the fields are all filled) the user should arrive in the the game's main menu and have a player object associated to it identifiable in the database by his unique id that is generated on upon registering, now all this info can be view in the previously implemented profile page.
