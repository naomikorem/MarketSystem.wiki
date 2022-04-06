## **Description** 

Every time a costumer purchased an item from store, The store owner receives notification.
If the owner is not logged in to the system, the messages will be saved and he will receive them when he'll enter the market. 

## **Actors** 

Store Owner (Subscribed user), Visitor (Guest or Subscribed user), Item (in specific store).

## **Pre conditions**

1. The item is available to purchase.
2. The client (Visitor) paid about the item, and the payment process ended successfully.

## **Parameters**

1. The username of the user that bought the item
2. The username of the store owner
3. The id of the item that the client bought.

## **Post conditions** 

None.

## **Sequence of events**

1. Client pays for an item.
2. The payment process ends successfully.
3. Receive the instance of the store of the item that the client bought.
4. Receive the owner of the store and print appropriate message (including the details about the client and the item)

## **Alternative flows**

1. Unsuccessful Payment
   
   1.1. send an appropriate error message to the client (No need to send notification to the store owner).
2. The store owner is not logged in to the system (will elaborate in [use case 1.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.6-:-Postponed-Notifications)). 
   

