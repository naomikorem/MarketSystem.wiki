## **Description**  

In-store purchase history information

## **Actors** 

Subscribed user.

## **Pre conditions** 

The subscribed user is an Admin.

## **Parameters** 

Stores identification info

## **Post conditions** 

Information presented to the Admin

## **Sequence of events**
1. The user selects to view the purchase history of a store.
2. If the store does not exist or the user is not an admin then:
   1. The system denies the request and returns an error message.
3. Else: The system retrieves all the purchases made in the store from the database
4. The system displays all the purchases made in the store to the user.

## **Alternative flows**
1. The subscribed user is an Admin, the store id doesn't belongs to a store in the system.

   1.1. An error occurs "No store with the given id exists in the market"
