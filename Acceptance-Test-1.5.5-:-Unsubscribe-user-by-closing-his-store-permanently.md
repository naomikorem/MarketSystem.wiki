| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The system manager closes a store permanently. | The id x of the store that the system manager wants to close | The system returns successful message to the system manager, and sends corresponding Notification to the managers and owners of the store x.|
|Bad Case |The system manager tries to close a store permanently but the store is already permanently closed. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x because it's already permanently closed.|
|Bad Case |The system manager tries to close a store that doesn't exists in the system. | The id x of the store that the system manager wants to close| The system return error message to the owner - Could not close the store x.|

**Matching use case page:**
[Use Case 1.5.5](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.5-:-Unsubscribe-user-by-closing-his-store-permanently)