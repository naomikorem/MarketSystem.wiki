## **Description** 

Getting information about managers in the store.

## **Actors** 

Store owner.

## **Pre conditions**
User is logged in and owns the store of which they want to get the information.

## **Parameters** 

store identifier.

## **Post conditions**
The promoted user is now an owner of the given store.

## **Sequence of events**
1. The user sends a request to get the information about the managers in the store and their permissions.
2. The system checks if the user has the permission to do so and if not then:
   1. The system returns an error message.
3. Else: A list of the managers and their permissions is displayed to the user.

## **Alternative flows**
1. The subscribed user sends a request to get the information about the managers in a store it doesn't owns.

   1.1. An error occurs "No accesses"
