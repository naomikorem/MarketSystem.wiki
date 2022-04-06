
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | An Admin ask about an existing store, In-store purchase history information| store identifier, registered user identifier| In-store purchase history information for the given store|
|Bad Case | An Admin ask about a store that doesn't exist, In-store purchase history information | store identifier, registered user identifier| The system will return an error message, "The given store id doesn't match any active store in the system" |

**Matching use case page:**
[Use Case 6.4.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-6.4.1:-In-store-purchase-history-information:)