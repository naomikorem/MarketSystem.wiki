## **Description** 

Reopen a store.

## **Actors** 

Subscribed user.

## **Pre conditions** 

User is logged in and used to own a store.

## **Parameters** 

store id.

## **Post conditions** 

The store is set as 'Active'.

## **Sequence of events**
1. The store owner is sending a request to reopen the store it used to owns.
2. If the store owner does not have the permission to do so:
   1. The system returns an error message.
3. Else: The store is set as 'Active'.
4. The system returns a success message to the user, letting them know the shop was reopen.

