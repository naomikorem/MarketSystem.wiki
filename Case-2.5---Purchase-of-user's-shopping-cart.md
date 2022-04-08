## **Description** 

Purchase of user's shopping cart, according to the types of purchase and discount possible for guests, according to policy
The purchase and discount of stores, and according to the stock availability of the stores.

## **Actors** 

guest user.

## **Pre conditions**

1. The shopping cart of the user is not empty
2. The address of the user is known and valid
## **Parameters** 
none.

## **Post conditions**

1. Shopping cart of the user is empty
2. The purchased items passed from the store to the user's address
3. The user paid the total amount of money 
4. The relevant stores received the money that they deserve
5. The purchase is saved in the system

## **Sequence of events**
1. The user sends a request for buying theirs shopping cart.  
2. the system systems sand a request for purchase process with the current user and his shopping cart. 
3. The systems purchase prosses flows as described in use case I.1.3 