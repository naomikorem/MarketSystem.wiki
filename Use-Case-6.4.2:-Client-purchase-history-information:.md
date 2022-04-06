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
1. The subscribed user is an Admin, the client id belongs to a subscribed user in the system.
2. The client purchase history information is presented by chronological order and different stores.

## **Alternative sequence of events**
1. The subscribed user is an Admin, the client id doesn't belongs to a subscribed user in the system.

   1.1. An error occurs "No subscribed user with the given name exists in the market"
