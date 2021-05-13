# Summary of week 9 sprint

## Arnaud
This week, I added a filter to the list of games. You can type any string in a field and find available games that contain the given string. I also implemented the fact that games that are too far away from the user are not displayed in the list of games. The implementation of functionalities went smoothly, but It took a huge amount of time to debug tests. Tests on Cirrus always failed because of Localisation problems, whereas test on a local emulator worked fine. 
I added an attribute to the User class that defines a list of friends. This will be useful for the following tasks, where the goal is to be able to see friends and join their games. I also added tests related to this part.