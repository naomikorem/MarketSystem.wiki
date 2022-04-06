## **Description** 

Initialization of the Market system. After the initialization, the system must fulfill all the correctness constraints. 
The system must support trading, selling and purchasing of items between visitors in the market.
The system contains at least one system manager after the initialization.

## **Actors** 

Admin user (System Manager), External payment services, External supply services.

## **Pre conditions**

None.

## **Parameters**

None.

## **Post conditions** 

1. The system has at least one manager (Admin user)
2. The system has at least one relation with payment services.
3. The system has at least one relation with supply services.

## **Sequence of events**

1. System connects to the external services (payment and supply services).
2. Registration of Admin user (will elaborate in another user case) // TODO
3. The system returns a success message

## **Alternative flows**

1. Unsuccessful connection to all of the external payment services.
   
   1.1. send an appropriate error message.
2. Unsuccessful connection to all of the external supply services.
   
   2.1. send an appropriate error message.
3. The admin user could not register to the system.
   
   3.1. send an appropriate error message.
   
   3.2. enable to try again.

