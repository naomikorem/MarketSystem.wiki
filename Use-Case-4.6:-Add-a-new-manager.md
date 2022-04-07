## **Description** 

Add a new manager.

## **Actors** 

Subscribed user that owns a store.

## **Pre conditions** 

1. User is logged in and own the given store. 
2. The manager given to us to appoint isn't a owner of the given store.

## **Parameters** 

store id, the new manager to appoint info.

## **Post conditions** 

The subscribed user given to us is now a manger of the given store.

## **Sequence of events**
1. The store owner chooses another subscribed user that isn't an owner or a manager of the store.
2. if the chosen user does not exist or is not qualified to be promoted to be a manager of the store.
   1. The system returns an error message to the user.
3. Else: The new manager is appointed and is appearing in the list of managers for that given store.
4. The new manager is registered as appointed by the store owner who sent the request.
5. The system returns a success message to the user.

## **Alternative flows**
1. The store owner choose the subscribed user that is an owner of the store.

   1.1. An error occurs "a manager can't be an owner of the same shop".


