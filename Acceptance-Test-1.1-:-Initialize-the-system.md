| | Scenario Description | Input | Expected Output|
|---|---|---|---|
|Good Case |Initialize the components of the system. | None | The system return success message.|
|Bad Case |The system crashed. One of the components could not be initialized.| None| The system return error message - Couldn't initialize the system.|
|Bad Case |The Admin user could not register.| login valid input of Admin user| The system return error message - The system must have at least one Admin user.|

**Matching use case page:**
[Use Case 1.1](https://github.com/naomikorem/MarketSystem/wiki/Case-1.1-:--Initialize-The-System)