## **Description** 

Receive information about stores in the market and the products in stores.

## **Actors** 

guest user.

## **Pre conditions**
none.

## **Parameters** 

store identifier (opt.).

## **Post conditions**
The user got all active stores, then all available products of a given store.

## **Sequence of events**
1. The user sends a request to get the stores.
2. The system returns a list of all active stores.
3. The user pick a store.
4. The system find the specific store.
5. The store returns it's available products. 
6. For each product item the system returns the relevant data to the user.  

## **Alternative flows**
1. Picking an unregistered store 

   1.1. The user sends a request to get the stores.

   1.2. The system returns a list of all active stores.

   1.3. The user pick an unregistered store.

   1.4. The system returns a matching error message to the user.