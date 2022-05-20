
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | An Admin asks about a subscribed user information| registered user identifier(user name) | The email of the user, "user-name", user first name, user last name|
|Bad Case | An Admin asks information about a user that isn't subscribed | unregistered user identifier(user name) | The system will return an error message, "Tried to get information about a nonexistent user" |

**Matching use case page:**
[Use Case 6.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-6.6:-Admin-get-subscribed-user-information:)