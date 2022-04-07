## **Description** 

Changing data of a products.

## **Actors** 

Subscribed user.

## **Pre conditions** 

user is logged in, the user own a store.

## **Parameters** 

store id, name of product, info to change.

## **Post conditions** 

The info of the product in the storage change according to the data given by the user.

## **Sequence of events**
1. The logged in user sends a request to do a storage management to a wanted store he own, given a product and info to change.
2. The info of the product in the storage changed according to the data given by the user.

## **Alternative flows**

1. The user requests to modify products of a store they do not own.

   1.1. The user sends a request to change the data of products in a store they do not own

   1.2. The system returns a matching error message to the user.

2. The user sends a request to change modify the data of products in a store that does not exist.

   2.1. The store owner sends a request to change products data with an identifier of a store that does not exist.

   2.2. The system returns a matching error message to the user.

3. The store owner tries to change the data of on existent products in their store

   3.1. The store owner sends a request to change the data of non existent products in their store.

   3.2. The system returns a matching error message.
