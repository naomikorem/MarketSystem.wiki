| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. | The id of the item x which is one of the items in store i | The system returns successful message to the user and sends corresponding message to the store owner - The item x was purchased from store i.|
|Bad Case |A guest tries to buy more than the allowed amount of a specific item. | The id of the item x| The system return error message to the user - Unsuccessful purchase.|

**Matching use case page:**
[Use Case 1.5.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.1-:-Store-owner-receives-notification-when-buying-an-item)