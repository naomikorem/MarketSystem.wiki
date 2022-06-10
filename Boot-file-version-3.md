### Registration to the system:
  register(String email, String userName, String firstName, String lastName, String password)

* For example, if Joe Smith is wanting to register the system, the input will be as followed:

  register(JoeSmith@gmail.com, JoeSmith, Joe, Smith, password).

### Login to the system:
   login(String userName, String password)

* If Joe Smith will try to enter the system the input will be:

   login(JoeSmith, password).

### Creating new store:
  addNewStore(User owner, String storeName)

* After Joe already registered the system, he need to login and create a new store, assume the name of the store is "store":

  login(JoeSmith, password)

  addNewStore(Joe, "store")