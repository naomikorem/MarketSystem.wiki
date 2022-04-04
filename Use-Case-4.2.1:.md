**Description**: Changing store's purchase/discount roles.

**Actors**: Subscribed user as store owner.

**Pre conditions**: user is logged in, User owns the store of which they wanna change the policy.

**Parameters:** store identifier, store purchase/discount types

**Post conditions:**
The store purchase / discount role changed accordingly to the store's owner input and isn't contradict to the systems role.

**Sequence of events:**

1.The user enters the new store purchase and discount policy and the identifier of the store that exist and the user owns it.
2.The store's purchase and discount roles changes accordingly to the input.

**Alternative sequence of events:**
1.The user enters the new store purchase and discount policy and the identifier of the store that exist and the user doesn't owns it.
2.An error occurs "You don't own the given store".

**Alternative sequence of events:**
1.The user enters the new store purchase and discount policy and the identifier of the store that doesn't exist.
2.An error occurs "Wrong shop id".

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | ---| ---| --- |
|sad scenario | ---| ---| --- |