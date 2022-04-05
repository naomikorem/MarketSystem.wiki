| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Exchanging an existing external service with another valid external service (that is not exist in the system). | Details of those external services| The system return success message.|
|Bad Case |Try to exchange external service that is not exist in the system.| Details of that external service and another valid external service (that is not exist in the system)| The system return error message.|
|Bad Case |Try to exchange with external service that exists in the system.| Details of two external services that exist in the system | The system return error message.|

**Matching use case page:**
[Use Case 1.2.2](https://github.com/naomikorem/MarketSystem/wiki/Case-1.2.3-:-Exchange-external-service)