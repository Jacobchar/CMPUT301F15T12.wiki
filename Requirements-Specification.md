# 1. Inventory
## Use Case 1.1: ViewInventoryAndItems  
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
1.2. System loads inventory from local cache  
1.3. System continues to step 2  
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.02.01, US 1.03.01  
Notes  
Open Issues  
  
## Use Case 1.2: AddItemToInventory  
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
5. System saves the item in the users inventory and uploads inventory changes
6. System displays the item for the user  
Exceptions:  
2. User enters no information  
2.1. System notifies the user that there was no information entered  
2.2. System returns User to main inventory page  
4. User declines to share item  
4.1. System marks item as private  
4.2. System continues to 5
5. System is not connected to web
5.1. System notifies user that they are not connected
5.2. System saves inventory change to local cache
5.3. Upon connection to web, System uploads local inventory cache to system
Qualities: System saves a cache of the inventory after an item is added  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.01.01, US 1.03.01, US 1.06.01, US 9.01.01  
Notes  
Open Issues  
  
## Use Case 1.3: EditInventoryItem  
Participating Actors: User  
Goal: User edits the information of a particular item in their inventory  
Trigger: User presses the edit button after navigating to an item  
Pre-Condition: User has logged in, Item the user wants to edit exists  
Post-Condition: On Success, the item is updated with the inputted information  
Flow:  
1. System prompts User to enter new item information    
2. User enters new Item information  
3. System updates information for the item and uploads changes to web 
4. System displays item for User  
Exceptions  
2. User does not enter new information  
2.1. System keeps previously entered information for item  
2.2. System sends user to the item page  
3. System is not connected to web
3.1. System notifies user it is not connected to web
3.2. System saves edited item in the local cache
3.3. Upon connection to web, System uploads item changes to web
Qualities: System saves the new item information  
Constraints  
Includes  
Extras  
Related Artifacts: US 1.01.01, US 1.04.01  
Notes  
Open Issues  

## Use Case 1.4: DeleteItemFromInventory  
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
  
# 2. Friends
## Use Case 2.1: SearchForUser  
Participating Actors: User    
Goal: User can easily see the trades and inventory of another user  
Trigger: User presses the “Search for User” button   
Pre-Condition: User knows the textual username of the Friend they want to follow, User is logged in  
Post-Condition: User is now viewing the page of another User  
Flow:  
1. System prompts the User for the username of the Other User they want to find  
2. User enters the username for the Other User  
3. System searches for the Other User and displays their profile  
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
  
## Use Case 2.2: AddFriend  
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
  
## Use Case 2.3: CreateProfile  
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
  
## Use Case 2.4: ViewOwnProfile  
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
  
## Use Case 2.5: RemoveFriend  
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
  
## Use Case 2.6: TrackOtherUser  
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
   
# 3. Browse Search Inventories of Friends
  
## Use Case 3.1: BrowseFriendsInventory   
Participating Actors: User    
Goal: Look at all the items in a Friends Inventory    
Trigger: Press the "Inventory" Button on a Friends Profile  
Pre-Condition:  User is logged in, User is friends with the Other User    
Post-Condition: User is looking at all the items in a Friends Inventory  
Flow:    
1. System loads the Friends Inventory from the web  
2. System displays the Inventory to the User   
Exceptions:      
1. System is not connected to web  
1.1. System notifies User it is not connected to the web  
1.2. System loads the Friends Inventory from the Local Cache  
1.3. System Displays the Inventory to the User  
   
1.2. Local Cache has no copy of the Friends Inventory  
1.2.1. System notifies the User that there is no Local Cache of the Friends Inventory  
1.2.2. System returns User to the Friends Profile   
   
Qualities: Systems saves the Friends Inventory to the local cache upon successful loading from web    
Constraints    
Includes    
Extras    
Related Artifacts: US 2.05.01, US 9.03.01
Notes    
Open Issues    

## Use Case 3.2: SearchFriendsInventoryByCategory  
Participating Actors: User  
Goal: Look at all the items in a particular category in a Friends Inventory  
Trigger: Press the “Category” button on their Friends Inventory Page
Pre-Condition:  User is logged in, User is friends with the Other User  
Post-Condition: User is looking at all the items in the particular category of the Inventory of the Friends  
Flow:    
1. System displays a list of categories, and requests the User to choose one  
2. User chooses a category  
3. System displays all the Friends Inventory items that are in that category  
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
  
## Use Case 3.3: SearchFriendsInventoryByQuery  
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
  
# 4. Trade with Friends  
  
## Use Case 4.1: OfferTrade
Participating Actors: User  
Goal: User offers a trade with a Friend 
Trigger: User Presses the Trade Button in another Friends Inventory
Pre-Condition: User has logged in, User is Friends with another User, User is Viewing the Friends Inventory  
Post-Condition: On Success, a trade request is sent  
Flow:  
1. System requests the User to choose the Item(s) they want to receive from the Friends Inventory and the items they want to give to the Friend    
2. User chooses the Items(s) they want to receive and give  
3. System prompts the User to confirm the Trade request
4. User Confirms the Trade request
5. System sends the Trade request to the Friend
Exceptions   
2. The User Enters no items to receive in a trade  
2.1. System prompts User to confirm that they are receiving nothing in the trade  
2.2. User confirms  
2.3. System Continues to Step 3 
  
2. (2) The User Enters no items to give in a trade  
2.1. (2) System prompts User to confirm that they are giving nothing in the trade  
2.2. (2) User confirms  
2.3. (2) System Continues to Step 3   

2.2. (1 & 2) User does not confirm
2.2.1. System notifies User that the trade is not being created
2.2.2. System returns User to the Friends Inventory  

2. User Enters no items to give or receive in a trade  
2.1. System notifies user that they did not enter any items in the trade  
2.2. System returns User to Friends Inventory  
  
4. User does not confirm the trade  
4.1. System notifies the User that the trade is not being created
4.2. System returns User to Friends Inventory  

5. System is not connected to Web
5.1. System notifies User that they are not connected to the web
5.2. System saves the trade to local cache  
5.3. Upon connection to web, System sends the trade to the other user  

Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 4.01.01
Notes  
Open Issues  

## Use Case 4.2: NotifyOwnerOfTradeRequest  
Participating Actors: User  
Goal: As an owner, when a borrower offers a trade I will be notified of the trade.  
Trigger: Owner gets a trade notification  
Pre-Condition: User has logged in, Trade exists  
Post-Condition: Owner is notified of a trade 
Flow:  
1. Borrower creates trade request
2. System notifies owner of trade request.
Exceptions:  
2.1 Other owner's account isn't valid anymore
2.2 Item is no longer available  
Qualities:  Will notify owner when borrower offers a trade.  
Constraints  
Includes  
Extras  
Related Artifacts: US04.02.01   
Notes  
Open Issues  
  
## Use Case 4.3: RespondToTradeRequest  
Participating Actors: User  
Goal: User accepts or declines a proposed trade  
Trigger: User is presented with a pending trade    
Pre-Condition: User has logged in, Trade exists and is still pending    
Post-Condition: Trade is either accepted or declined, other user is notified    
Flow:  
1. Owner declines or accepts trade request  
2. If owner has declined, system presents user with option of pursuing counter trade  
3. User tells system if they want to produce a counter trade  
3.1 If User wants counter trade, produce new trade request with items of declined trade  
4. System notifies other user of owner's decision or counter offer  
4.1 If the trade has been accepted, both parties are emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.  
Exceptions:  
2.1 Other owner's account isn't valid anymore  
2.2 Item is no longer available  
Qualities: System saves information about the trade   
Constraints  
Includes  
Extras  
Related Artifacts:  US04.03.01, US04.04.01, US04.07.01  
Notes  
Open Issues  


## Use Case 4.4: EditTrade   
Participating Actors: User  
Goal: User edits a trade   
Trigger: User clicks edit button on one of their existing trades      
Pre-Condition: User has logged in, Trade exists, User is owner or borrower on said trade.      
Post-Condition: Trade is edited.      
Flow:  
1. User clicks edit button on one of their existing trades  
2. System brings user to editable view of their trade   
3. User edits information about their trade   
4. User clicks save button  
5. System saves information, navigates user back to trades screen   
Exceptions:  
Qualities: System saves information about the trade   
Constraints  
Includes  
Extras  
Related Artifacts:  US04.05.01    
Notes  
Open Issues  

## Use Case 4.5: DeleteTrade      
Participating Actors: User  
Goal: User deletes a trade or counter trade   
Trigger: User clicks edit button on one of their existing trades      
Pre-Condition: User has logged in, Trade exists, User is owner of said trade or counter trade.  
Post-Condition: Trade is deleted, other implicated users are notified    
Flow:  
1. User clicks edit button on one of their existing trades  
2. System brings user to editable view of their trade   
3. User clicks delete button  
4. System saves information, navigates user back to trades screen    
5. System alerts any other implicated users of deletion   
Exceptions:    
Qualities: System deletes information about trade   
Constraints  
Includes  
Extras  
Related Artifacts:  US04.05.01, US04.06.01    
Notes  
Open Issues  

## Use Case 4.6: BrowseTradeHistory      
Participating Actors: User  
Goal: User browses past and current trades involving themselves   
Trigger: User clicks browse trade history button      
Pre-Condition: User has logged in
Post-Condition:
Flow:  
1. User clicks browse trade history button      
2. System presents list of past and current trades in which they are involved as borrower or owner  
Exceptions:    
Qualities: 
Constraints  
Includes  
Extras  
Related Artifacts:  US04.08.01, US04.09.01, US04.12.01  
Notes  
Open Issues  

## Use Case 4.7: BorrowingItemIsTrade    
Participating Actors: User  
Goal: When a user lends an item, it appears as an in progress trade 
Trigger: User lends an item to a friend      
Pre-Condition: User has logged in, friend is logged in  
Post-Condition:
Flow:  
1. Friend asks to borrow the item      
2. User agrees to lending the item  
Exceptions:    
Qualities: 
Constraints: User must have the item in his inventory  
Includes  
Extras  
Related Artifacts:  US04.11.01  
Notes  
Open Issues  

## Use Case 4.8: CompleteBorrowedTrades      
Participating Actors: User  
Goal: User completes a trade when a borrowed item has been returned   
Trigger: User clicks complete trade button      
Pre-Condition: User has logged in  
Post-Condition:  
Flow:  
1. User clicks complete trade button      
2. System completes the trade, returning the item to the original user  
Exceptions:    
Qualities: 
Constraints  
Includes  
Extras  
Related Artifacts:  US04.10.01  
Notes  
Open Issues  

# 5. Photographs of Items  
  
## Use Case 5.1: AttatchPhotoToItem  
Participating Actors: User  
Goal: User attaches photo to an item that they own  
Trigger: User clicks “add photo” button on one of their items  
Pre-Condition: User has logged in, Item the user wants to add photo to exists and is owned by the user  
Post-Condition: On Success, the item is updated with the inputted photo  
Flow:  
1.	User presses add photo button on one of their items  
2.	System presents user with add photo screen, shows user photo if a photo is already uploaded  
3.	User chooses photo and uploads it to system  
4.	System accepts photo if proper conditions met  
5.	System brings user back to main item screen, shows updated photo  
Exceptions:  
2. Photo is not in a valid format (ie. is a .txt file)  
2.1 No photo is presented to the system  
2.3 Photo exceeds 65536 bytes in size.  
Qualities: System attaches photo to item object  
Constraints: User must be owner of specified item  
Includes:  
Extras:  
Related Artifacts: US06.01.01, US06.02.01 
Notes:  
Open Issues:  

## Use Case 5.2: DeleteItemPhoto  
Participating Actors: User  
Goal: User deletes photo attached to item  
Trigger: User presses the delete photo button in photo editing screen  
Pre-Condition: User has logged in, Item the user wants to edit exists, User owns the item, item has a photo uploaded to the system   
Post-Condition: On Success, the item’s photo is deleted  
Flow:  
1.	User clicks delete photo button  
2.	 System removes photo  
3.	System reloads page and shows user that photo has been deleted  
Exceptions  
2. Item doesn’t currently have a photo   
Qualities: System deletes item’s photo  
Constraints  
Includes  
Extras  
Related Artifacts:  US06.03.01 
  
Notes  
Open Issues  

##  Use Case 5.3: CheckPhotoSize  
Participating Actors: System, User  
Goal: Make sure each receipt image file is under 65536 bytes in size.  
Trigger: User submits a photo for an item  
Pre-Condition: User has logged in, Item the user wants to add photo to exists and is owned by the user, user has submitted the photo  
Post-Condition: If it is the correct size, system allows photo to be uploaded, if not, the system will complain to the user  
Flow:  
1.	User submits photo to system  
2.	System checks the size of photo  
3.	System displays to user if the photo is accepted or not  
Exceptions:  
2. Photo is not in a valid format (ie. is a .txt file)  
2.1 No photo is presented to the system  
Qualities: System will only accept photos under 65536 bytes in size.  
Constraints: User must be owner of specified item  
Includes:  
Extras:  
Related Artifacts: US06.04.01 
Notes:  
Open Issues:  

##  Use Case 5.4: ManuallyDownloadPhotos   
Participating Actors: User  
Goal: As a borrower, if photo downloads are disabled, I want the option of manually choosing inventory photos to download.  
Trigger: User clicks on a photo to download     
Pre-Condition: User has logged in, User has automatic photo download disabled   
Post-Condition: If the photo exists, photo gets downloaded for the user      
Flow:  
1.User clicks on valid photo     
2.System ask user if they’d like to download the photo in a dialog    
3.User responds yes or no to the dialog   
3.1 If yes, system downloads photo for user    
3.2 After download, photo is displayed for user    
Exceptions:   
2. No photo is available to download     
2.1 User is not connected to internet   
Qualities: System will download photo for user while photo downloads are disabled.    
Constraints: User must be connected to the internet, photo must be available     
Includes:  
Extras:  
Related Artifacts: US06.05.01  
Notes:    
Open Issues:    

# 6. Offline Behaviour  
##  Use Case 6.1: AddInventoryItemWhileOffline   
Participating Actors: User   
Goal: Make inventory items while offline, and push changes once online.       
Trigger: User makes inventory item while offline    
Pre-Condition: User has logged in, User is offline   
Post-Condition: User is able to save item and the data is uploaded next time they’re online
Flow:   
1. User selects add new item button    
2. System shows add new item page    
3. User fills in the item information and presses save   
4. App communicates that the user is currently offline, and that the data will not be uploaded until the user comes online   
5. System uploads the data when the user comes online next   
Exceptions:    
Constraints:   
Includes:  
Extras:  
Related Artifacts: US09.01.01  
Notes:  
Open Issues:    

##  Use Case 6.2: MakeTradeWhileOffline   
Participating Actors: User   
Goal: Make trades while offline, and push changes once online.       
Trigger: User makes inventory item while offline    
Pre-Condition: User has logged in, User is offline   
Post-Condition: User is able to save trade data and the data is uploaded next time they’re online.   
Flow:   
1. User makes trade, as specified in User Case OfferTrade       
2. User submits trade request      
4. App communicates that the user is currently offline, and that the data will not be uploaded until the user comes online   
5. System uploads the data when the user comes online next   
Exceptions:    
Constraints:   
Includes:  
Extras:  
Related Artifacts: US09.02.01  
Notes:  
Open Issues:    

##  Use Case 6.3: BrowseFriendsInventoriesWhileOffline  
Participating Actors: User   
Goal: Broswe the inventories of friends that I previously looked at.    
   
Trigger: User attempts to browse inventory of friend while offline       
Pre-Condition: User has logged in, User is offline   
Post-Condition: User is able to browse friend’s inventory while offline       
Flow:   
1.  User goes into their saved friends inventories and chooses an inventory   
2. System opens inventory and allows user to browse   
Exceptions:  
2.1 . Inventory of Friend has not yet been cached.    
Constraints:   
Includes:  
Extras:  
Related Artifacts: US09.03.01  
Notes:  
Open Issues:  
  
# 7. Configuration  
  
## Use Case 7.1: SpecifyImageDownloadSettings    
Participating Actors: User  
Goal: Allow the user to specify if they download images or no  
Trigger: User clicks the download settings button   
Pre-Condition: User is logged in, and in settings screen  
Post-Condition: On success, settings choice is saved and implemented  
Flow:   
1.	User chooses download settings button  
2.	System asks user if they would like to automatically download images, or not  
3.	User makes a choice, submits it to system  
4.	System implements the choice, demonstrates to the user that it has save their choice  
Exceptions:   
Qualities: System saves the information, should demonstrate to the user that it has done so (with a dialog box or something similar)  
Constraints:  
Includes:  
Extras:  
Related Artifacts: US10.01.01    
Notes:  
Open Issues:   
  
## Use Case 7.2: EditUserProfile   
Participating Actors: User  
Goal: Allow the user to edit their profile  
Trigger: User clicks the edit profile   
Pre-Condition: User is logged in, and in settings screen  
Post-Condition: On success, new profile changes are saved  
Flow:  
1.	User chooses edit profile button  
2.	System presents an editable version of that user’s profile to the user  
3.	User makes changes to their profile  
4.	User clicks save button  
5.	System saves the profile changes  
6.	System demonstrates that the changes have been saved  
Exceptions:   
Qualities: System saves the information, should demonstrate to the user that it has done so (with a dialog box or something similar)  
Constraints:  
Includes:  
Extras:  
Related Artifacts: US10.02.01  
Notes:  
Open Issues:  

# 8. Geolocation

## Use Case 8.1: FindNearbyItems  
Participating Actors: User  
Goal: Use Geolocation to find items nearby  
Trigger: Press the “Search” button on their Friends Inventory Page  
Pre-Condition: User has GPS turned on, User is looking at a Friend’s inventory  
Post-Condition: On Success, items meeting the search terms within the distance are displayed 
Flow:  
1. System prompts the user to enter their query  
2. User enters a query to search by and a distance to search within  
3. System checks their database for items that fit the query   
4. System returns those items that fit within   
Exceptions  
1. If System is not connected to web   
1.1. System notifies user it is not connected to web    
1.2. System loads inventory from local cache    
1.3. System continues to step 2    
2. User does not enter a query
2.1. System notifies user they did not enter any query  
2.2. System returns user to their Friends Inventory  
3. System is unable to find any items that fit the query  
3.1. System notifies User that there were no items in the Friends Inventory that fit the query  
4. System is unable to find any items that were within the given distance from the User based on the User’s Geolocation    
4.1. System notifies User that there were no items in the Friends Inventory that were within the distance  
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 11.01.01, 11.02.01 , 11.03.01 
Notes  
Open Issues  

## Use Case 8.2: SetItemGeolocation  
Participating Actors: User  
Goal: User can edit the Geolocation of a particular item  
Trigger: Press the “Change Location” button when looking at an item in their inventory  
Pre-Condition: User is looking at an Item in their Inventory  
Post-Condition: On Success, the item’s geolocation will be changed   
Flow:  
1.	System displays a map to the User and prompts them to pick a location  
2.	User picks a location on the map  
3.	System changes the item’s Geolocation to be the selected location  
Exceptions  
1.	System cannot display a map  
1.1.	 System notifies the User that it could not display the map  
1.2.	 System returns the User to the Item  
Qualities: System updates local cache with information from web if connection is available   
Constraints  
Includes  
Extras  
Related Artifacts: US 11.01.01, 11.04.01 
Notes  
  
# 9. Top Trading  
## Use Case 9.1: SeeTopTradingFriends  
Participating Actors: User  
Goal: User can see the top ten friends based on number of successful trades  
Trigger: User Presses the Top Traders button on the Main Menu  
Pre-Condition: User is logged in, User has friends  
Post-Condition: On Success, the list of ten  friends ordered by the number of successful trades  
Flow:   
1.	System prompts the user to choose to look at the top traders in their friends or all users  
2.	User chooses Friends  
3.	System displays a list of the ten friends with the most successful trades ordered by the number of successful trades   
Exceptions  
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 12.01.01 
Notes  
  
## Use Case 9.2: SeeTopTradingUsers  
Participating Actors: User  
Goal: User can see the top ten Users based on number of successful trades  
Trigger: User Presses the Top Traders button on the Main Menu  
Pre-Condition: User is logged in  
Post-Condition: On Success, the list of ten  friends ordered by the number of successful trades  
Flow:  
1.	System prompts the user to choose to look at the top traders in their friends or all users  
2.	User chooses All Users  
3.	System displays a list of the ten users with the most successful trades ordered by the number of successful trades  
Exceptions  
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 12.01.01 
Notes  
  
# 10. Item Cloning   
## Use Case 10.1: CloneItemToInventory  
Participating Actors: User  
Goal: User has a clone of another item put in their inventory  
Trigger: User Long Presses on an Item in another User’s Inventory  
Pre-Condition: User is logged in, User is looking at another User’s inventory  
Post-Condition: On Success, the item the User clicked on is cloned into their inventory  
Flow:  
1.	System asks User if they want to add the pressed item into their inventory  
2.	User presses Yes  
3.	System adds a copy of the object to the User’s inventory    
4.	System notifies User that the item was cloned  
5.	System returns user to the Inventory  
Exceptions  
2.	User Presses No  
2.1.	System dismisses prompt, returns user to the Inventory    
Qualities: System updates local cache with information from web if connection is available  
Constraints  
Includes  
Extras  
Related Artifacts: US 12.01.01 
Notes  
