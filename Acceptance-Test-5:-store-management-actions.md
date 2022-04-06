
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | A manager of the given store ask to do a legal action about an existing store| store identifier, registered user identifier, an action| he legal action was successfully performed in the store|
|Bad Case | A manager of the given store ask to do an illegal action about an existing store| store identifier, registered user identifier, an action| The system will return an error message, "The given action isn't allowed in this store by your appointee" |

**Matching use case page:**
[Use Case 5](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-5:-store-management-actions)