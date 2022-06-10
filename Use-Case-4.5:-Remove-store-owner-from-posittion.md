## **Description** 

Remove a store owner from possition.

## **Actors** 

Store owner.

## **Pre conditions**
User is logged in and owns the store of which they want to remove the owner from.
The user that is removed from its job is a cuurent owner of given store (and in particular is a subcribed user).

## **Parameters** 

store identifier, user identifier of the owner to be removed.

## **Post conditions**
The former owner is no longer an owner of the store.

## **Sequence of events**

1. The store owner sends a request to remove a current store owner with thee owner's id and store id.
2. The user is removed from its posittion as store owner in the store.
3. The store owner receives a success message.

