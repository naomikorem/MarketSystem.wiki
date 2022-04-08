## **Description** 

The user wants to make changes to the shopping cart contents.

## **Actors** 

guest user.

## **Pre conditions**
The product is in the user's cart.

## **Parameters** 

product, new amount.
## **Post conditions**
the product amount is equals to new amount. 

## **Sequence of events**
1. The user sends a request for change the amount of a product in their cart  
2. the system going to the shopping cart in the current user instants and searching for the given product. 
3. The system updating the amount of the product to the new amount.
4. if the new amount is zero the product  is deleted from the cart.