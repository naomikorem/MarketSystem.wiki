| |scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A store owner assigns a registered user who is not already the store's owner to be a store owner| store identifier, registered user identifier| The given user is also the store's owner|
|sad scenario | The store owner assigns another owner to be a store owner| store identifier, identifier of another store owner| The system will return an error message, "You cannot assign a user who is already a store owner to be the store's owner" |

**Matching use case page:**
[Use Case 4.4](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.4:-Assigning-a-new-store-owner)