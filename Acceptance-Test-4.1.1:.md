| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | Store owner adds a product to their store| store identifier, product name, amount of product| The product is added to the store's stock with the amount given|
|Bad Case | Store owner adds a product to their store with a negative amount| store identifier, product name, negative amount| The system returns an error message, "You can not add a product with a negative amount to the store" |

**Matching use case page:**
[Use Case 4.1.1](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-4.1.1:-Adding-products.)