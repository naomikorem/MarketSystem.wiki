**Description:** Add a new manager.

**Actors:** Subscribed user that owns a store.

**Pre conditions:** 

1. User is logged in and own the given store. 
2. The manager given to us to appoint isn't a owner of the given store.

**Parameters:** store id, the new manager to appoint info.

**Post conditions:** the subscribed user given to us is now a manger of the given store.

**Sequence of events:**
1. The store owner choose the subscribed user that isn't an owner of the store.
2. The new manager is appointed and is appearing in the list of mangers for that given store.
3. The new manager is registered as appointed by the given user.

**Alternative sequence of events:**
1. The store owner choose the subscribed user that is an owner of the store.
2. An error occurs "a manager can't be an owner of the same shop".

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | The store owner assigns another registered user who is not already the store's manager to be a store manager| store identifier, registered user identifier| The identified registered user is a store manager of the specified store |
|sad scenario | The store owner assigns another registered user who is already the store's manager to be a store manager | store identifier, identifier of one of the store's managers| The system returns an error message, "You cannot assign someone who is already a manager of this store to be a store manager" |
