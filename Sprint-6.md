# Summary of week 6 sprint

## Alvaro

This week I worked on what the user sees when he or she answers a riddle and what happens in each case (correct or incorrect answer). The user is now told if the answer is correct and if it is not he is shown the correct answer. The implementation of this was not too complex, I wrote some tests and everything worked perfectly locally.
But for some reason, the tests did not work on cirrus and they failed without any helpful error. So to find what was causing this I had to slowly remove lines to see what was the cause of the error, this took a long time since I had to wait for cirrus each time. I finally found that for some reason cirrus did not like when I setVisibility() of linearLayouts, I made sure the layouts were well constrained but this did not seem to be the error. I never found why this was a problem but I found a workaround. I used different popups instead of the same popup with hidden views. In the end, I got the tests to pass, but it was a very painful process to find why they were falling in the first place.


