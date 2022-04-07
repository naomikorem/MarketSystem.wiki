| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner modifies the policy of a store they own| store identifier, store purchase/discount types| The store's policy is updated accordingly|
|Bad Case | A registered user modifies the policy of a store they do not own| store identifier, store purchase/discount types| The request is denied and the system returns an error message, "You cannot modify the policy of a store you do not own" |

**Matching use case page:**
[Use Case 4.2.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.2.1:-Changing-store's-purchase-discount-roles:)