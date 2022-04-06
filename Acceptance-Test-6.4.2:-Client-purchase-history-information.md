
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | An Admin ask about an existing registered user, client purchase history information| user identifier, registered user identifier| client purchase history information for the given user|
|Bad Case | An Admin ask about a client that doesn't exist, client purchase history information | user identifier, registered user identifier| The system will return an error message, "The given user name doesn't match any subscribed user in the system" |

**Matching use case page:**
[Use Case 6.4.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-6.4.2:-Client-purchase-history-information:)