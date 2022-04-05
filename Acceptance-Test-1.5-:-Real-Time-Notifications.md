| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. | The id of the item x which is one of the items in store i | The system returns corresponding message to the store owner - The item x was purchased from store i.|
|Good Case |A guest user buys an item from a specific store and the purchase process ends successfully. The store owners are not logged into the system| The id of the item x which is one of the items in store i and the user that wants to purchase the item| The system returns successful message to the client and corresponding message to the store owner - The item x was purchased from store i. The message is saved and will be displayed when the owner will login to the system|
|Bad Case |A guest tries to buy more than the allowed amount of a specific item. | The user that tries to pay, The id of the item x| The system return error message - Unsuccessful purchase.|
|Bad Case |A guest tries to pay but the purchase process fails. | The user that tries to pay, The id of the item x| The system return error message - Unsuccessful purchase.

**Matching use case page:**
[Use Case 1.5.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.1-:-Store-owner-receives-notification-when-buying-an-item)

| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The first store owner closes it's store. | The id x of the store that the owner wants to close | The system returns corresponding message to all the owners and managers of the store - The store x is closed.|
|Bad Case |The first store owner tries to close a store that doesn't exists in the system. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x.|
|Bad Case |The first store owner tries to close one of it's stores that is already closed. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x.|

**Matching use case page:**
[Use Case 1.5.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.2-:-Store-owner-receives-notification-when-the-store-closes)

| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The first store owner reopens it's closed store. | The id x of the store that the owner wants to reopen| The system returns corresponding message to all the owners and managers of the store - The store x is reopened.|
|Bad Case |The first store owner tries to reopen a store that doesn't exists in the system. | The id x of the store that the owner wants to reopen| The system return error message to the owner - Could not reopen the store x.|
|Bad Case |The first store owner tries to reopen one of it's stores that is closed permanently. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not reopen the store x.|

**Matching use case page:**
[Use Case 1.5.3](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.3-:-Store-owner-receives-notification-when-the-store-reopens)

| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The System manager cancels the subscription of one of the subscribed users | The id x of the subscriber that the owner wants to cancel his membership | The system returns successful message to the system manager, and sends corresponding Notification to the relevant user.|
|Bad Case |The first store owner tries to reopen one of it's stores that is closed permanently. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not open the store x.|

**Matching use case page:**
[Use Case 1.5.4](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.4-:-Unsubscribe-user-by-system-manager-choice)

| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |The system manager closes a store permanently. | The id x of the store that the system manager wants to close | The system returns successful message to the system manager, and sends corresponding Notification to the managers and owners of the store x.|
|Bad Case |The system manager tries to close a store permanently but the store is already closed permanently. | The id x of the store that the owner wants to close| The system return error message to the owner - Could not close the store x because it's already closed permanently.|

**Matching use case page:**
[Use Case 1.5.5](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.5-:-Unsubscribe-user-by-closing-his-store-permanently)

| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Subscriber sends question to one of the store owners. | The id x of the store owner and string of the question.| The system returns successful message to the subscriber, and sends corresponding Notification to the store owner|
|Bad Case |Subscriber sends question to non existing user. | The id x of the user and string of the question| The system return error message to the subscriber - The user with the id x doesn't exists.|

**Matching use case page:**
[Use Case 1.5.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.6-:-Subscriber-receives-message)