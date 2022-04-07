## **Description**

Opening a store.

## **Actors** 

Subscribed user.

## **Pre conditions** 

user is logged in.

## **Parameters** 

store purchase/discount types, purchase/discount policy  

## **Post conditions** 
1. New store with the relevant data is created.
2. The subscribed user set as the owner of the store.

## **Sequence of events**
1. The user sends a request to open a new store with the required information (discount / payment policy, store constraints).
2. The system creates a new store with the given policies and constraints.
3. The system sets the user to be the owner of the new store.
4. The system saves the store to the database and returns a success message to the user.  

## **Alternative flows**
