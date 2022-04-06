|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A store owner retrieves information about past purchases of a store they own| store identifier| The store's purchase history is displayed to the store owner who requested it |
|sad scenario | A guest user retrieves information about past purchases of a store| store identifier| The requested is denied and an error message is returned by the system, "You can not retrieve past purchases information of stores you do not own" |

[use case](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.13:-Getting-information-about-purchases-history-in-the-store)