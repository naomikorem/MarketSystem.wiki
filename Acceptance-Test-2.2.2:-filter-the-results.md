
| |scenario description | input | expected output |
|--| --- | --- | --- |
|Good Case | The search for product results, filtered according to characteristics such as: price range, product rating, Category, store rating, | price range(opt.), product rating(opt.), Category(opt.), store rating(opt.).|The user gets all available products that answer the given filters.|
|Bad Case |The user sends a request for filtering the results with no matching results | | price range(opt.), product rating(opt.), Category(opt.), store rating(opt.).| The system returns a matching message to the user.|

**Matching use case page:**
[Use Case 2.2.2](https://github.com/naomikorem/MarketSystem/wiki/Case-2.2.2---filter-the-results)