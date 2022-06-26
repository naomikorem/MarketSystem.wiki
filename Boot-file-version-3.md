### Registration to the system:
  register(String email, String userName, String firstName, String lastName, String password)

* For example, if Joe Smith is wanting to register the system, the input will be as followed:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).

### Login to the system:
   login(String userName, String password)

* If Joe Smith will try to enter the system the input will be:

1. login(JoeSmith, password).

### Creating new store:
  addNewStore(User owner, String storeName)

* After Joe already registered the system, he need to login and create a new store, assume the name of the store is "store":

1. login(JoeSmith, password)
2. addNewStore(Joe, "store")

### Appoint a manager to a store:
  addManager(User owner, User manager, int storeId)

* Joe is already register, another user is register to system (Ron) and Joe want to appoint Ron as a manager (assuming the store-d returned to the user is 1):
  
1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. register(ron123@gmail.com, Ron, Ron, Levi, password).
3. login(JoeSmith, password)
4. login(Ron, password)
5. addNewStore(Joe, "store")
6. addManager(Joe, Ron, 1)

### Appoint an owner to a store:
  addOwner(User owner, User newOwner, int storeId)

* Joe is already register, another user is register to system (Ron) and Joe want to appoint Ron as an owner (assuming the store-d returned to the user is 1):
  
1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. register(ron123@gmail.com, Ron, Ron, Levi, password).
3. login(JoeSmith, password)
4. login(Ron, password)
5. addNewStore(Joe, "store")
6. addOwner(Joe, Ron, 1)

### Add item to store:
   addItemToStore(int storeId, String name, String category, double price, int amount)

* After the creation of the store "store" by Joe:

1. login(JoeSmith, password)
2. addItemToStore(1, yellowbanana, FOOD, 2.5, 7)
3. addItemToStore(1, greenbanana, FOOD, 2.0, 2)

### Product search:
   searchProducts(String productName, String category, List<String> keywords)

* After the creation of the store "store" by Joe, and adding the products as above, 
  Ron is looking for a product containing thekey words "banana":

1. login(Ron, password)
2. searchProducts("", FOOD, {"banana"})

presenting the user the following products:
> greenbanana , yellowbanana 

### Add Discount:
  addDiscount(int storeId, double percentage)

* Adding 50% discount to a store, assuming the store-id is 1:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. addDiscount(1, 0.5)

Add discount for Category:
  addCategoryPredicateToDiscount(int storeId, int discountId, String type, String categoryName)

5. addCategoryPredicateToDiscount(1, 2, OR, FOOD)

Add discount for minimal price for a basket:
  addBasketRequirementPredicateToDiscount(int storeId, int discountId, String type, double minPrice)

5. addBasketRequirementPredicateToDiscount(1, 2, AND, 50.90)

### Add Purchase policy:
  addPolicy(int storeId, int hour, Calendar date)

* Assuming the store-id is 1 and the policy id is 2 and item-id is 3. 

Adding a purchase policy, can't buy pie in 9.9:
   
  addItemNotAllowedInDatePredicateToPolicy(int storeId, int policyId, String type, int itemId, Calendar date)

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. addItemToStore(1, pie, FOOD, 3.14, 10)
5. addPolicy(1, 24, 01.01.0001)
6. addItemNotAllowedInDatePredicateToPolicy(1, 2, OR, 3, 9.9.2022)

Adding a purchase policy, can't buy pie after 22:00 :
   addItemPredicateToPolicy(int storeId, int policyId, String type, int itemId, int hour)

6. addItemPredicateToPolicy(1, 2, AND, 3, 22)

### Add item to cart:
  addItemToCart(int storeId, int itemId, int amount)

*  Add 3 bananas to the cart, from a store-id 1, item-id is 2:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. addItemToStore(1, banana, FOOD, 3.00, 10)
5. addItemToCart(1, 2, 3)


### Purchase a cart:
  purchaseShoppingCart(PaymentParamsDTO(String ServiceName, String card_number, String month, String year, String holder, String ccv, String id), SupplyParamsDTO(String ServiceName, String name, String address, String city, String country, String zip))

* Purchase a cart:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. addItemToStore(1, pie, FOOD, 3.14, 10)
5. addItemToCart(1, 2, 1)
6. purchaseShoppingCart(PaymentParamsDTO(ServiceName, 1234123412341234, 11, 2028, Joe Smith, 111 123456789), SupplyParamsDTO(Card, visa, alecsander 4, bear sheva, isreal, 1234567))

### Updating rating for a product:
  setItemRating(int storeId, int itemId, double rate)

* Add a rating for a product just been purchased (as showed above):

7. setItemRating(1, 2, 3.0)

### Close store:
  closeStore(int storeId)

* Assuming the store-id is 1:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. closeStore(1)

### Reopen a store:
  reopenStore(int storeId)

* After closing a store you can reopen it:

1. register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).
2. login(JoeSmith, password)
3. addNewStore(Joe, "store")
4. closeStore(1)
5. reopenStore(1)


> State init file: "Boot file version 3"
> 
> - **register(String email, String userName, String firstName, String lastName, String password)** : Register a visitor to the system with the given  user-name, first-name, last-name, email and password.
> - **login(String userName, String password)** : Logging into the system for the given user name and password. need to be register to the system and user-name, password to be correct for eachother.
> - **addNewStore(User owner, String storeName)** : Create a new store, the founder will be the User in the input and the store name is the second input.
> - **addManager(User owner, User manager, int storeId)**  : Adding a manager to an existing store, the founder/ owner with premitions should be logged in and the appointee manager should be ragister to the system.
> - **addOwner(User owner, User newOwner, int storeId)** : Adding an owner to an existing store, the founder/ owner with premitions should be logged in and the appointee owner should be ragister to the system.
> - **addItemToStore(int storeId, String name, String category, double price, int amount)** : Adding an item to a pre-existing store, given a Category, price(non-negative) and amount(non-negative).
> - **searchProducts(String productName, String category, List keywords)** : 
>   - product name: a specific name. Return products with the given name.
>   - Category: string reprasenting a category. Return all the items under the given category.
>   - Keywords: List of keywords looking for in the existing items in the system.
> - **addDiscount(int storeId, double percentage)** : Adding a discount for an existing store.
> - **addPolicy(int storeId, int hour, Calendar date)** : Adding a policy for an existing store.
> - **addItemToCart(int storeId, int itemId, int amount)** : Adding an existing item (by id) to an existing store (by id) in the system for the given amount(non-negative).
> - **setItemRating(int storeId, int itemId, double rate)** : Add new rating for an item, update the existing rating according to new rate.
> - **closeStore(int storeId)** : Close an open store(by id).
> - **reopenStore(int storeId)** : Reopen a closed store.
