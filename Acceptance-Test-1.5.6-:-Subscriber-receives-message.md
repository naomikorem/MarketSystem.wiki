| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Subscriber sends question to one of the store owners. | The id x of the store owner and string of the question.| The system returns successful message to the subscriber, and sends corresponding Notification to the store owner|
|Bad Case |Subscriber sends question to non existing user. | The id x of the user and string of the question| The system return error message to the subscriber - The user with the id x doesn't exists.|

**Matching use case page:**
[Use Case 1.5.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.5.6-:-Subscriber-receives-message)