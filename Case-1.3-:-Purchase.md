## **Description** 

The user purchases his shopping cart contents according to the policy and discounts types on the relevant stores

## **Actors** 

1. User.
2. External payment service
3. Supply payment service

## **Pre conditions**

1. The shopping cart of the user is not empty
2. The address of the user is known and valid

## **Parameters**

The user (with his shopping cart, address, payment details)

## **Post conditions** 

1. Shopping cart of the user is empty
2. The purchased items passed from the store to the user's address
3. The user paid the total amount of money 
4. The relevant stores received the money that they deserve
5. The purchase is saved in the system

## **Sequence of events**

1. The user starts the purchase process
2. The system checks that his shopping cart is not empty
3. For each basket in the shopping cart:
 
   3.1. The system checks that the basket follows the purchase rules of the store's purchase policy.

   3.2. The system checks if all the products in the basket are available at that moment.

   3.3. The user chooses the purchase type according to the available purchase types in the store's purchase policy.

   3.4. The system computes the price of the basket contents according to the store's discount policy and types
4. The system computes the total price of the user's shopping cart
5. The user chooses the payment service and inserts payment details
6. The system charges the user using the external payment service he chose
7. The system chooses the external supply service and passes the relevant information to that service
8. The system saves this purchase in it's internal purchase history storage  
9. The system sends notifications to the store owners.
10. The system returns success message

## **Alternative flows**

1. The user's shopping cart is empty
   
   1.1. send an appropriate error message.

2. User's basket not follows the purchase rules of some store's purchase policy.

   2.1 send an appropriate error message.

3. Some products in the basket are not available at that moment.

   3.1 send an appropriate error message.

4. Some error occurred during charging through external payment service. 

   4.1 send an appropriate error message.
