## **Description** 

removing products.

## **Actors** 

Subscribed user.

## **Pre conditions** 

user is logged in, the user own a store.

## **Parameters** 

store id, name of product, amount to remove.

## **Post conditions** 

The amount of the product in the storage decreases according to the data given by the user.

## **Sequence of events**
1. The logged in user sends a request to do a storage management to a wanted store he own, given a product and an amount.
2. The amount of the product in the storage decreases according to the data given by the user.

## **Alternative sequence of events**
1. The logged in user sends a request to do a storage management to a wanted store he doesn't own.

   1.1. A user sends a request to a store they don't own.

   1.2. An error occurs "No accesses".

2. The logged in user sends a request to do a storage management to a wanted store he own. given a product that doesn't exist in the store/system .

   2.1. An error occurs "There is no such a store".

3. The logged in user sends a request to do a storage management to a wanted store he own, given a product and an amount that is bigger then the existing amount in the store.

   3.1. An error occurs "Can't be negative amount of products".
