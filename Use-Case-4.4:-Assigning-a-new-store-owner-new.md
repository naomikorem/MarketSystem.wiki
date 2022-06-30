## **Description** 

Assigning a new store owner.

## **Actors** 

Store owner.

## **Pre conditions**
User is logged in and owns the store of which they want to add a new owner to.
The user that shall be promoted to store owner should be registered to the system and not already be an owner of the store.

## **Parameters** 

store identifier, user identifier of the promoted user.

## **Post conditions**
The promoted user is now an owner of the given store.

The store purchase / discount policy changed accordingly to the store's owner input.

## **Sequence of events**

1. The store owner sends a request to assign a new store owner with the new store owner's id and store id.
2. If the user with the received id does not exist or does not qualify to be the store's owner:
   1. The system returns an error message to the user.
3. Else: The system add the new potential store owner in the "waiting for approvement list".
4. The rest of the store owners can accept / decline the appointee

   4.1. if a store owner declines the appointee then it removed from the waiting list and will not be appointed.

   4.2. else, if all the store owners approve the appointee then the user is set a store owner and remove from the waiting list.

4. The store owner receives a success message.

## **Alternative flows**
1. No user with the given user identifier exists.
   
   1.1. The store owner sends a request to assign a non existing user to the store owner role.
   
   1.2. The system returns a matching error message to the user.
2. The target user is already the store's owner.
   
   2.1. The store owner sends a request to assign a user that is already the store's owner, to be the store's owner.
   
   2.2. The system returns a matching error message to the user.
3. The requesting user is not the store's owner.
   
   3.1. A user sends a request to promote another user to be the owner of a store they don't own.
   
   3.2. The system denies the request and returns a matching error message.
4. The requesting user tries to assign another user to be the owner of a non-existing store.
   
   4.1. The requesting user sends a request with a non existing store identifier.
   
   4.2. The system returns a matching error message to the requesting user.




