# Summary of week 3 sprint

## Alvaro

This week I worked on the logic and the interface behind the riddles the player will have to solve. First, I had to find a database of questions that had both the questions, the answer, and the dummy answers. Once I found an appropriate database of questions I looked at how they were structured and thought about how they would be stored in the database so that I could implement an efficient Riddle class. Then I started implementing the interface the player will see when asked to solve the riddle, the implementation itself was not very complicated but as usual, tests took most of my time. Then I finally made the interface display the correct question and answers (ie. the number of answers can also change so there is sometimes fewer buttons than ususal) depending on the Riddle and have the correct behavior (ie. the correct answer button dismissed the popup, but it's not always the same button, it depends on ton the Riddle). This last part when quite smoothly and I did not encounter any major issues

