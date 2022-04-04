**Description** 

The system manager can unsubscribe a subscriber from the system. The user that is not a subscriber any longer receives a notification.

**Actors** 

System manager (Subscribed user), Subscribed user.
**Pre conditions**

None.

**Parameters**

The username of the subscribed user that the system manager wants to cancel his subscription.

**Post conditions** 

The user has lost all the subscriber permissions:
1. The user can't login/logout from the system.
2. The user's shopping cart is not saved after exiting the market.
3. The user can't open stores in the market.
4. The user can't write review about an item.
5. The user can't send messages to the store.
6. The user can't compline to the system managers.
7. The user can't view his purchase history.
8. The user can't view his personal information.

**Sequence of events**

1. System manager enters the username of the user that he wants to cancel his membership.
2. The user becomes unsubscribed to the market (by creating new Guest user with his details and removing the subscribed user from the market data base)
3. print appropriate message to the unsubscribed user.

**Alternative flows**

1. Unsuccessful Payment
   
   1.1. send an appropriate error message to the client (No need to send notification to the store owner).
2. The store owner is not logged in to the system (will elaborate in another use case). // to do
   

