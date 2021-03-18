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