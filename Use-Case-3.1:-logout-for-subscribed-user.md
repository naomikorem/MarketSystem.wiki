**Description:** logout for subscribed user.

**Actors:** Subscribed user.

**Pre conditions:** user is logged in.

**Parameters:** None.

**Post conditions:** User is logged out, his shopping-cart is saved.

**Sequence of events:**
1. The logged in user sends a request to logout.
2. The system is saving the relevant info to the database and changing the user state to a guest user.

**Acceptance Test:**

|--|scenario description | input | expected output |
|--| --- | --- | --- |
|happy scenario | A logged-in user sends a request to logout from the system| None| User is now logged out from the system and the client is now a guest user |
|sad scenario | A guest user is trying to logout from the system| None| The system will return an error message, "You have to be logged in to perform this action." |