## **Description** 

This use case is valid for all types of external services (payment and supply).

## **Actors** 

external services.

## **Pre conditions**

There is least one connections to that type of service.

## **Parameters**

An external service new details and identifiers

## **Post conditions** 

The external service was updated according to new details.

## **Sequence of events**
1. the system checks that the connection to the external service exists.
1. The system asks for the new details of that external service.
2. The system validates the correctness of those details 
3. The system returns a success message

## **Alternative flows**
1. The external service connection is not exist in the system

   1.1. send an appropriate error message.

   1.2. enable to try again.

2. Some details are not valid.
   
   2.1. send an appropriate error message.

   2.2. enable to try fixing those details.