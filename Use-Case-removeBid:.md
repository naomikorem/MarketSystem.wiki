## **Description** 

remove bid action

## **Actors** 

Subscribed user .

## **Pre conditions** 

User is logged in. 

## **Parameters** 

store identifier , user that bided , bid identifier

## **Post conditions** 

The legal action was successfully performed in the store for the given user and the given bid

## **Sequence of events**
1. The user is a subscribed user.

2. The user has a bud in the store.

3. The system act according to the legal action.

## **Alternative flows**

1. The user isn't a subscribed user (a guest).

   1.1 The system returns a matching error message to the requesting user.

2. The user is a subscribed user that ask to bid for an item in a non-existing store.
   
   2.1 The system returns a matching error message to the requesting user.

3. The subscribed user ask to bid for a non-existing bid identifier.

   3.1 The system returns a matching error message to the requesting user.


