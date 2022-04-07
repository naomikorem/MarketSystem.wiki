| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner changes the policy for specific items in their store| store identifier, list of items, list of policies| The items' policies in the store are updated accordingly|
|Bad Case | Store owner changes the policy for items that do not exist in their store| store identifier, list of items, list of policies| The system returns an error message, "One or more of the given items could not be found in the store." |

**Matching use case page:**
[Use Case 4.2.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.2.2:-Changing-store's-purchase-discount-policy-for-items-in-its-store:)