First we register the 4 users: user1, user2, user3, user4:

* Register,user1@gmail.com,user1,user1first,user1last,pass1
* Register,user2@gmail.com,user2,user2first,user2last,pass2
* Register,user3@gmail.com,user3,user3first,user3last,pass3
* Register,user4@gmail.com,user4,user4first,user4last,pass4
* Register,user5@gmail.com,user5,user5first,user5last,pass5
* Register,user6@gmail.com,user6,user6first,user6last,pass6

Next the default admin-user is logged in and set as an Admin:

* Login,admin,admin
* AddAdmin,admin,user1

The admin is logged out:

* Logout,admin

The four users logging in:

* Login,user1,pass1
* Login,user2,pass2
* Login,user3,pass3
* Login,user4,pass4
* Login,user5,pass5
* Login,user6,pass6

User2 open a store named 'a':

* OpenStore,user2,s1

Adding "Bamba" to the store, 20 units each cost 30:

* AddItemToStore,user2,s1,Bamba,Food,30,20

Appoint user3 as manager to store 's1':

* AddManager,user2,user3,s1

Setting the appropriate premissions:

* SetManagerPermission,user2,user3,s,2

Appoint user4, user5 as owners for 's1':

* AddOwner,user2,user4,s1
* AddOwner,user2,user5,s1

User5 logging out:

* Logout,user5