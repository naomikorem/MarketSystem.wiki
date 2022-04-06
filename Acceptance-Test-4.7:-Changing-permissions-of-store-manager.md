
|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | The store owner sends a request to change the permissions of one of the managers they assigned| store identifier, user identifier of the manager| The manager's permission are updated and the system returns a success message |
|sad scenario | The store owner sends a request to update the permissions of a non manager| store identifier, user identifier of non manager user| The system returns an error message, "The target user is not a store manager" |

[use case](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.7:-Changing-permissions-of-store-manager)