## **Description** 
A guest can register by providing unique identifying information.
After successful registration the guest is registered in the system as a subscribed user. Still, when visiting, in order to receive
subscribed user status, he must log in in an identifiable manner.

## **Actors**
guest user.

## **Pre conditions**
1. There is no user with the requested username.

## **Parameters** 
email, name, password.  

## **Post conditions** 
1. New subscribed user with the relevant data is created.

## **Sequence of events**
1. The user enters the required information .
2. Create a new subscribed user.
3. The new subscribed user is added.

## **Alternative flows**
1. The requested username is already taken. There is a user with that username.

   1.1. Send appropriate error message

   1.2. Let the user retry and enter different username.
