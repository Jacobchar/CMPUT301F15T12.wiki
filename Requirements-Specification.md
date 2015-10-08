From eclass:

Describe, using detailed textual use cases, the tasks for completing each type of entry. For each user story in the project description, add a reasonable set of verifying tests. For easier reference (such as in planning), number the use cases and user stories. This information will likely evolve and should be maintained up-to-date in your team wiki. A "surprise" change will be introduced after project part 2.

Code is required: write mock jUnit tests for your use cases. It should show the intent of the code to implement the use case. Test values, smoke tests are not enough.

**Inventory**  
Use Case: ViewInventoryAndItems  
Participating Actors: User  
Goal: User views their Inventory and the items within it  
Trigger: User presses the Inventory Button  
Pre-Condition: User has logged in  
Post-Condition: On Success, Inventory is displayed  
Flow:  
1. System loads most recent inventory from the web  
2. System displays inventory for user  
3. User browses and chooses a specific inventory item  
4. System displays specific item for user  
Exceptions  
1. If System is not connected to web  
1.1. System notifies user it is not connected to web  
1.2. System loads inventory from cache  
1.3. System continues to step 2  
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.02.01, US 1.03.01  
Notes  
Open Issues  
  
Use Case: AddItemToInventory  
Participating Actors: User  
Goal: User adds an Item to their inventory  
Trigger: User presses the add Item button in their inventory  
Pre-Condition: User has logged in and has an item to add  
Post-Condition: On Success, the new item is added to the users inventory  
Flow:  
1. System prompts user to enter item information, as well as choose a category that it falls in  
2. User enters the required information  
3. System asks user if they want to share the item  
4. User agrees  
5. Systems saves the item in the users inventory and displays the item for the user  
Exceptions:  
2. User enters no information  
2.1. System notifies the user that there was no information entered  
2.2. System returns User to main inventory page  
4. User declines to share item  
4.1. System marks item as private  
4.2. System continues to 5  
Qualities: System saves a cache of the inventory after an item is added  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.01.01, US 1.03.01, US 1.06.01  
Notes  
Open Issues  
  
Use Case: EditInventoryItem  
Participating Actors: User  
Goal: User edits the information of a particular item in their inventory  
Trigger: User presses the edit button after navigating to an item  
Pre-Condition: User has logged in, Item the user wants to edit exists  
Post-Condition: On Success, the item is updated with the inputted information  
Flow:  
1. System prompts User to enter new item information    
2. User enters new Item information  
3. System updates information for the item  
4. System displays item for User  
Exceptions  
2. User does not enter new information  
2.1. System keeps previously entered information for item  
2.2. System sends user to the item page  
Qualities: System saves the new item information  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.01.01, US 1.04.01  
Notes  
Open Issues  

Use Case: DeleteItemFromInventory  
Participating Actors: User  
Goal: User removes an item from their inventory  
Trigger: User presses the delete button on an item page  
Pre-Condition: User has logged in and Is viewing an item in their inventory  
Post-Condition: On Success, the item is deleted from their inventory  
Flow:  
1. System asks User to confirm item deletion  
2. User confirms item deletion  
3. System removes item from inventory  
4. System displays Inventory for User  
Exceptions  
2. User does not confirm Item deletion  
2.1. System displays inventory for User  
Qualities: System loads inventory from an offline cache if there is no connection to the web  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.01.01, US 1.05.01  
Notes  
Open Issues  
  
**Friends**  
Use Case: SearchForUser  
Participating Actors: User    
Goal: User can easily see the trades and inventory of another user  
Trigger: User presses the “Search for User” button   
Pre-Condition: User knows the textual username of the Friend they want to follow, User is logged in  
Post-Condition: User is now viewing the page of another User  
Flow:  
1.	 System prompts the User for the username of the Other User they want to find  
2.	User enters the username for the Other User  
3.	System searches for the Other User and displays their profile  
Exceptions:  
2. User does not enter any name  
2.1. System notifies the User that they did not enter any name  
2.2. System returns the User to the previous page  
3. System does not find any User with the entered username  
3.1. System notifies the User that they were unable to find any Other User with the username  
3.2. System returns the User to the previous page  
Qualities  
Constraints  
Includes  
Extras  
Related Artifacts: US 2.01.01, US 2.05.01  
Notes  
Open Issues  
  
Use Case: AddFriend  
Participating Actors: User  
Goal: User adds another User   
Trigger: User presses the “Add as Friend” button  on another Users Page  
Pre-Condition: User had navigated to another Users page, User is logged in  
Post-Condition: User is now Friends with the other user, and can track their trades and inventory  
Flow:   
1.	 System asks User to confirm adding the Other User as a Friend  
2.	User confirms that they want to add the Other User as a Friend  
3.	System adds the Other User to the Users Friends List and notifies User that it has added  
4.	System displays the new Friends profile  
Exceptions:  
2. User does not confirm that they want to add the Other User as a friend  
2.1. System returns the user to the Other Users profile  
Qualities  
Constraints  
Includes  
Extras  
Related Artifacts: US 2.02.01, US 2.05.01  
Notes  
Open Issues  
  
Use Case: CreateProfile  
Participating Actors: User  
Goal: User creates a profile with login information, to save their contact and location information, as well as let others view their information and inventory  
Trigger: User presses the “Create Profile” button on the login screen   
Pre-Condition: User has not created a profile before  
Post-Condition: User is now viewing their created profile  
Flow:  
1.	System prompts User to enter a Username and password  
2.	User enters a Username and password  
3.	System verifies the Username and password  
4.	System prompts User to enter Contact and location Information  
5.	User enters information  
6.	System save the information in the Users profile  
7.	System notifies User that they have created a profile  
8.	System displays the Users profile to them  
Exceptions:  
2. User does not enter a Username or Password  
2.1. System notifies User that they did not enter sufficient information  
2.2. System returns to step 1  
3. System finds a previously created profile with the entered Username  
3.1 System notifies the User that there is already a profile with the entered Username  
3.2 System returns to step 1  
5. User does not enter any information  
5.1. System notifies the User that they did not enter the required information  
5.2 System returns to step 4  
Qualities  
Constraints  
Includes  
Extras  
Related Artifacts: US 2.04.01  
Notes  
Open Issues  
  
Use Case: ViewOwnProfile  
Participating Actors: User  
Goal: User can see their own profile  
Trigger: User presses the “My Profile” button   
Pre-Condition: User is logged in  
Post-Condition: User is now viewing their own profile  
Flow:  
1. System prompts the User for the username of the Other User they want to find  
2. User enters the username for the Other User  
3. System searches for the Other User and displays their profile  
Exceptions:  
Qualities  
Constraints  
Includes  
Extras  
Related Artifacts: US 2.04.01  
Notes  
Open Issues  
  
Use Case: RemoveFriend  
Participating Actors: User  
Goal: User removes a Friend from their Friends list  
Trigger: User presses the “Remove as Friend” button on the Other Users profile  
Pre-Condition: User is logged in, the Other User is in their Friends list  
Post-Condition: User is no longer Friends with the Other User  
Flow:  
1.	System asks User to confirm that they want to remove the User from their friends list  
2.	User confirms that they want to remove the Friend  
3.	System removes the User from their friends list and notifies the User  
4.	System returns the User to the Other Users profile  
Exceptions:  
2. User does not confirm that they want to remove the Friend  
2.1 System returns to the Other Users profile    
Qualities    
Constraints  
Includes  
Extras  
Related Artifacts: US 2.03.01, US 2.05.01  
Notes  
Open Issues  
  
Use Case: TrackOtherUser  
Participating Actors: User  
Goal: User is able to track the profile of another User  
Trigger: User presses the “Track User” button on the Other Users profile  
Pre-Condition: User is logged in, User has navigated to the Other Users Profile  
Post-Condition: User is now tracking the Other User  
Flow:  
1. System asks the User to confirm that they want to track the Other User  
2. User confirms that they want to track the Other User  
3. System adds the Other User to the Users Tracked Users list  
4. System notifies the User that the Other User has been added to the Tracked Users list  
5. System returns the User to the Other Users profile  
Exceptions:  
Qualities  
Constraints  
Includes  
Extras  
Related Artifacts: US 2.01.01, US 2.05.01  
Notes  
Open Issues   
   
Browse Search Inventories of Friends  
Use Case: SearchFriendsInventoryByCategory  
Participating Actors: User  
Goal: Look at all the items in a particular category in a Friends Inventory  
Trigger: Press the “Category” button on their Friends Inventory Page
Pre-Condition:  User is logged in, User is friends with the Other User  
Post-Condition: User is looking at all the items in the particular category of the Inventory of the Friends  
Flow:    
1.	 System displays a list of categories, and requests the User to choose one  
2.	User chooses a category  
3.	System displays all the Friends Inventory items that are in that category  
Exceptions:    
2. User does not choose a category  
2.1. System returns the User to their Friends Inventory  
Qualities  
Constraints    
Includes    
Extras    
Related Artifacts:  US 1.06.01, US 03.01.01, US 3.01.02, US 03.02.01  
Notes    
Open Issues    
  
Use Case: SearchFriendsInventoryByQuery  
Participating Actors: User  
Goal: Look at all the items in a Friends Inventory that fits a textual query  
Trigger: Press the “Search” button on their Friends Inventory Page  
Pre-Condition:  User is logged in, User is friends with the Other User  
Post-Condition: User is looking at all the items that fit the Textual Query  
Flow:    
1.	 System prompts the user to enter their query  
2.	User enters a query to search by  
3.	System checks their database and returns any items that fit the query  
Exceptions:     
2. User does not enter a query  
2.1. System notifies user they did not enter any query  
2.2. System returns user to their Friends Inventory  
3. System is unable to find any items that fit the query  
3.1. System notifies User that there were no items in the Friends Inventory that fit the query  
3.2. System returns User to their Friends inventory page  
Qualities    
Constraints    
Includes      
Extras    
Related Artifacts:  US 03.01.01, US 3.01.03, US 03.02.01  
Notes   
  
Trade With Friends
 - 9 Cases

Photographs of Items
 - 5 cases

Offline Behaviour
 - 3 cases

Configuration
 - 2 cases
