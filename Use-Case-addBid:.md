## **Description** 

Bid action

## **Actors** 

Subscribed user, Store owners.

## **Pre conditions** 

User is logged in, 
Store is owned by store owners. 

## **Parameters** 

store identifier, customer name, bid price, item identifier, amount

## **Post conditions** 

The legal action was successfully performed in the store for the given item

## **Sequence of events**
1. The user is a subscribed user.

2. The item it tries to bid is an item that exists in the store.

3. The system notifies the store owners and presents the bid to the store-owners.

   3.1. The store owners accepts the bid

   3.2. the user is notified and will be able to add the item to the cart for the bid price

## **Alternative flow - reject offer**

1. The user is a subscribed user.

2. The item it tries to bid is an item that exists in the store.

3. The system notifies the store owners and presents the bid to the store-owners.

   3.1. A store owners rejects the bid offer

   3.2. The user is notified and the bid offer is removed from the list for the current store

## **Alternative flow - counter offer**

1. The user is a subscribed user.

2. The item it tries to bid is an item that exists in the store.

3. The system notifies the store owners and presents the bid to the store-owners.

   3.1. A store owners creates a counter offer

   3.2. The user is notified and can add the item to their cart for the new price


## **Alternative flows**

1. The user isn't a subscribed user (a guest).

   1.1 The system returns a matching error message to the requesting user.

2. The user is a subscribed user that ask to bid for an item in a non-existing store.
   
   2.1 The system returns a matching error message to the requesting user.

3. The subscribed user ask to bid for a non-existing item.

   3.1 The system returns a matching error message to the requesting user.


