# Final Release Planning: To Be Completed By November 30th, 2015
## Note: Photo Functionality and Elastisearch partial matching in friends list to be deferred to November 7th.
# Mason:
### Friends List:
~~Get Friends Saving to Server Properly~~    
Implement Elastisearch   
~~Pull up Friends Profile onClick~~
    
### Use Cases:
~~US02.05.01~~     
As an owner or borrower, I will be able to view the profile of anyone I know of including friends.      
    
# Dominic:
### Offline Functionality:
~~Implement Trade/Book Offline Save then Push Functionality~~   
~~Cache Data Locally~~   
Storing Photos Offline    

### Use Cases:
~~US09.01.01~~   
As an owner, I want to make inventory items while offline, and push changes once I get connectivity.    
    
~~US09.02.01~~    
As a borrower, I want to make trades while offline, and push changes online once I get connectivity.    
    
~~US09.03.01~~    
As a borrower, I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.      
     
# Jake:
### Photos:
Make Photos Happen.    
   
### Use Cases:
US06.01.01    
As an owner, I want to optionally attach photographs of items to the item. Photos are optional for items.    
    
US06.02.01    
As an owner, I want to view any attached photograph for an item.   
    
~~US06.03.01~~   
As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.   
   
~~US06.04.01~~    
As a sysadmin, I want each receipt image file to be under 65536 bytes in size.   
    
~~US06.05.01~~   
As a borrower, if photo downloads are disabled, I want the option of manually choosing inventory photos to download.   
   
# David:
### Trades:
~~Edit Trade Functionality~~    
~~Create New Trade Functionality~~     

### Use Cases:
~~US04.05.01~~    
As a borrower or owner, when composing a trade or counter-trade I can edit the trade.    
    
~~US04.07.01~~    
As an owner, if I accept a trade both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.  
    
~~US04.01.01~~   
As an borrower, I want to offer a trade with a friend. A trade will consist of an item from the owner's inventory and 0 or more items from the borrower's inventory.   
   
~~US04.02.01~~   
As an owner, when a borrower offers a trade I will be notified of the trade.    
    
# Ben:
### ~~User:~~
~~Boolean Download Photos Option in Settings~~
    
### ~~Top Traders:~~   
    
### ~~Format the App's Style~~
    
# Victoria:   
### Books:
~~Save books to server properly~~    
~~Implement Book Elastisearch~~ 
    
### Use Cases:
~~US01.03.01~~   
As an owner, not every item in my inventory will be shared or listed. Items that are not to publicly shared will not be. As an owner, I might use them for trades.   
   
~~US01.06.01~~    
As an owner, I want the category for an item to be one of 10 relevant categories for.   
    
# All: New Functionality
~~US12.01.01~~    
As a user, I should be able to see friends and users who are top-traders. Top traders are users with successful (current, in-progress, and complete) trades. The more successful traders, the more top the trader.    
    
~~US13.01.01~~    
As an owner, I should be able to clone another user's item, if I own it or a copy. E.g. I have the same XBOX game as my friend and I don't want to type it in again.   
    
# Misc Elastisearch Use Cases:    
~~US03.01.01~~    
As an borrower, I want to search the inventories of my friends.   
   
~~US03.01.02~~     
As an borrower, I want to search/browse the inventories of my friends by category.   
   
~~US03.01.03~~   
As an borrower, I want to search/browse the inventories of my friends by textual query.   
    
~~US03.02.01~~   
As an owner, any of my publicly shared items will be browse able / searchable by my friends.   
 
# New Functionality - Option One (No One Assigned to This)
## Deferred to Part 7   
US11.01.01   
As an owner, I want to have a default geolocation (Lat/Long) that will be assigned to my items.   
      
US11.02.01   
As a user, I should be able to search for items near my current location (GPS or Lat/long). E.g. hammers within 2 km.   
    
US11.03.01   
As an owner, I should be able use the GPS to determine my geolocation.     
    
US11.04.01   
As an owner, I should be able to specifically edit the geolocation of each individual item -- items could be located in different locations. 




