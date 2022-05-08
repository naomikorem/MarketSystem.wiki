## **Description** 

The guest wants to purches the shopping cart contents. He can add or remove the quantity of one item in his shopping cart.

## **Actors** 

guest user.

## **Pre conditions**
The product that the user want to change is in the his cart.

## **Parameters** 
product, new amount.

## **Post conditions**
the product amount in the guest shopping cart is equals to new amount. 

## **Sequence of events**
1. The guest sends a request for purches the items in its cart.
2. the system goes to the shopping cart of the current user instance and searches for the given discuuents. 
3. The system updates the price accurdingly.

## **Alternative flows**
1. The cart is empty.

   1.1. Send appropriate error message to the guest.