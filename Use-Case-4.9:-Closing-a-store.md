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
1. The store owner is sending a request to close the store it owns.
2. If the store owner does not have the permission to do so:
   1. The system returns an error message.
3. Else: The store is set as 'Non active'.
4. All the store managers are 'fired' (remove their appointed as a store manager/owner).
5. The system returns a success message to the user, letting them know the shop was shut down.

## **Alternative flows**
1. The subscribed user is sending a request to close the store it doesn't owns.

   1.1. An error occurs "No access".
