## **Description** 

When the store first owner (The one that opened the store in the first place) decides to reopen a store, The other store owners and store managers receive a notification about it. 
If the one of the owners or managers is not logged in to the system, the messages will be saved and he will receive them when he'll enter the market. 

## **Actors** 

Store Owner (Subscribed user, The store Opener), Store.

## **Pre conditions**

The Store is closed but not permanently closed (Meaning the store is not active).

## **Parameters**

The id of the store that the store owner wants to close.

## **Post conditions** 

The store is available to all users in the market system.

## **Sequence of events**

1. store owner gets the instance of the store that he want to open by it's ID.
2. The store owner opens the store (by changing the value of a field).
3. The other store owners and managers receive a message that the store is open now.

## **Alternative flows**

1. ID of not existing store.
   
   1.1. send an appropriate error message.
2. ID of a permanently closed store

   2.1 send an appropriate error message.
3. One of the store owners or store managers is not logged in to the system (will elaborate in [use case 1.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.6-:-Postponed-Notifications)).
   

