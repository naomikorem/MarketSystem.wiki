| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The first store owner reopens it's closed store. | The id x of the store that the owner wants to reopen| The system returns corresponding message to all the owners and managers of the store - The store x is reopened.|
|Bad Case |The first store owner tries to reopen a store that doesn't exists in the system. | The id x of the store that the owner wants to reopen| The system return error message to the owner - Could not reopen the store x.|
|Bad Case |The first store owner tries to reopen one of it's stores that is closed permanently. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not reopen the store x.|

**Matching use case page:**
[Use Case 1.5.3](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.3-:-Store-owners-and-managers-receive-notification-when-the-store-reopens)