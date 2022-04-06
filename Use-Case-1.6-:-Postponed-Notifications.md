## **Description** 

When a subscribed user is not logged into the system, all the messages that he receives are saved and will be displayed to him right after the entry to the market system with his subscription.

### **Actors** 

Subscribed user, Notification

## **Pre conditions**

The subscribed user must be logged in to the system.

## **Parameters**

None.

## **Post conditions** 

None.

## **Sequence of events**

1. Subscribed user enters the market system by login option.
2. The system checks the saved Notifications of the current logged in user.
3. The system displays the Notifications to the user.

## **Alternative flows**

None. User that is not a subscriber will not receive old Notifications.

