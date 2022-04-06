**Description:** Closing a store.

**Actors:** Subscribed user.

**Pre conditions:** user is logged in and own a store.

**Parameters:** store id.

**Post conditions:** the store is set as 'Not Active'.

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
|happy scenario | ---| ---| --- |
|sad scenario | ---| ---| --- |