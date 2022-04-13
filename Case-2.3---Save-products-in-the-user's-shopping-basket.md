## **Description** 

Save products in to the buyer's shopping basket, for any store.

## **Actors** 

guest user.

## **Pre conditions**
none.

## **Parameters** 

store identifier, product name.
## **Post conditions**
The product is in the user's basket of relevant store. 

## **Sequence of events**
1. The user sends a request for saving a product in to their shopping cart. 
2. The store checks if the product is available at that moment.
3. The store updates the amount of available products of that kind.
4. the item is saved to their designated basket.

## **Alternative flows:**
1. The product is not available to purchase.

   1.1. Send appropriate error message.