## **Description** 

A subscribed user can receive messages from other subscribed user, like complains, questions, item reviews and messages that contains answers or information from the system manager
If the user is not logged in to the system, the messages will be saved and he will see them when he enters the market.

## **Actors** 

Two different subscribed users.

## **Pre conditions**

None.

## **Parameters**

username of the subscriber that will receive the message.

## **Post conditions** 

None.

## **Sequence of events**

1. The sender of the message creates a Notification object with his details and the username of the subscriber that he wants to receive the message. 
2. The system prints appropriate message to the subscribed user that contains the information about the sender of the message.

## **Alternative flows**

1. The Username of the user that need to receive the message doesn't exist in the market system.

   1.1. print appropriate error message

   1.2. allow the sender to try again with other username

2. One of the store owners or store managers is not logged in to the system (will elaborate in [use case 1.6](https://github.com/naomikorem/MarketSystem/wiki/Use-Case-1.6-:-Postponed-Notifications)).
   

