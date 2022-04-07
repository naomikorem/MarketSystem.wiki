## **Description**  

Client purchase history information

## **Actors** 

Subscribed user.

## **Pre conditions** 

The subscribed user is an Admin.

## **Parameters** 

Client identification info

## **Post conditions** 

Information presented to the Admin

## **Sequence of events**
1. The admin selects to view the purchase purchase history of another user.
2. If the user does not exist then:
   1. The system returns an error message.
3. Else: The system retrieves all the purchases the user made from the database
4. The system displays all the purchases made by the user to the admin.

## **Alternative sequence of events**
1. The subscribed user is an Admin, the client id doesn't belongs to a subscribed user in the system.

   1.1. An error occurs "No subscribed user with the given name exists in the market"
