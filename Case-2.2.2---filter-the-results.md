## **Description** 

The search for product results, can be filtered according to characteristics such as: price range, product rating, Category, store rating, etc.


## **Actors** 

guest user.

## **Pre conditions**
the user searched for products.  
## **Parameters** 

price range(opt.), product rating(opt.), Category(opt.), store rating(opt.).
## **Post conditions**
The user gets all available products that answer the given filters.

## **Sequence of events**
1. The user sends a request for filtering the results.
2. for each given product the system checks if it fits the criterias.
3. For each suitable product the system returns the relevant data to the user. 

## **Alternative flows**
1. The user sends a request for filtering the results.
2. for each given product the system checks if it fits the criterias.
3. None of the products suits the filter. 
4. The system inform the user that no products that fit the criterias exist in the market.  