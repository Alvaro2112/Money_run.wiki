# Summary of week 8 sprint

## Alvaro

This week I first worked on implementing a separate User and Player class. Before this, we had a Player class that would represent both a User and a Player in a specific game. Now these functionalities are separated, a User is persistent and represents a user of the app and a Player is only created when an instance of a Game is launched and is deleted when the game is deleted, it is also associated to the User that created it. This makes the whole code more modular and also avoids sending unnecessary data to the Database. This was not very complicated to do but took a lot of time since it implicated reworking the whole codebase. My second and last task involved implementing how the Host of a Game would Initialize a Game when launched. I made that only a host can launch a game and that as soon as the host launches a Game he and only he generates the coins to be placed on the map and then uploads them to the database for other to read. This was not very complicated, I faced some issues with the coin generating function but nothing major.

## Arnaud

This week I finished working on the leaderboard in the menu activity. Its main goal is to provide to the user a list of the best users, ranked by overall scores. I finished working on the design of the activity, the button from the main menu to be able to access to it, and some other cosmetics for example to overline the user if they are in the top players. I added tests related to the activity, which did not lead to any problem whatsoever.
My second task was to change how the ID of a game is defined in the database, to be able to link a game from its host in a smarter way. Even if this is a fairly simple task, I had to wait for the merge of some other task, which did not happen before Thursday evening. I will therefore need to continue this after the meeting.
