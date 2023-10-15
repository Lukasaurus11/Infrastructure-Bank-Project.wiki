## 1. Introduction
This is the SRS of the IE Bank Application system, which corresponds to documentation which the system did not previously have, but also adds new features as requested. The current system lacks the ability to safely store users inside for persistent information store, a homepage to welcome the users of set app, or the ability to scale based on necessity.
### Important features Added:
* A Home Page to greet the users each time the application is launched, with the possibility to go different components around the application.
* A country field which we can then use to segment the customers as needed, as well as always having more information about them.
* A UAT (User Acceptance Testing) Environment, which mirrors the production environment for testing new features before they would go into a fully production setting
* Monitoring with Azure Monitor and Application Insights, which allow us to be more clearly what is going on on the different parts of the website.
* GitHub Actions, which allow us to implement a more automate branch based workflow which leads to more efficient code management and more productivity.

In summary what this project aims to do is to improve the IE Bank System, making it more reliable, easier to manage, introduce new features to it, optimizing workflows and fix any problems that it might have. 

## 2. Constrains
* Standard Constrains
    * The resources are deployed on Microsoft Azure. This limits us to adhere to Azure's schemas for deploying resources as well their best practices for cloud-native applications. GitHub Actions will be the ones deploying to the Azure Cloud, having a specific format to follow.
* Time Constrains & Budget Constrains
    * The project is set to be delivered on October 15th at 11:59pm. We are also limited by the resource group assigned to the developers.
* Required Tools
    * The project is built using different technologies, depending on the part of the application we are working on.
    * Backend:
        * Built with Python, more specifically the Flask Framework, as well a PostgreSQL database used for persistent data storage.
    * Frontend:
        * Built with Vue.js for building the different webpages served to the user, as well as handling requests to the backend.
    * Infrastructure:
        * Using bicep technologies to be able to deploy the necessary resources to Azure
    * On top of this we also have GitHub to store all of the code developed for the application, and GitHub actions to automate the resource creating and deployment to Azure.
    * Azure will be the cloud platform used to host our resources as mentioned before.

## 3. General System Description
### 3.1 System
The IE Bank application is designed not to be a self-contained system, but to use different resources from different places. The way the system is designed allows it to interact with different systems such a PostgreSQL database, the Azure Cloud Platform to check for its resources, and more.
#### Components
* Frontend: built with Vue.js as mentioned before it allows the user to interact with the different services inside of the application.
* Backend: built in Python, using mainly Flask, it manages the API calls that the frontend sends to the database, by exposing the different RESTful APIs.
* Database: a PostgreSQL database used for persistent data storage
* Azure Cloud Platform: used for hosting our different resources, as well as providing us with insightful info on how this resources might be doing.
* GitHub: provides a code storage for all of our code, as well as allowing us to have automated deployment via the workflows.

### 3.2 System Architecture design
For the backend, the system itself follows a modular architecture, following the principles of RESTful API design. It has four main components;
* Flask Application; It is the main component of the back end system, being able to handle HTTP requests.
* Database; The database of the project is a PostgreSQL database, which is then interacted with via the Flask-SQLAchemy via the psycopg2 library. This is what allows our data to be persistent once stored.
* Configuration; we use the python-dotenv, which allows the system to load environment variables, settings and secrets.
* Testing; For testing the system uses the pytest framework. This allows us to do unit testing. With the pytest-cov framework we also  get coverage analysis for insightful info.

Below it will be provided a high level diagram showing how all of the components interact.
![Relation Map](https://github.com/Lukasaurus11/Back-End-Bank-Project/assets/86990026/03ebc2b5-93fe-4d07-bc91-fdeb378aeb8b)

### 3.3 Release strategy & environments design
#### Release Strategy:
The application follows a CI/CD (Continuous Integration / Continuous Deployment) model, all using GitHub actions. This facilitates the process of having the most updated resources be deployed to the Azure cloud, since any code changes that are pushed will also update the azure resources. There are 3 main points for the release strategy;
1. Development phase: Code is developed, implementing new features, creating new branches for their work, which are then submitted via a pull request.
2. Code Review: For the code to pass to the next stage there is a pull request review so that all of the changes are accepted by a verified user, as well as the code having to go through different automated tests.
3. Deployment: The workflows are built so that any changes made in the different branches are then merged to the main branch, and are then deployed to the Azure Cloud.

#### Environments:
* Local Environment: The purpose its for developing different features locally.
* Development Environment: The purpose is to deploy code to cloud in a restricted size.
* User Acceptance Environment: The purpose is to test the application on a production-like level without it reaching actual users. One of the key differentiators is that it uses more powerful Azure resources than the Development Environment.

## 4. Functional requirements
### Current Features
* The system supports the addition of new users to the system.
* The system supports to query for a specific user given its UID.
* The system supports the update of a specific user given its UID.
* The system supports the deletion of a specific user from the system given its UID.

### New Features
* The addition of a Home Page greeting the users upon loading up the site.
* A country field parameter added to all of the accounts.

### Sources of Inputs
* User Inputs: The User Inputs are made through forms on the website, being them for accessing a webpage, creating a user, or editing an existing user name.
* API Calls: Backend API endpoints to interact with the database.

### Input Validation
1. Account Fields: 
    * Account creation: the name, currency and country fields all have to be filled, with the currency field only accepting $ or € as valid inputs for the account to be created
    * Account edit: When editing an account username, the name has to have a minimum length of one character for the update to go through.
2. HTTP Requests:
    * The system only accepts GET, POST, PUT and DELETE requests, each of them linked with a different functionality.

### Processing Requirements
   * Database Operations: The PostgreSQL database will handle operations of read, create, update and delete for the different actions in relation to the users.
   * Error Handling: Proper error messages should be displayed as necessary when an operation fails to complete.

### Outputs
   * Account Information: Corresponding account information will be displayed as requested.
   * Error Messages: Corresponding error messages will be displayed as necessary.

## 5. Interface requirements
### Main Interfaces
1. Web User Interface
    * Primary interface for the users to interact with the application. Built using Vue, and styled using CSS. Allows the user to the different information about the different accounts.
2. RESTful API
    * The backend API serves are the bridge between the backend and the frontend to gather all the necessary information. The APIs are in charge of handling the different requests and responses for the different functionalities when dealing with accounts, all done through Flask, and SQLAlchemy.
3. Database Interface
    * The backend interacts directly with the PostgreSQL database directly to perform the read, update, create and delete operations mentioned before.
4. Azure Cloud Interface
    * All of the resources that the application needs to work are hosted directly in Azure, which then allow us to manage them as necessary via the Azure CLI or the Azure portal itself.
5. GitHub Interface
    * All of the corresponding code to work on the application is hosted in GitHub, divided into three different repositories, all properly named with the part they host. On top of this it provides us with version control, code reviews and automated deployment via the GitHub Workflows, under the actions tab.

## 6. Non-functional requirements
### 6.1 System maintenance and support
#### Maintenance Requirements
1. Regular Updates: Throughout the development of the newly different requirements, the system will undergo different maintenances on the different repositories to ensure functionalities and compatibility on the different components of the application.
2. Monitoring: Thanks to the use of Azure Application Insights and Azure Monitor, there will be real-time monitoring for the application, notifying the user based on different thresholds about different factors, such as website traffic. 

#### Support Requirements
1. Documentation: Comprehensive documentation is provided and maintained to provide clear instructions on how to start developing the add on external environments, and well with functionality problems.

## 7. Software modelling
### 7.1 Use Case and Sequential model
#### Access to the Home Page:
| **Attribute** | **Description** |
| ------------- | ----------------|
| Use Case | Access to the home page. |
| Summary | The users accesses the IE Bank Homepage, where the user can then go to the skull component, or the accounts component. |
| Basic Flow | 1. The user opens and loads the application.<br>2. If the user clicks on the Skull component.<br>2.1 The information about the database is loaded into the website.<br><br>3. If the user clicks on the Accounts component.<br>3.1 The system fetches all of the information about the users via its API.<br>3.2 All of the users present in the database will be displayed to the user. |
| Postconditions | The user sees the homepage. |

#### Add new account:
| **Attribute** | **Description** |
| ------------- | ----------------|
| Use Case | Adding new accounts to the system |
| Summary | The user adds a new account to the bank system with all the required information |
| Basic Flow | 1. Inside of the accounts page the user clicks on the add account component.<br>2. The frontend shows a form for the user to fill.<br>3. Once the form is filled the frontend sends the request to create a new user to the backend via its API.<br>4. The backend responds with the corresponding code for the successful addition of the user.<br>5. The frontend sends a new call to the backend to fetch all users inside of it.<br>6. The frontend received the new information and displays all the users accordingly. |
| Postconditions | The new account is added into the system and displayed accordingly. |

#### Editing an Accounts Name:
| **Attribute** | **Description** |
| ------------- | ----------------|
| Use Case | Editing the name of an existing account |
| Summary | The user is able to edit the account name of an existing account |
| Basic Flow | 1. The user clicks on the edit component on an already existing account.<br>2. A form is provided to the user to edit the name.<br> 3. The user supplies a new name for that user and clicks on the update component.<br>4. Validation is in place to see if the new name provided is valid.<br>5. If the name provided is valid, the frontend updates the name automatically and sends a request to the backend.<br> 6. The backend via the API calls updates the name. |
| Postconditions | The name of account is modified and updated.|

### 7.2 Class model
The class model provides more insight into our only current class inside of the application which refers to the **Account** class. As seen on the image below the image has 6 different attributes which are:
* Account_name
* Account_country
* Account_number
* Account_balance
* Account_currency
* Account_status

Its important to note that the account_number is a 20 length int composed of random numbers, which ensures that each account will have a random value.

![account_schema](https://github.com/Lukasaurus11/Back-End-Bank-Project/assets/86990026/74fb3fee-8286-43cf-9995-2c12fe9c1d45)

### 7.3 Database modelling
The database modelling, based on this projects is pretty simple. We have 1 main table to store the accounts, with the same attributes as discussed above, which are:
* Account_name
* Account_country
* Account_number
* Account_balance
* Account_currency
* Account_status
Due to the simplicity of the model, and it coming out to be very similar as the image shown above for the Account class no image will be provided.

## 8. Software Quality Assurance (SQA) requirements
### 8.1 Test plan
The testing plan refers to aligns with the requirements mentioned above for the development of the application. The goal with the tests is to ensure quality as well as reliability across the new features designed for the application. There were two main approaches for the testing on this project, consisting of Unit tests and Functional tests. By Unit tests we refer to our ability to test the different attributes inside of the our Account class, while the Functional tests refer to our testing based on the different routes that our system provides, making sure that they return the corresponding codes, when executed correctly. This tests run automatically when executing the workflow for the backend to make sure that the system will be able to perform correctly when retrieving, storing or updating information.

#### Newly Added Tests
#### Functional Tests Added:
1. Delete Account Test:
    * Description: We are checking if the delete function works correctly, as well as returning the corresponding response code.
    * Steps:
        * Given a Flask application
        * When the '/accounts' page is deleted (DELETE)
        * Then check the response is valid, receiving a 200 response code.

2. Getting an Account by its ID:
    * Description: We are checking if we can retrieve an account successfully given its ID.
    * Steps:
        * Given a Flask application
        * When the '/accounts' page is requested (GET)
        * Then check the response is valid, receiving a 200 response code.

#### Unit Tests Added:
1. Testing the account repr attribute:
    * Description: Each account has the attribute repr, which calls an event on the account that it was triggered, giving us the account id where it came from
    * Steps:
        * Given a Flask application
        * When a new Account is created
        * Then check the __repr__ method is define correctly

2. Testing the account deactivate attribute:
    * Description: We are checking if the method to deactivate an account works correctly.
    * Steps:
        * Given a Flask application
        * When a new Account is created
        * Then check the __deactivate__ method is define correctly