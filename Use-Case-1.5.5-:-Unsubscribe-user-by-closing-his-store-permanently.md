## **Description** 

The system manager can close a store permanently and by that he unsubscribes all of the store's managers and owners.
The store's managers and owners, that are not subscribers any longer, receive a notification.

## **Actors** 

System manager (Subscribed user), Subscribed user (Store owners and Store managers).
## **Pre conditions**

The store must not be permanently closed.

## **Parameters**

The ID of the store that the system manager wants to permanently close.

## **Post conditions** 

1. The store managers and owners lost all their subscriber permissions.
2. The store is not available in the market to any user.

## **Sequence of events**

1. System manager enters the ID of the store that he wants to close.
2. The instance of the store contains the store's owners and managers. go through all those users and remove their subscription (like shown in [use case 1.5.4](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.4-:-Unsubscribe-user-by-system-manager-choice) )
3. print appropriate message to the unsubscribed user.

## **Alternative flows**

1. ID of not existing store.

   1.1. send an appropriate error message.

2. ID of a permanently closed store

   2.1 send an appropriate error message.
   

