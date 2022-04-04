| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Remove some external service. There is another external service of the same type in the system. | Details of external service that exists in the system| The system return success message.|
|Bad Case |Remove the only one existing external service.| Details of that external service| The system return error message - System must have at least one connection to an external service of each type.|
|Bad Case |Try to remove external service that is not exist in the system.| Details of that external service| The system return error message.|

**Matching use case page:**
[Use Case 1.2.2](https://github.com/naomikorem/MarketSystem/wiki/Case-1.2.2-:-Remove-external-service)