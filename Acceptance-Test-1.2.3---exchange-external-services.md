| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Exchanging an external service that has connection to the system with another valid external service that has no connection to the system. | Details of those external services| The system return success message. The "old" connection was removed and the "new" connection was added. |
|Bad Case |Try to exchange external service that has no connection to the system.| Details of two external services that have no connection to the system| The system return error message.|
|Bad Case |Try to exchange with external service that already has connection to the system.| Details of two external services that have connection to the system | The system return error message.|

**Matching use case page:**
[Use Case 1.2.3](https://github.com/naomikorem/MarketSystem/wiki/Case-1.2.3-:-Exchange-external-service)