## **Description** 

When someone in the market system decides to close a store (until further notice), The store owners and store managers receive a notification about it. 
If one the owners or managers is not logged in to the system, the messages will be saved and he will receive them when he'll enter the market. 

## **Actors** 

Store Owner (Subscribed user), Subscribed user (Store Opener or System Manager), Store.

## **Pre conditions**

The Store is available and active.

## **Parameters**

The id of the store that the system manager/store owner wants to close.

## **Post conditions** 

1. The store is not available to subscribers that aren't the store owners or system managers. Regular visitors can't look for information about the store.
2. The store owners and store managers are still subscribes in the market system.

## **Sequence of events**

1. store owner/system manager gets the instance of the store that he want to close by it's ID.
2. The store owner/system manager closes the store (by changing the value of a field).
3. All of the store owners and managers receives a message that the store is closed.

## **Alternative flows**

1. ID of not existing store.
   
   1.1. send an appropriate error message.
2. ID of a closed store

   2.1 send an appropriate error message.
3. One of the store owners or store managers is not logged in to the system (will elaborate in [use case 1.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.6-:-Postponed-Notifications)). 
   

