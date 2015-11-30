# 1. Basic User Structures: Individual Profiles and Inventories (Victoria)
## Completed for Part 4
   
~~US01.02.01~~  
As an owner, I want to view my inventory and its details.  
  
~~US01.03.01~~  
As an owner, I want to view each of my inventory items.  
  
~~US01.03.01~~  
As an owner, not every item in my inventory will be shared or listed. Items that are not to publicly shared will not be. As an owner, I might use them for trades.   
  
~~US01.06.01~~  
As an owner, I want the category for an item to be one of 10 relevant categories for <THINGS>.   
  
~~US01.07.01~~  
As an owner, I want the entry of an item to have minimal required navigation in the user interface. It must be easy to describe an item. 
     
## Deferred to Part 5

###To be completed during week of Nov 8 - 14
~~US01.05.01~~    
As an owner, I want to delete inventory items.  
    
###To be completed during week of Nov 15 - 21
~~US01.04.01~~  
As an owner, I want to edit and modify inventory items.   
      
~~US01.01.01~~     
As an owner, I want to remove, edit, or add an item to my inventory that I want to share. It will have a name, quantity, quality, category, if I want to share it with others, and comments.   
     
# 2. Friends: Linking User Profiles (Ben)    
## Completed for Part 4  
~~US02.04.01~~  
As an owner or borrower, I will have a profile where by my contact information and city are recorded.  
## Deferred to Part 5   
###Complete by week Nov 16-21
US02.01.01  
As an owner, I want to track people I know. Adding a textual username should be enough.  
  
US02.02.01  
As an owner, I want to add friends  
  
US02.03.01  
As an owner, I want to remove friends  

###Complete by week Nov 23-29
US02.05.01  
As an owner or borrower, I will be able to view the profile of anyone I know of including friends.  

# 3.1 Trading: Trading Between Friends (Mason)   
## Completed for Part 4   
## Deferred to Part 5   

### Complete Week of Nov 15-21  
US04.01.01  
As an borrower, I want to offer a trade with a friend. A trade will consist of an item from the owner's inventory and 0 or more items from the borrower's inventory.  

US04.02.01  
As an owner, when a borrower offers a trade I will be notified of the trade.    

# 3.2 Trading: Offline Functionality (Jake & Dominic)
## Completed for Part 4   
## Deferred to Part 5   
### Complete Nov 23 to 29 (Should mostly already work from previous implementations)
US09.01.01  
As an owner, I want to make inventory items while offline, and push changes once I get connectivity.  

US09.02.01  
As a borrower, I want to make trades while offline, and push changes online once I get connectivity.  

US09.03.01  
As a borrower, I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.  
  

# 3.3 Trading: More Trading Functionality (David)
## Completed for Part 4   
## Deferred to Part 5   
###Complete week of Nov 16 to 22  
~~US04.03.01~~  
As an owner, I can accept or decline a trade.

~~US04.04.01~~  
As an owner, upon declining a trade I can offer a counter trade initialized with the items of the declined trade.  
  
~~US04.06.01~~  
As a borrower, when composing a trade or counter-trade I can delete the trade  
  
~~US04.08.01~~  
As an owner or borrower, I can browse all past and current trades involving me.  
  
~~US04.09.01~~  
As an owner or borrower, I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.

###Complete week of Nov 23 to 29  
~~US04.05.01~~  
As a borrower or owner, when composing a trade or counter-trade I can edit the trade.  

~~US04.07.01~~  
As an owner, if I accept a trade both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.  

# 4. Browsing: Using Elasticsearch (BackEnd: Dominic & Jake) (FrontEnd: Mason & David)
## Completed for Part 4   
## Deferred to Part 5    
###Complete week of Nov 16 to 21  
US03.01.01  
As an borrower, I want to search the inventories of my friends.  
  
US03.01.02  
As an borrower, I want to search/browse the inventories of my friends by category.  

US03.01.03  
As an borrower, I want to search/browse the inventories of my friends by textual query.  
  
US03.02.01  
As an owner, any of my publicly shared items will be browse able / searchable by my friends.  
  
# 5. Photographs: Photo Integration (Victoria)
## Completed for Part 4   
## Deferred to Part 5  
###Complete week of Nov 16 to 21   
US06.01.01  
As an owner, I want to optionally attach photographs of items to the item. Photos are optional for items.  
  
US06.02.01  
As an owner, I want to view any attached photograph for an item.  
  
US06.03.01  
As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.  
  
US06.04.01  
As a sysadmin, I want each receipt image file to be under 65536 bytes in size.  
  
US06.05.01  
As a borrower, if photo downloads are disabled, I want the option of manually choosing inventory photos to download.  
  
# 6. Configuration: Giving the User More Control (Ben)
## Completed for Part 4   
## Deferred to Part 5   
###Complete by week Nov 16-23
US10.01.01  
As a user, I should be able to specify if I download images or not.  
  
###Complete week of Nov 15
~~US10.02.01~~  
As a user, I should be to edit my profile.  

#9. New Functionality - Trading (David)  
## Deferred to Part 5   
###Complete week of Nov 22-29    
~~US04.10.01~~    
As an owner, I can set a trade to complete when the borrower returns the item and the item is now available again.   
~~US04.11.01~~    
As an owner or borrower, a trade is considered current and in-progress when the item is borrowed.    
~~US04.12.01~~     
As an owner or borrower, I should be able to browse in-progress trades, and complete trades.    

#8. New Functionality - Option Two (Mason)
## Deferred to Part 5 
US12.01.01    
As a user, I should be able to see friends and users who are top-traders. Top traders are users with successful (current, in-progress, and complete) trades. The more successful traders, the more top the trader.    
    
US13.01.01    
As an owner, I should be able to clone another user's item, if I own it or a copy. E.g. I have the same XBOX game as my friend and I don't want to type it in again.   

#9. New Functionality - Option One (No One)
## Deferred to Part 7   
US11.01.01   
As an owner, I want to have a default geolocation (Lat/Long) that will be assigned to my items.   
      
US11.02.01   
As a user, I should be able to search for items near my current location (GPS or Lat/long). E.g. hammers within 2 km.   
    
US11.03.01   
As an owner, I should be able use the GPS to determine my geolocation.     
    
US11.04.01   
As an owner, I should be able to specifically edit the geolocation of each individual item -- items could be located in different locations.   
   