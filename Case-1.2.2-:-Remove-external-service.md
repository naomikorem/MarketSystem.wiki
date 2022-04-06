## **Description** 

This use case is valid for all types of external services (payment and supply).

## **Actors** 

external services.

## **Pre conditions**

There are least two connections to that type of service.

## **Parameters**

An external service

## **Post conditions** 

1. The external service was removed from the system 
2. The system has at least one connection to that type of service.

## **Sequence of events**
1. The system checks if there are at least two connection to that type of service
2. The system asks for the external service details.
3. The system checks if this external service has connection to the system (was added to the system previously)
4. The system returns a success message

## **Alternative flows**

1. The external service has no connection to the system
   
   1.1. send an appropriate error message.

   1.2. enable to try again.

2. The system has no more than one connection to that type of service.

   2.1 send an appropriate error message (Cannot remove because the system must have at least one connection in every single moment).