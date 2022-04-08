
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | The user chooses an existing item and adds it to their shopping cart| store identifier, item identifier| The product is added to the user's shopping cart, and the system notifies the user |
|Bad Case | store identifier, identifier of non existing item| The system will return an error message, "No items with the given id were found"

**Matching use case page:**
[use case 2.3](https://github.com/naomikorem/MarketSystem/wiki/Case-2.3---Save-products-in-the-user's-shopping-basket)