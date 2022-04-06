## **Description** 

Closing a store.

## **Actors** 

Subscribed user.

## **Pre conditions** 

User is logged in and owns a store.

## **Parameters** 

store id.

## **Post conditions** 

The store is set as 'Inactive'.

## **Sequence of events**
1. The subscribed user is sending a request to close the store it owns.
2. The store is set as 'Non active'.
3. All the store managers are 'fired' (remove their appointed as a store manager/owner) 

## **Alternative flows**
1. The subscribed user is sending a request to close the store it doesn't owns.

   1.1. An error occurs "No access".
