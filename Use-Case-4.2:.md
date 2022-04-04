Description: Changing store's policy and discount.

Actors: Subscribed user as store owner.

Pre conditions: user is logged in, User owns the store of which they wanna change the policy.

Parameters: store identifier, store purchase/discount types, purchase/discount policy

Post conditions:

The store purchase / discount policy changed accordingly to the store's owner input.

Sequence of events:

The user enters the new store purchase and discount policy and the identifier of the store.
If a store with the input identifier exists and the user is indeed the store's owner then the store's purchase and discound policy changes accordingly to the input.

Acceptance Test:

Good case:

Bad case: