## 1. Vision Statement
The vision for the TextMe Mobile Application is to provide users with a
convenient platform to text other users through utilizing Android devices.
The application allows users to text each other through mobile
android devices. 

## 2. Feature List
* **Adding Users**: Users can add other available users
* **Recent Conversations**: Users can check on recent conversations they had with other users
* **Edit Profile**: Users may also edit their information within the application.
* **Messaging**: Users can message other users.

## 3. Components
* **Login**: Allows users to use their accounts.
* **Forgot Password**: If the user has forgotten their password, they can get a confirmation code to access their account.
* **Create Account**: Allows users to create an account.
* **Edit Profile**: Allows users to modify profile information.
* **Add Users**: Allows users to add other users.
* **Search Users**: Allows a filter for searching for specific users.

## 4. UML Class Diagram
![](https://i.postimg.cc/FR4qHZBh/Main-UI-drawio.png)

## 4.5. Use-Cases

| Use Case | Description |
|   :--:   |   :--:   |

## 5. Architecture

### Summary

#### Presentation Layer
The presentation layer is responsible for handling the user interface functionality for the application.
Android Studio allows XML in order to allow a graphical UI for end-users to interact with.

#### Services Layer
The services layer hides the application's business logic, which provides a set of reusable functions and 
operations that can be access by different parts of the application. Moreover, the user will initially
use the main screen and decide whether to utilize the login, create account, or forgot password service.
When the user logins in to/creates their account, they will be able to access other features in the application.
As an example, the user can edit the profile picture, add, or search for other users.

#### Business Logic Layer
The business logic layer hides the logic and rules that define the functionality of the application.
In continuation, sensitive information that is given by the user is encrypted to ensure proper security
for their use within the application. Moreover, the user's data is common requested if a user wants to make
a change or has forgot sensitive information on their account.

#### Persistent Layer
The persistent layer is responsible for how the data is stored for the application.
Moreover, the backend service utilized for the TextMe application is Firestore. The service
allows real-time updates for changes within the application as well as an organization
of how the data should be stored.

#### Database Layer
The database layer is responsible for managing the data in a structured behavior.
As an example, I utilized the Firestore Database, Cloud Messaging, and Authentication
for messaging in the application as well as JavaMail to notify users of any
requested information.

### Architectural Design
Layered Architecture Design

![](https://i.postimg.cc/WzRFnyqr/Architecture-drawio.png)
