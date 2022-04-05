| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The first store owner closes it's store. | The id x of the store that the owner wants to close | The system returns corresponding message to all the owners and managers of the store - The store x is closed.|
|Bad Case |The first store owner tries to close a store that doesn't exists in the system. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x.|
|Bad Case |The first store owner tries to close one of it's stores that is already closed. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x.|

**Matching use case page:**
[Use Case 1.5.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.2-:-Store-owner-receives-notification-when-the-store-closes)
