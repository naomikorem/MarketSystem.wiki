## **Description** 

The user wants to make changes to the shopping cart contents. He can add or remove the quantity of one item in his shopping cart.

## **Actors** 

guest user/subscribed user.

## **Pre conditions**
The product that the user want to change is in the his cart.

## **Parameters** 

product, new amount.
## **Post conditions**
the product amount in the user's shopping cart is equals to new amount. 

## **Sequence of events**
1. The user sends a request for change the amount of a product in their cart  
2. the system goes to the shopping cart of the current user instance and searches for the given product. 
3. The system updates the amount of the product to the new amount.
4. if the new amount is zero the product is deleted from the cart.

## **Alternative flows**
1. The relevant item is not in the user's shopping cart.

   1.1. Send appropriate error message to the user.