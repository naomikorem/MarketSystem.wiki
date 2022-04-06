| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | The store owner closes their store| store identifier| The store is set to be inactive |
|Bad Case | A store owner tries to close a store that belongs to someone else| store identifier| The system returns a message error, "You cannot close a store that is not owned by you" |

**Matching use case page:**
[Use Case 4.9](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.9:-Closing-a-store)