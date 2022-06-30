## **Description** 

add bid action

## **Actors** 

Subscribed user.
## **Pre conditions** 

User is logged in and is bidding on an existing product. 

## **Parameters** 

store identifier, customer name, bid price, item identifier, amount

## **Post conditions** 

The legal action was successfully performed in the store for the given item
and in the costumer's cart.

## **Sequence of events**
1. The user is a subscribed user.

2. The item it tries to bid is an item that exists in the store.

3. The system act according to the legal action.

## **Alternative flows**

1. The user isn't a subscribed user (a guest).

   1.1 The system returns a matching error message to the requesting user.

2. The user is a subscribed user that ask to bid for an item in a non-existing store.
   
   2.1 The system returns a matching error message to the requesting user.

3. The subscribed user ask to bid for a non-existing item.

   3.1 The system returns a matching error message to the requesting user.



