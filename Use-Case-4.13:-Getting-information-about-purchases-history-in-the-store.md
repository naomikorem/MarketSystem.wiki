## **Description** 

Getting information about purchases history in the store.

## **Actors** 

Store owner.

## **Pre conditions**
User is logged in and owns the store of which they want to get the information.

## **Parameters** 

store identifier.

## **Post conditions**
The promoted user is now an owner of the given store.

## **Sequence of events**
1. The store owner sends a request to get the information about the purchases history in the store.
2. The information is available and returned to him.

## **Alternative flows**
1. The subscribed user sends a request to get the information about the purchases history in a store they do not own.

   1.1. An error occurs "No access"