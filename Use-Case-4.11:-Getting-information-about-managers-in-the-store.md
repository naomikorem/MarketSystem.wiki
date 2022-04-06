**Description:** Getting information about managers in the store.

**Actors:** Store owner.

**Pre conditions:**
User is logged in and owns the store of which they want to get the information.

**Parameters:** store identifier.

**Post conditions:**
The promoted user is now an owner of the given store.

**Sequence of events:**
1. The store owner sends a request to get the information about the managers in the store and their permeations.
2. The information is available to him.

**Alternative Sequence Of Events:**
1. The subscribed user sends a request to get the information about the managers in a store it doesn't owns.
2. An error occurs "No accesses"

Acceptance Test:

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | Store owner retrieves information about managers in a store they own| store identifier| The managers' information is displayed to the store owner who requested it |
|sad scenario | A store owner requests to retrieve information about managers in a store they do not own| store identifier| The system will return an error message, "You cannot retrieve information about the managers of a store you do not own" |