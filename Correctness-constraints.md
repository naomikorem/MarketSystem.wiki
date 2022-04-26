# Correctness constraints:
1. The subscriber has a single name that identifies him in the system.
> [code for correctness constraint #1](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%231)

2. The system has at least one administrator. Administrator must be a subscriber (passed registration process).
> [code for correctness constraint #2](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%232)

3. A store owner or store manager must be a subscriber.
> [code for correctness constraint #3](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%233)

4. Market operations are performed only by users visiting the market.
> [code for correctness constraint #4](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%234)

5. For an active store (which is not closed) there must be at least one store owner.
> [code for correctness constraint #5](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%235)

6. The store must be defined:
>  1. Types of purchase (purchase) and discount. There may be defaults for how to buy and for the type of discount.
>  2. Purchase policy and discount policy. There may be defaults on purchase or discount calculation rules, such as "no purchase or discount restrictions".

> [code for correctness constraint #6](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%236)

7. The buyer has a single shopping cart, which consists of a collection of all his shopping baskets. The buyer has at most a single shopping cart for any store.
> [code for correctness constraint #7](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%237)

8. The buyer's shopping cart (guest or subscriber) is his sole property and cannot be modified by any other user.
> [code for correctness constraint #8](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%238)

9. Inventory of product in store is not negative. The number of items of a product that can be bought in a store does not exceed the quantity in stock.
> [code for correctness constraint #9](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%239)

10. Integrity rules:
   > 1. Money can be charged from buyers only for completed transactions they have made; Only the amounts declared can be charged.
   > 2. The buying process ends successfully only if the required amount has been paid and only if the delivery has been approved.
   > 3. Seller can receive payment only as a result of a successful buying process.

> [code for correctness constraint #10](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%2310)

11. Connections to external services:
   > 1. At least one connection to the fundraising service is required.
   > 2. At least one connection to a delivery service is required.

> [code for correctness constraint #11](https://github.com/naomikorem/MarketSystem/wiki/Correctness-constraints-%2311)