
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner retrieves information about managers in a store they own| store identifier| The managers' information is displayed to the store owner who requested it |
|Bad Case | A store owner requests to retrieve information about managers in a store they do not own| store identifier| The system will return an error message, "You cannot retrieve information about the managers of a store you do not own" |

**Matching use case page:**
[Use Case 4.11](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.11:-Getting-information-about-managers-in-the-store)