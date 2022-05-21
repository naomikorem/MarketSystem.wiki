
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | The user is logged in and ask to see its personal purchase history| subscribed logged in user| The user personal purchase history is displayed |
|Bad Case | The user is logged in and ask to see someone else personal purchase history| The subscribed user is not an admin| error message is returned to the user, "You cannot accesses this info" |

**Matching use case page:**
[Use Case 3.7](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-3.7:-Personal-purchase-history)