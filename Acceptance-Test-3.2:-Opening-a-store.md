
| |scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | The user is logged in and opens a new store and sets its purchase / discount policy and purchase types| Discount policy, Purchase Policy, Purchase types | A new stores is created and the user is its owner |
|sad scenario | The user is logged in and opens a new store and sets its purchase policy and purchase types but not setting its discount policy| Purchase Policy, Purchase types| The store is not created and an error message is returned to the user, "You have to set a discount policy to create a new store." |

**Matching use case page:**
[Use Case 3.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-3.2:-Opening-a-store)