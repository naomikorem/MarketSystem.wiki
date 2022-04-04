**Description** 

This use case is valid for all types of external services (payment and supply).

**Actors** 

external services.

**Pre conditions**

1. There are least two connections to that type of service.

**Parameters**

An external service

**Post conditions** 

1. The external service was removed from the system 
2. The system has at least one connection to that type of service.

**Sequence of events**

1. The system asks for the new external service details.
2. The system checks if this external service exits (was added to the system previously)

**Alternative flows**

1. The external service is not exist in the system
   
   1.1. send an appropriate error message.

   1.2. enable to try again.