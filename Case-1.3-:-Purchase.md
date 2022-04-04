**Description** 

The user purchases his shopping cart contents according to the policy and discounts types on the relevant stores

**Actors** 

1. User.
2. External payment service
3. Supply payment service

**Pre conditions**

1. The shopping cart of the user is not empty
2. 

**Parameters**

An external service

**Post conditions** 

The external service was added to the system 

**Sequence of events**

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

**Alternative flows**

1. Some details are not valid.
   
   1.1. send an appropriate error message.

   1.2. enable to try fixing those details.