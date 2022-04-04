**Description** 

This use case is valid for all types of external services (payment and supply).

**Actors** 

external services.

**Pre conditions**

None.

**Parameters**

An external service

**Post conditions** 

1. The external service was added to the system 

**Sequence of events**

1. The system asks for the new external service details.
2. The system validates the correctness of those details 
3. The system returns a success message

**Alternative flows**

1. Some details are not valid.
   
   1.1. send an appropriate error message.

   1.2. enable to try fixing those details.