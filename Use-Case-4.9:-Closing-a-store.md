**Description:** Closing a store.

**Actors:** Subscribed user.

**Pre conditions:** user is logged in and owns a store.

**Parameters:** store id.

**Post conditions:** the store is set as 'Inactive'.

**Sequence of events:**
1. The subscribed user is sending a request to close the store it owns.
2. The store is set as 'Non active'.
3. All the store managers are 'fired' (remove their appointed as a store manager/owner) 


**Alternative sequence of events:**
1. The subscribed user is sending a request to close the store it doesn't owns.
2. An error occurs "No access".

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | The store owner closes their store| store identifier| The store is set to be inactive |
|sad scenario | A store owner tries to close a store that belongs to someone else| store identifier| The system returns a message error, "You cannot close a store that is not owned by you" |