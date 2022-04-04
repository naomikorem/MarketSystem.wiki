| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. | The id of the item x which is one of the items in store i | The system returns successful message to the user and sends corresponding message to the store owner. The store i receives the money it deserves and the item moved from the store to the user (by shipping).|
|Bad Case |A guest tries to buy more than the allowed amount of a specific item. | The id of the item x| The system return error message to the user - Unsuccessful purchase.|

**Matching use case page:**
[Use Case 1.3](https://github.com/naomikorem/MarketSystem/wiki/Case-1.3-:-Purchase)