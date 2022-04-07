| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner change an existing product info in their store| store identifier, product name, information to change| The product information is changed in the given store|
|Bad Case | Store owner change a non-existing product info in their store| store identifier, product name, information to change| The system returns an error message, "You can not change a product that doesn't exists in the given store" |

**Matching use case page:**
[Use Case 4.1.3](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.1.3:-Changing-data-of-a-products)