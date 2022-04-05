| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Subscriber sends question to one of the store owners. The store owner is not logged into the system | The username x of the store owner and string of the question.| The system returns successful message to the subscriber, and sends corresponding Notification to the store owner. The notification is saved and displayed when the store owner will login|
|Bad Case |Subscriber sends question to non existing user. | The username x of the user and string of the question| The system return error message to the subscriber - The user with the id x doesn't exists. The message won't be saved.|

**Matching use case page:**
[Use Case 1.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.6-:-Postponed-Notifications)