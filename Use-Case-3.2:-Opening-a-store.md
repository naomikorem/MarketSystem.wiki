**Description:** Opening a store.

**Actors:** Subscribed user.

**Pre conditions:** user is logged in.

**Parameters:** store purchase/discount types, purchase/discount policy  

**Post conditions:** 
1. New store with the relevant data is created.
2. The subscribed user set as the owner of the store.

**Sequence of events:**
1. The user enters the required information .
2. Create a new store.
3. The new store is added.
4. The user creating the store is set as the owner.  

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | The user is logged in and opens a new store and sets its purchase / discount policy and purchase types| Discount policy, Purchase Policy, Purchase types | A new stores is created and the user is its owner |
|sad scenario | The user is logged in and opens a new store and sets its purchase policy and purchase types but not setting its discount policy| Purchase Policy, Purchase types| The store is not created and an error message is returned to the user, "You have to set a discount policy to create a new store." |