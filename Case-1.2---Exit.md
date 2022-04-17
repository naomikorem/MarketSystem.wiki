
## **Description**
A guest can leave the market. Upon his departure, he loses his shopping cart and does not
defined as a guest.

## **Actors**
guest User.

## **Pre conditions** 
none.

## **Parameters**
none.

## **Post conditions**
The User is not defined as a guest and his shopping-cart is deleted.

## **Sequence of events**
1. The guest sends a request to exit.
2. The system deleting the relevant info from the database and changing the user state to not a guest.

## **Alternative flows**
1. The Client can't exit the system 

   1.1. The screen is frozen, need to end the process of the program.

