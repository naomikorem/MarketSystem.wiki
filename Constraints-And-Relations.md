**1. Each user must have a unique name in the system** - Every time a user is registered to the system, the user controller will check if there is already an existing user with the same name in the database.

**2. A buyer has at most one shopping bag per store** - Each shopping bag will hold the identifier of the store it belongs too. Before a shopping bag is added to a buyer's cart the system will check if there is another shopping bag with same store identifier in the cart.

**3. Item amount in stock must not be a negative number** - The store will hold and maintain the items in stock and their amounts and will verify every time a change is made to an item's amount, that the amount is not a negative number and that a user will not be able to buy a higher quantity than there is in the stock.

**4. There must be at least one administrator user in the system** - The admin controller will hold the information of the system administrators and will make sure there is at least one system administrator at any given time.

**5. An open store must have at least one store owner** - Each store will hold a variable that indicates its state (open / closed), if a store is open and there is only a single manager, the system will not allow the manager to be removed.

**6. Integrity Constraints:**

   - The system must charge the amount of the agreed price of the user's shopping cart.

   - The purchase process ends successfully only if the user payed the money and the items are available to be delivered.

   - The seller can receive the money only after a successful purchase process.

**7. Consistency** - The market system holds and follows all the constraints when it's operating. Also, when the system is initialized and after each operation, the consistency of the system is saved.

**8. Privacy** - The private identification information of each client is saved and secured. No one can copy or guess their details.