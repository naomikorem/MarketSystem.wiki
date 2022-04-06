**Description:** Assigning a new store owner.

**Actors:** Store owner.

**Pre conditions:**
User is logged in and owns the store of which they want to add a new owner to.
The user that shall be promoted to store owner should be registered to the system and not already be an owner of the store.

**Parameters:** store identifier, user identifier of the promoted user.

**Post conditions:**
The promoted user is now an owner of the given store.

The store purchase / discount policy changed accordingly to the store's owner input.

**Sequence of events:**

1. The store owner sends a request to assign a new store owner.
2. The new store owner is set and now has new permissions in the store.

**Alternative Sequence Of Events:**
1. No user with the given user identifier exists.
   i. The store owner sends a request to assign a non existing user to the store owner role.
   ii. The system returns a matching error message to the user.
2. The target user is already the store's owner.
   i. The store owner sends a request to assign a user that is already the store's owner, to be the store's owner.
   ii. The system returns a matching error message to the user.
3. The requesting user is not the store's owner.
   i. A user sends a request to promote another user to be the owner of a store they don't own.
   ii. The system denies the request and returns a matching error message.
4. The requesting user tries to assign another user to be the owner of a non-existing store.
   i. The requesting user sends a request with a non existing store identifier.
   ii. The system returns a matching error message to the requesting user.




Acceptance Test:

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A store owner assigns a registered user who is not already the store's owner to be a store owner| store identifier, registered user identifier| The given user is also the store's owner|
|sad scenario | The store owner assigns another owner to be a store owner| store identifier, identifier of another store owner| The system will return an error message, "You cannot assign a user who is already a store owner to be the store's owner" |