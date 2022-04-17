## **Description** 
A guest can register by providing unique identifying information.
After successful registration the guest is registered in the system as a subscribed user. Still, when visiting, in order to receive
subscribed user status, he must log in in an identifiable manner.

## **Actors**
guest user.

## **Pre conditions**
1. The user is not logged in yet.
2. The user is from a guest user

## **Parameters** 
email, name, password.  

## **Post conditions** 
1. New subscribed user with the relevant data is created.

## **Sequence of events**
1. The user enters the required information .
2. Create a new subscribed user.
3. The new subscribed user is added.

## **Alternative flows**
1. The user is already logged in

   1.1. Send appropriate error message.
