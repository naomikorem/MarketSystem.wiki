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
1. The subscribed user is an Admin, the store id belongs to a store in the system.
2. The store purchase history information is presented by chronological order.

## **Alternative flows**
1. The subscribed user is an Admin, the store id doesn't belongs to a store in the system.

   1.1. An error occurs "No store with the given id exists in the market"
