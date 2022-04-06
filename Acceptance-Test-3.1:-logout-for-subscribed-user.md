| |scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A logged-in user logs out from the system| None| User is now logged out from the system and the client is now a guest user |
|sad scenario | A guest user is trying to logout from the system| None| The system will return an error message, "You have to be logged in to perform this action." |

**Matching use case page:**
[Use Case 3.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-3.1:-logout-for-subscribed-user)