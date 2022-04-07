## **Description** 

Search for products without targeting a specific store, by product name, category or keywords.


## **Actors** 

guest user.

## **Pre conditions**
none.

## **Parameters** 

product name(opt.), category(opt.),  keywords(opt.).

## **Post conditions**
The user gets all available products that answer the given description.

## **Sequence of events**
1. The user sends a request for products by name, category, or keyword.
2. for each active store the system aske for the prodacts that answer the description.
5. The store return it's available products. 
6. For each product item the system returns to the user the relevant data.  

## **Alternative flows**
1. asking for a product that dose not Exists in the system
1. The user sends a request for product that dose not Exists in the system.
2. for each active store the system aske for the products that answer the description.
5. None of the store returns an item. 
6. The system inform the user that the product dose not exists in the market.  