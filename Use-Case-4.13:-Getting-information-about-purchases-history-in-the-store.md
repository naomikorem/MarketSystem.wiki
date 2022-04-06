**Description:** Getting information about purchases history in the store.

**Actors:** Store owner.

**Pre conditions:**
User is logged in and owns the store of which they want to get the information.

**Parameters:** store identifier.

**Post conditions:**
The promoted user is now an owner of the given store.

**Sequence of events:**
1. The store owner sends a request to get the information about the purchases history in the store.
2. The information is available to him.

**Alternative Sequence Of Events:**
1. The subscribed user sends a request to get the information about the purchases history in a store it doesn't owns.
2. An error occurs "No accesses"

Acceptance Test:
|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | ---| ---| --- |
|sad scenario | ---| ---| --- |