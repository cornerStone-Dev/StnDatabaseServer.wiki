# System Level Requirements

## 1. System Overview
With the end goal of providing a back-end for an Andriod and iOS app for my Church the following system is needed. A secure server with the ability to store data in a database. Lets walk through a use case.
1. HTTPS request to backend "establish" to kick off the HTTPS handshake as soon as possible.
2. User prompted to log in. Log in by sending back username and password plain text in HTTPS POST.
3. Hash user password and compare to stored hash.
4. If the hash matches proceed created a session token with expiration and privileges built in. Send back to User HTTPS OK 200 response.
5. User can now use App within account level access to submit data.
6. Data first stored locally and then sent to the back end server.
7. HTTP Post sent to alternate URI "/write" to be routed to "write" SCGI server.
8. Parse SCGI request.
9. Process input
      * Authenticate session token
      * Save/fetch data
10. Return data in HTTPS OK.
