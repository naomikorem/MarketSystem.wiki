## **Description**

Changing store's purchase/discount policy for items in its store.

## **Actors**

Subscribed user as store owner.

## **Pre conditions** 

user is logged in, User owns the store of which they wanna change the policy for given items.

## **Parameters** 

store identifier, store purchase/discount policy, given items.

## **Post conditions**
The store purchase / discount policy changed for the relevant items accordingly  to the store's owner input and isn't contradict to the systems role.

## **Sequence of events**

1.The user enters the new store purchase and discount policy, items and the identifier of the store that exist and the user owns it.
2.The store's purchase and discount policy changes accordingly to the input.

## **Alternative flows**

1. The user enters the new store purchase and discount policy, items and the identifier of the store that exist and the user doesn't owns it.

   1.1.An error occurs "You don't own the given store".

2. The user enters the new store purchase and discount policy, items and the identifier of the store that doesn't exist.
   
   2.1.An error occurs "Wrong shop id".

3. The user enters the new store purchase and discount policy, items that contradict his appointee roles.
   
   3.1.The system returns a matching error message.

4. The user enters the new store purchase and discount policy, items that contradict the system roles.
   
   4.1.The system returns a matching error message.
