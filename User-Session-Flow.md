When a user access the platform, a first API call should be issued in order to know if a session is currently open and valid. This call will never returned an error, unless there is a network issue. In the event that the user is not currently logged in, an empty response will be received. However, if a session exists, the expiry time of this session will be returned. It is good practice to check that expiry time and allow the user to log in again if it's within a short period of time.

APIs:
* [User Session :: Create](https://nowboarding.ai/api/#post-/v1/user/session/create)
* [User Session :: Delete](https://nowboarding.ai/api/#post-/v1/user/session/delete)
* [User Session :: Get](https://nowboarding.ai/api/#get-/v1/user/session/get)



```mermaid
flowchart TD;
A[User Session :: Get];
B[Check Response];
C[Login Page];
D[Check Expiry];
E[User Session :: Delete];
F[User Session :: Create];
G[Ready & Logged In];
 A-->B;
 B-->|Empty Response| C;
 B-->|Session Exists| D;
 D-->|Expires Soon| E;
 E-->C;
 D-->|Expires Later| G;
 C-->F;
 F-->G;
```