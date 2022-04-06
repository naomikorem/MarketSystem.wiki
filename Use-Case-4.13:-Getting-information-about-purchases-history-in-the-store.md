**Description:** Getting information about purchases history in the store.

**Actors:** Store owner.

**Pre conditions:**
User is logged in and owns the store of which they want to get the information.

**Parameters:** store identifier.

**Post conditions:**
The promoted user is now an owner of the given store.

**Sequence of events:**
1. The store owner sends a request to get the information about the purchases history in the store.
2. The information is available and returned to him.

**Alternative Sequence Of Events:**
1. The subscribed user sends a request to get the information about the purchases history in a store they do not own.
2. An error occurs "No access"

Acceptance Test:
|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A store owner retrieves information about past purchases of a store they own| store identifier| The store's purchase history is displayed to the store owner who requested it |
|sad scenario | A guest user retrieves information about past purchases of a store| store identifier| The requested is denied and an error message is returned by the system, "You can not retrieve past purchases information of stores you do not own" |