# 1. Functional Requirements
## 1.1 User Authentication
**RQ 1.1.1.** For one user the login-state can be either logged in or
not logged in.

**RQ 1.1.2.** The system shall store the login-state in a server session.

**Scenario 1.1.1. User login**

*Precondition: The user is not logged in.*
1. The user accesses the system.
2. The user is asked to provide username and password on a log-in page.
3. The user provides a correct username and password.
4. The user is logged in and a functionality page is shown

**RQ 1.1.3. Scenario 1.1.1 should be supported by the system.**

**Scenario 1.1.2. User logout**

*Precondition: The user is logged in.*
1. The user accesses the system.
2. The user is presented to a page that includes a logout link.
3. The user requests to be logged out.
4. The user is logged out and informed about this through on the next page
that is displayed.

**Requirement 1.1.4. Scenario 1.1.2 should be supported by the system.**

**Scenario 1.1.3. Failed user login**
*Precondition: The user is not logged in.*
1. The user accesses the system.
2. The user is asked to provide a user name and password on a log-in page.
3. The user provides a user name and password that is not registered in the
database.
4. The user is not logged in and an error message is shown. The user is again
asked to provide user name and password

**Requirement 6.1.5. Scenario 6.1.3 should be supported by the system.**

**Requirement 6.1.6. When a user reaches the system and is not logged in he/she should be asked to provide a username and a password. No other information should be provided to the user.**

**Requirement 6.1.7. When a user submits a username and a password, they should be compared to the list of users and if the user should be granted access to the system the server-state should be changed to “logged in” and the functionality page shown.**

**Requirement 6.1.8. All pages shown to a logged in user should include a log out functionality, e.g. a button for logging out of the system.**

**Requirement 6.1.9. If a logged in user is inactive for longer than 20 minutes he/she should be logged out and required to log in again before continuing using the system.**