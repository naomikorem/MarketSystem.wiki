| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case| The store owner assigns another registered user who is not already the store's manager to be a store manager| store identifier, registered user identifier| The identified registered user is a store manager of the specified store |
|Bad Case | The store owner assigns another registered user who is already the store's manager to be a store manager | store identifier, identifier of one of the store's managers| The system returns an error message, "You cannot assign someone who is already a manager of this store to be a store manager" |

**Matching use case page:**
[Use Case 4.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.6:-Add-a-new-manager)