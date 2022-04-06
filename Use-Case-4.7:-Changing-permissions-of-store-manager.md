## **Description** 

Changing permissions of store manager.

## **Actors** 

Store owner.

## **Pre conditions**
User is logged in.
The user is a store owner.
The target user is a manager of the store assigned by the requesting user.

## **Parameters** 

store identifier, user identifier of the target manager, a non empty list of the new permissions of the target manager.

## **Post conditions**
The target manager permissions are updated according to the input.

## **Sequence of events**

1. The store owner sends a request to update a store manager's permissions.
2. The specified store manager's permissions are updated.

## **Alternative Sequence Of Events**
1. No user with the given user identifier exists.
   
   1.1. The store owner sends a request to update the permissions of a non existing user.
   
   1.2. The system returns a matching error message to the user.
2. The target user is not a store manager.
   
   2.1. The store owner sends a request to modify the permission of a user that is not a store manager.
   
   2.2. The system returns a matching error message to the user.
3. The requesting user is not the store's owner.
   
   3.1. A user sends a request to modify another user's permissions of a store they don't own.
   
   3.2. The system denies the request and returns a matching error message.
4. The requesting user tries to modify the permissions of another user to a non-existing store.
   
   4.1. The requesting user sends a request with a non existing store identifier.
  
   4.2. The system returns a matching error message to the requesting user.
5. A store owner sends a request to modify the permissions of a manager that was assigned by a different store owner.
   
   5.1. The requesting user sends a request to modify the permissions of a manager that was assigned by a different store owner.
  
   5.2. The system returns a matching error message to the requesting user.

