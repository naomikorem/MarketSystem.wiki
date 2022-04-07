## **Description** 

logout for subscribed user.

## **Actors** 

Subscribed user.

## **Pre conditions** 

user is logged in.

## **Parameters** 

None.

## **Post conditions** 

User is logged out, his shopping-cart is saved.

## **Sequence of events**

1. The logged in user sends a request to logout.
2. The system saves the user's shopping cart to the database.
3. The system sets the user to guest user.

## **Alternative flows**
