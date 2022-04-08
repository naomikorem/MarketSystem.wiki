
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | The user sends a request for change the amount of a product in their cart. | product, new amount. | The system updates the amount of the product to the new amount.|
|Good Case | The user sends a request for change the amount of a product in their cart to zero. | product, new amount. | The product is deleted from the cart.|
|Bad Case|   The user sends a request for change the amount of a product  not in their cart. | product, new amount. | The system returns a matching error message to the user.|

**Matching use case page:**
[Use Case 2.4.2](https://github.com/naomikorem/MarketSystem/wiki/Case-2.4.2---Making-changes-to-the-shopping-cart-contents)