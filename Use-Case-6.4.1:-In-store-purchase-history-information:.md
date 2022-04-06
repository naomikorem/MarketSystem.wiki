**Description:**  In-store purchase history information

**Actors:** Subscribed user .

**Pre conditions:** The subscribed user is an Admin.

**Parameters:** Stores identification info

**Post conditions:** Information presented to the Admin

**Sequence of events:**
1. The subscribed user is an Admin, the store id belongs to a store in the system.
2. The store purchase history information is presented by chronological order.

**Alternative sequence of events:**
1. The subscribed user is an Admin, the store id doesn't belongs to a store in the system.
2. An error occurs "No store with the given id exists in the market"

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | An Admin ask about an existing store, In-store purchase history information| store identifier, registered user identifier| In-store purchase history information for the given store|
|sad scenario | An Admin ask about a store that doesn't exist, In-store purchase history information | store identifier, registered user identifier| The system will return an error message, "The given store id doesn't match any active store in the system" |