**October 14, 2015**  
Attendance:
All here  

Feedback:  
Got full marks due to fixes  
Storyboard still has possible changes (Label main view better)  
Couple more use cases on storyboard  
License added to glossary  

Plans:  
Can add links to files within wiki  
Currently organizing weekly meetings  
Next part due in two weeks  
Get a better idea what to do for UML  
Don't store data in UI  
Should be working on actual project during this time as well  

**October 21, 2015**  
Attendance:  
All here  

What have we done:  
UML, we all worked on it together  
No coding done so far  
Plan to create activities this weekend  

UML Check:  
Don't need getters and setters, just stuff that does other things.  
Category == genre  
Moved away from context menu on each screen.  
Need to add controllers (separate from activities)  
Need to show all activities, as well as other extraneous views.  
Split it up better, i.e. organize models, views and controllers better  
Could use stubs to describe relationships (moving classes so they flow better is preferred)  

Questions:  

How should search work. Should it search only a selected friend or everyone with the item online?  
A: Both, since once one works the other is easy  

How does elastic search work:  
A: Everything stored online, also need to be cached locally for offline use. It's buggy and annoying.  

Should we get everything at once or just grab specific stuff as we need it? (from the server)  
A: Can either grab everything or have a sync stack to update periodically as needed. Appears as though  queries work.  

What will we work on before next week?  
MVCify the UML  
Add controllers   
tip: anything you interact with should probably have a controller  
**look at the rubric!!** 

**October 28, 2015**  

Attendance:  
All here

Feedback:  
Move UML apart for clarity  
Make a wiki page for UML, storyboard, etc  
Keep it up to date  

Next Checkpoint:  
Already started, have all activities  
Need UI tests  
Network Connectivity is planned  
Everyone is doing their own tests  
Main buttons are laid out in xml files  
Individual model assignments are next  

Questions:  
How will trades be stored?  
- All trade objects stored on server, be able to retrieve them by ID later  
- Current/Not Current Bool  

How many things need to be handled?  
- Can't think of a way to easily test an absurd amount, so hand test load is enough

Remarks:  
Make sure to update old UML, tests, storyboard as things change  
Best test to ensure it works is run it on an actual phone  
Bring questions for next week  

**November 4, 2015**  

Attendance:  
All here  

Previous Feedback:  
added a link to UML in wiki  

Working on assignment:  
Learned stuff by starting for example elastic search  
Just doing some network stuff to have it done ahead of time  
 - don't spent too much time if it's a roadblock  

Do we have to write tests for activities?  
yes, for use cases we plan on having done  

Done all tests for stuff we want done for this checkpoint  

Been writing model type classes  
Have most activities set up too, buttons don't do anything yet  
All using the same SDK, would be good if it ran on the lab machines  
 - Wont be a strict requirement for it to run on labs  
If it won't run, we can be made to create a video demonstrating it running  
Don't have to redo the storyboard/UI for actual conditions  
UML still needs to be updated  
Code needs to be documented  
Can auto generate Javadoc  
Can put license on all files through github  

**November 18, 2015**  
Attendance:  
All here  

Comments:  
Documentation is good  
Code is a bit behind  
Code is good though 
No really weird bugs, mostly just didn't run  
Ran fine, didn't have to change things  
UI is okay  (could change a few colours) Ben will do it later.  
Using just the button for settings (not the menu at the top)  
Documentation is missing a few introductory comments at the start of files to see what they do  
Javadoc is generated in android studio  
Don't worry about documenting test cases  
Some tests are broken, Ben knows and is fixing his  (got full marks regardless)  
UML is okay, all files are covered, methods are covered  
Having a thread problem with saving, it doesn't actually save to the server yet  


Release Planning:  
It's for your own good  
Need to plan for the new stuff  
Chose option 2  (top traders and cloning)  
More potential for things to go wrong in geolocation  
Also the ones you are required to do  
Not entirely sure what he means by "borrow"  
Might be a good idea to ask on the forum to clarify the "borrow" term

What are we working on now?:  
Dominic: Offline storage, online storage is done already    
Victoria/Jake: Photos  
   Have stuff for taking a photo?
   Can start the android camera, and take the photo received 
Ben: Writing new requirements, making a "new user" prompt on a new person logging in  
Mason:  Async task  
David: Edit trade

Questions:
After the demo do we have a week to correct?  
Yes

Due date is the 30th, demo is the Wednesday after 

What is manager's favourite?  
Think its Ians pick about the favourite group, can spy on them if you want on github  
 
**Keep the documentation updated!**  

**November 18, 2015**  
Attendance:  
All here 

Comments:  
Dominic hasn't done much due to projects for other classes  
Bens stuff is mostly done  editing users works  
Trades are mostly done  needs to add trades still  
Friends is going well 
Elastic Search works, just need to write to files offline
Inventory is basically done
Ben is starting top traders  
Jake is doing photos with victoria  
 Note: Use the default android camera, not a new one  

**It is due on Monday!**
Try not to add features after monday
The bonus video needs to be on there before the demo  
No UML sequence diagram!  

