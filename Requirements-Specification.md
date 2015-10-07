From eclass:

Describe, using detailed textual use cases, the tasks for completing each type of entry. For each user story in the project description, add a reasonable set of verifying tests. For easier reference (such as in planning), number the use cases and user stories. This information will likely evolve and should be maintained up-to-date in your team wiki. A "surprise" change will be introduced after project part 2.

Code is required: write mock jUnit tests for your use cases. It should show the intent of the code to implement the use case. Test values, smoke tests are not enough.

Inventory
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
Exceptions:  
3. If System is not connected to web  
3.1. System notifies user it is not connected to web  
3.2. System loads inventory from cache  
3.3. System continues to step 2  
Qualities: System loads inventory from an offline cache if there is no connection to the web  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.02.01, US 1.03.01  
Notes  
Open Issues  

Friends
 - 5 cases

Browse Search Inventories of Friends
 - 4 cases

Trade With Friends
 - 9 Cases

Photographs of Items
 - 5 cases

Offline Behaviour
 - 3 cases

Configuration
 - 2 cases
