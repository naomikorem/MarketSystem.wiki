## **Description** 

store management actions. 
Store manager can perform management actions according to the permissions given by the one appointed him to the job.

## **Actors** 

Subscribed user that is a store manager.

## **Pre conditions** 

User is logged in and is a manager of the given store. 

## **Parameters** 

store identifier, action to act

## **Post conditions** 

The legal action was successfully performed in the store

## **Sequence of events**
1. The user in the store owner.

2. The store manager does an action he is allowed to do by the one that appointed him to the position.

3. The system act according to the legal action.

## **Alternative flows**

1. The subscribed user doesn't own any store.

   1.1 The system returns a matching error message to the requesting user.

2. The subscribed user doesn't own the given store.

   2.1 The system notify him that "You don't own the given store"

   2.2 Give him an option to re-enter the store identifier.

3. The user is the store owner choose an action that contradict its appointee permission.

   3.1. The system present the appointee role the was contradict.

   3.2 An error occurs "You are not allowed to do this action, contradict the appointee policy".
