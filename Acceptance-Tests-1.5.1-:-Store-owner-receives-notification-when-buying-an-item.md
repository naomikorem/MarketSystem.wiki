| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. | The id of the item x which is one of the items in store i | The system returns corresponding message to the store owner - The item x was purchased from store i.|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. The store owners are not logged into the system| The id of the item x which is one of the items in store i and the user that wants to purchase the item| The system returns successful message to the client and corresponding message to the store owner - The item x was purchased from store i. The message is saved and will be displayed when the owner will login to the system|
|Bad Case |A guest tries to buy more than the allowed amount of a specific item. | The user that tries to pay, The id of the item x| The system return error message - Unsuccessful purchase.|
|Bad Case |A guest tries to pay but the purchase process fails. | The user that tries to pay, The id of the item x| The system return error message - Unsuccessful purchase.

**Matching use case page:**
[Use Case 1.5.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.1-:-Store-owner-receives-notification-when-buying-an-item)