## **Description** 

Remove a store manager from possition.

## **Actors** 

Store owner with premittions.

## **Pre conditions**
User is logged in and owns the store of which they want to remove the manager from.
The user that is removed from its job is a cuurent manager of given store (and in particular is a subcribed user).

## **Parameters** 

store identifier, user identifier of the manager to be removed.

## **Post conditions**
The former manager is no longer an manager of the store.

## **Sequence of events**

1. The store owner sends a request to remove a current store manager with the manager's id and store id.
2. The user is removed from its posittion as store manager in the store.
3. The store owner receives a success message.

