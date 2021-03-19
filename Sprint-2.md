# Summary of week 2 sprint

## Alvaro

This week I worked on the interface to join existing games, I created a scrolling view to fit any amount of games we would need. I encountered a few issues when testing the button because I had not used any constraints and Cirrus uses a smaller display window which lead it to not see the button. Finally, I also fixed a few issues with the app and performed some basic refactoring of the code.


## Arnaud

This week I worked on adding some tests related to the implementation of permissions in week 1. I set up a Cloud Firestore database, which took less time than expected. I tried adding a basic instance of code that adds something to the database from the application and then test it with instrumented tests. I did not go into details and had many problems along the way.



## Gauthier

This week I worked on creating the map and all the functions I could think about for it (adding markers, getting the player location, etc..). I also wrote tests for this, unfortunately, I couldn't run the tests as I have still not gotten the android maps API key from google...
I also added more tests to what I had done in Week 1. 


## Johann

This week I had planned on finishing and merging what I had done on the Sign Up interface and on the database aspects. On the Sign-Up, I intended it to be rather quick with just adding some tests and merging it. I initially tried to test the authentication with the firebase emulator but didn't succeed in that, so after a couple of hours, I gave up for now and just tested it the best way I could using the true authentication service. I added a couple of features, notably a more refined input checker and error display. A weird Android studio and virtual bug also took me a few hours to fix. And what also didn't go at all according to plan was the merging where I encountered a huge deal of errors which took me quite some time to fix.
As a result, I not only far exceeded the 3 hours I thought this would take but the 8 hours as well. Thus the database aspect is not ready to be merged.

## Rafael

This week I had planned on testing the google authentication class and then merging it with the email authentication by creating a UI where you can choose your sing in method. I did not succeed in testing the google authentication even though I largely surpassed the 6 hours that I had to spend on it. I got some help from assistants later on in the week, but I had already spent enough time on the project. To remediate the fact that I couldn't merge my feature, I added a feature which is the title screen for the app, which was a part of my google auth that I could test. I also did some UI fixes to make everything more pretty.

## Stefan

This week I have been working on testing the display of the player profile, it should display all the attributes of the player once it has a profile(this has not been implemented yet but I did some hardcoded tests that check if all the player fields are present they are being displayed) and a message saying the player profile has not been created yet or is not present in the database. Different tests were made to see if clicking the display profile button works: when clicked the player profile activity should be displayed (checks if right things display on a valid player and on a non-valid one). Furthermore, I added a class Game that is just a draft representation of what our Game instance should look like, it has a few fields where the player list is currently the most important one, I also added a draft class Riddle and added a list of riddles in the Game class for later purpose.

## Summary

This week we really improved on the team structure. We held both of our scrum meetings in accordance with what we had said and most importantly, we enforced the rule of no more PRs after Wednesday night, which ensured that by Thursday everything was merged and we could have a working demo of the app.
Otherwise, it was a very frustrating week as many team members had troubles with testing their code in various ways.