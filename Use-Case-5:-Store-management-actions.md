**Description:** store management actions. 
Store manager can perform management actions according to the permissions given by the one appointed him to the job.

**Actors:** Subscribed user that is a store manager.

**Pre conditions:** 

User is logged in and is a manager of the given store. 

**Parameters:** store identifier, action to act

**Post conditions:** The legal action was successfully performed in the store

**Sequence of events:**
1. The store manager does an action he is allowed to do be the one the appointed him to the position.

**Alternative sequence of events:**
1. The store owner choose an action that contradict its appointee permission.
2. An error occurs "You are not allowed to do this action, contradict the appointee policy".

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A manager of the given store ask to do a legal action about an existing store| store identifier, registered user identifier, an action| he legal action was successfully performed in the store|
|sad scenario | A manager of the given store ask to do an illegal action about an existing store| store identifier, registered user identifier, an action| The system will return an error message, "The given action isn't allowed in this store by your appointee" |