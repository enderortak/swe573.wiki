# 1. Functional Requirements
## 1.1 User Authentication
**RQ 1.1.1.** For one user the login-state can be either logged in or
not logged in.

**RQ 1.1.2.** The system shall store the login-state in a server session.

**Scenario 1.1.1.** User login

*Precondition: The user is not logged in.*
1. The user accesses the system.
2. The user is asked to provide username and password on a log-in page.
3. The user provides a correct username and password.
4. The user is logged in and a functionality page is shown

**RQ 1.1.3.** Scenario 1.1.1 should be supported by the system.

**Scenario 1.1.2.** User logout

*Precondition: The user is logged in.*
1. The user accesses the system.
2. The user is presented to a page that includes a logout link.
3. The user requests to be logged out.
4. The user is logged out and informed about this through on the next page that is displayed.

**RQ 1.1.4.** Scenario 1.1.2 should be supported by the system.

**Scenario 1.1.3.** Failed user login

*Precondition: The user is not logged in.*
1. The user accesses the system.
2. The user is asked to provide a user name and password on a log-in page.
3. The user provides a user name and password that is not registered in the
database.
4. The user is not logged in and an error message is shown. The user is again
asked to provide user name and password

**RQ 1.1.5.** Scenario 1.1.3 should be supported by the system.

**RQ 1.1.6.** When a user reaches the system and is not logged in he/she should be asked to provide a username and a password. No other information should be provided to the user.

**RQ 1.1.7.** When a user submits a username and a password, they should be compared to the list of users and if the user should be granted access to the system the server-state should be changed to “logged in” and the functionality page shown.

**RQ 1.1.8.** All pages shown to a logged in user should include a log out functionality, e.g. a button for logging out of the system.

**RQ 1.1.9.** If a logged in user is inactive for longer than 20 minutes he/she should be logged out and required to log in again before continuing using the system.

## 1.2. User authorization

**RQ 1.2.1.** For one user the system-wide user role shall be one of the following:

* Visitor (Users without accounts or not logged in system users)
* System user (Logged in users)
* System administrator

**RQ 1.2.2.** Users with "visitor" role shall be able to sign up and view the public content of communities.

**RQ 1.2.3.** Users with "system user" role shall be able to join and create communities.

**RQ 1.2.4.** Users with "system administrator" role shall be able perform all available operations, plus some system administrative operations.

**RQ 1.2.5.** There shall be 2 community-specific roles:

* Community owner
* Community member

**RQ 1.2.6.** Users shall be able to have different roles for different communities.

**RQ 1.2.7.** Users with "community owner" role shall be able to perform all operations which users with "community member" role are able to perform, plus community-specific administrative operations. (Details are given in sections, 1.3, 1.5 and 1.6)

**RQ 1.2.8.** Users with "community member" role shall be able to perform community-specific content operations. (Details are given in sections, 1.4, 1.5 and 1.6)

## 1.3 Creating a Community

**RQ 1.3.1.** System users shall be able to create their own community by filling a form.

**RQ 1.3.2.** Each system user can create multiple communities.

**RQ 1.3.3.** Each community name should be unique.

**RQ 1.3.4.** System members shall be given the "community owner" role for the communities they have created.

**RQ 1.3.5.** Community owners shall be able to edit information and configuration of the community.

**RQ 1.3.6.** Community owner shall be able to create community-specific data types. (Communities may have more than one community-specific data types)

**RQ 1.3.7.** Community owners shall be able to perform all operations which community members can perform.

**RQ 1.3.8.** Community owners shall be able to dismiss their communities any time they want.

## 1.4 Joining a Community

**RQ 1.4.1.** System users shall be able to join communities which they desire.

**RQ 1.4.2.** For one user, community member state can be either "member" or "not member" for each community.

**RQ 1.4.3.** Each user can be a member of multiple communities.

**RQ 1.4.4.** System members shall be given the "community member" role for the communities they have joined.

**RQ 1.4.5.** Community members shall be able to add new content, edit their own content and comment/rate other users' contents.

**RQ 1.4.6.** Community members shall be able to end their community memberships any time they want.

## 1.5 Creating/Editing/Deleting Community Content

**RQ 1.5.1.** Community members shall be able to create community-specific content by using content-specific forms.

**RQ 1.5.2.** Community members shall be able to edit/delete the content they have created.

**RQ 1.5.3.** Community owners shall be able to edit/delete the content which belongs to their community.

## 1.6 Community Content Interactions

**RQ 1.6.1.** Community members shall be able to comment/rate community content created by other users.

**RQ 1.6.2.** Community members shall be able to delete their comments or undo their rating operations.

**RQ 1.6.3.** Community owners shall be able to edit/delete the content interactions which belong to their community.

# 2 Non-Functional Requirements

**RQ 2.1.** The system should be designed as a web application.

**RQ 2.2.** The system should be hosted on a public server.

**RQ 2.3.** PostgreSQL or MongoDB shall be used for data storage.

**RQ 2.4.** The system should be implemented in Java or Python programming language.

**RQ 2.5.** Source code of the system should be available on GitHub.