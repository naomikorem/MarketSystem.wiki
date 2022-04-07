| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner removes a product from a store they own| store identifier, product name, amount to remove| The amount is removed from the store's stock of the product |
|Bad Case | Store owner removes a non existing product from the store| store identifier, name of a product that does not exist, amount to remove| The system returns an error message, "The product could not be found in the store" |

**Matching use case page:**
[Use Case 4.1.2](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.1.2:-removing-products.)