## **Description** 

The search for product results, can be filtered according to characteristics such as: price range, product rating, Category, store rating, etc.


## **Actors** 

guest user.

## **Pre conditions**
the user searched for products.  
## **Parameters** 

price range(opt.), product rating(opt.), Category(opt.), store rating(opt.).
## **Post conditions**
The user gets all available products that answer the given description.

## **Sequence of events**
1. The user sends a request for filtering the results.
2. for each given product asks if answers the filter.
3. For each suitable product the system returns to the user the relevant data.  

## **Alternative flows**
1.  The user sends a request for filtering the results.
2. for each given product asks if answers the filter.
5. None of the products suits the filter. 
6. The system inform the user that the filtered products dose not exists in the market.  