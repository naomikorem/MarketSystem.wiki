[### Registration to the system]():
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
