|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | Store owner changes the policy for specific items in their store| store identifier, list of items, list of policies| The items' policies in the store are updated accordingly|
|sad scenario | Store owner changes the policy for items that do not exist in their store| store identifier, list of items, list of policies| The system returns an error message, "One or more of the given items could not be found in the store." |

[use case](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.2.2:)