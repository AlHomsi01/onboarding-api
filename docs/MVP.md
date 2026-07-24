\# Onboarding API – MVP Definition



\## 1. Problem Description



When a new employee is about to start, HR, IT, managers, and other responsible people must complete several onboarding activities before and after the employee's start date.



Employee information may already exist in an HR system or database. However, the onboarding process often requires manual follow-up. This creates a risk that important tasks are forgotten, completed too late, or not followed up correctly.



For example:



\* A computer may not be ordered before the employee starts.

\* A company account may be created too late.

\* Welcome information may not be sent.

\* Bank account information may not be collected on time.

\* Responsible people may not know which tasks are completed or still pending.

\* The employee may start without the required equipment, access, or information.



The Onboarding API will store employees, onboarding tasks, deadlines, responsible roles, and task statuses in one system.



The first version will help HR create and follow an onboarding process. Later versions can add automation, such as automatic reminders, notifications, standard onboarding checklists, and scheduled messages.



\## 2. Users



\### Primary User: HR Administrator



The HR administrator is the main user of the MVP.



The HR administrator should be able to:



\* Register a new employee.

\* Enter the employee's start date.

\* Create onboarding tasks.

\* Assign deadlines to tasks.

\* View completed, pending, upcoming, and overdue tasks.

\* Update employee information.

\* Follow the overall onboarding status.



\### Future Users



The following users may be added in later versions:



\* IT staff

\* Managers

\* New employees

\* System administrators



These users are not included in the first MVP version.



\## 3. Central Use Cases



\### Use Case 1: Register a New Employee



An HR administrator registers a new employee with basic information, such as:



\* First name

\* Last name

\* Email address

\* Job title

\* Department

\* Start date



The system saves the employee and makes it possible to create an onboarding process for that person.



\### Use Case 2: Manage Onboarding Tasks



An HR administrator creates onboarding tasks for the employee.



Example tasks include:



\* Order a computer.

\* Create a company account.

\* Prepare access permissions.

\* Send welcome information.

\* Collect bank account information.

\* Schedule an introduction meeting.



Each task can contain:



\* A title

\* A description

\* A deadline

\* A status

\* A responsible role



The HR administrator can update a task and mark it as completed.



\### Use Case 3: Follow the Onboarding Status



An HR administrator views the employee's onboarding progress.



The system should show:



\* Completed tasks

\* Pending tasks

\* Upcoming tasks

\* Overdue tasks

\* The employee's overall onboarding status



This helps HR identify missing or delayed activities before the employee starts.



\## 4. MVP Scope



\### Included in Version 1



The first version of the Onboarding API will include the following functionality:



\#### Employee Management



The HR administrator can:



\* Create a new employee.

\* View all employees.

\* View one specific employee.

\* Update employee information.

\* Delete an employee.



Each employee will contain basic information such as:



\* First name

\* Last name

\* Email address

\* Job title

\* Department

\* Start date

\* Onboarding status



\#### Onboarding Task Management



The HR administrator can:



\* Create an onboarding task for an employee.

\* View all tasks for an employee.

\* Update an onboarding task.

\* Delete an onboarding task.

\* Mark a task as completed.



Each onboarding task will contain:



\* Title

\* Description

\* Deadline

\* Status

\* Responsible role

\* Employee reference



\#### Onboarding Status



The system will make it possible to identify:



\* Pending tasks

\* Completed tasks

\* Upcoming tasks

\* Overdue tasks



The first version will use task statuses and deadlines to help HR follow the onboarding process.



\### Not Included in Version 1



The following functionality will not be included in the first MVP version:



\* User login and authentication

\* Different permission levels

\* Employee self-service accounts

\* Automatic email notifications

\* Automatic reminder messages

\* Integration with existing HR systems

\* Integration with Microsoft Entra ID

\* Automatic creation of company accounts

\* Automatic ordering of computers

\* File uploads

\* A graphical web interface

\* Mobile application

\* Advanced reporting and analytics



These features may be added in later versions after the basic API is working correctly.



\## 5. Simple Data Model



The MVP will use two main entities:



1\. `Employee`

2\. `OnboardingTask`



An employee can have several onboarding tasks. Each onboarding task belongs to one employee.



\### Employee



The `Employee` entity represents a newly hired employee.



It will contain:



| Field        | Description                                    |

| ------------ | ---------------------------------------------- |

| `Id`         | Unique identifier for the employee             |

| `FirstName`  | Employee's first name                          |

| `LastName`   | Employee's last name                           |

| `Email`      | Employee's email address                       |

| `JobTitle`   | Employee's job title                           |

| `Department` | Department where the employee will work        |

| `StartDate`  | Date when the employee starts working          |

| `CreatedAt`  | Date and time when the employee was registered |



\### OnboardingTask



The `OnboardingTask` entity represents an activity that must be completed during the onboarding process.



It will contain:



| Field             | Description                                      |

| ----------------- | ------------------------------------------------ |

| `Id`              | Unique identifier for the task                   |

| `Title`           | Short name of the task                           |

| `Description`     | Additional information about the task            |

| `DueDate`         | Deadline for completing the task                 |

| `Status`          | Current status of the task                       |

| `ResponsibleRole` | Role responsible for completing the task         |

| `EmployeeId`      | Identifier of the employee connected to the task |

| `CreatedAt`       | Date and time when the task was created          |

| `CompletedAt`     | Date and time when the task was completed        |



\### Task Status



An onboarding task can have one of the following statuses:



\* `Pending`

\* `InProgress`

\* `Completed`



An overdue task does not need its own stored status.



A task is considered overdue when:



\* Its due date has passed.

\* Its status is not `Completed`.



\### Relationship



The relationship between the entities is:



\* One employee can have many onboarding tasks.

\* One onboarding task belongs to one employee.



```text

Employee 1 ──────── \* OnboardingTask

```



\### Calculated Onboarding Progress



The employee's onboarding progress can later be calculated from the employee's tasks.



For example:



\* Total number of tasks

\* Number of completed tasks

\* Number of pending tasks

\* Number of overdue tasks

\* Completion percentage



This information does not need to be stored directly in the first version. It can be calculated when the API receives a request.



\## 6. API Endpoints



The Onboarding API will use REST-style endpoints.



\### Employee Endpoints



| Method   | Endpoint                      | Description           |

| -------- | ----------------------------- | --------------------- |

| `POST`   | `/api/employees`              | Create a new employee |

| `GET`    | `/api/employees`              | Get all employees     |

| `GET`    | `/api/employees/{employeeId}` | Get one employee      |

| `PUT`    | `/api/employees/{employeeId}` | Update an employee    |

| `DELETE` | `/api/employees/{employeeId}` | Delete an employee    |



\### Onboarding Task Endpoints



| Method   | Endpoint                                              | Description                   |

| -------- | ----------------------------------------------------- | ----------------------------- |

| `POST`   | `/api/employees/{employeeId}/tasks`                   | Create a task for an employee |

| `GET`    | `/api/employees/{employeeId}/tasks`                   | Get all tasks for an employee |

| `GET`    | `/api/employees/{employeeId}/tasks/{taskId}`          | Get one onboarding task       |

| `PUT`    | `/api/employees/{employeeId}/tasks/{taskId}`          | Update an onboarding task     |

| `DELETE` | `/api/employees/{employeeId}/tasks/{taskId}`          | Delete an onboarding task     |

| `PATCH`  | `/api/employees/{employeeId}/tasks/{taskId}/complete` | Mark a task as completed      |



\### Onboarding Status Endpoint



| Method | Endpoint                                        | Description                            |

| ------ | ----------------------------------------------- | -------------------------------------- |

| `GET`  | `/api/employees/{employeeId}/onboarding-status` | Get the employee's onboarding progress |



The onboarding status response can contain:



\* Total number of tasks

\* Number of completed tasks

\* Number of pending tasks

\* Number of tasks in progress

\* Number of overdue tasks

\* Completion percentage



\### HTTP Method Explanation



\* `POST` creates new data.

\* `GET` reads existing data.

\* `PUT` updates existing data.

\* `PATCH` updates one specific part of existing data.

\* `DELETE` removes existing data.



\### Example



To retrieve all onboarding tasks for employee number `5`:



```http

GET /api/employees/5/tasks

```



To mark task number `12` as completed for employee number `5`:



```http

PATCH /api/employees/5/tasks/12/complete

```

\## 7. Acceptance Criteria



The MVP is considered complete when the following criteria are met.



\### Employee Management



\* An HR administrator can create a new employee.

\* Required employee information is validated.

\* An HR administrator can view all employees.

\* An HR administrator can view one employee by ID.

\* An HR administrator can update employee information.

\* An HR administrator can delete an employee.

\* The API returns an appropriate error when an employee does not exist.



\### Onboarding Task Management



\* An HR administrator can create an onboarding task for an existing employee.

\* Each task is connected to one employee.

\* An HR administrator can view all tasks for an employee.

\* An HR administrator can view one specific task.

\* An HR administrator can update a task.

\* An HR administrator can delete a task.

\* An HR administrator can mark a task as completed.

\* The completion date is saved when a task is completed.

\* A task cannot be created for an employee who does not exist.



\### Task Status and Deadlines



\* A task can have the status `Pending`, `InProgress`, or `Completed`.

\* A task is identified as overdue when its due date has passed and it is not completed.

\* A completed task is not shown as overdue.

\* The API can return completed, pending, in-progress, and overdue task information.



\### Onboarding Progress



\* The API can show the total number of tasks for an employee.

\* The API can show the number of completed tasks.

\* The API can show the number of pending tasks.

\* The API can show the number of tasks in progress.

\* The API can show the number of overdue tasks.

\* The API can calculate the employee's completion percentage.



\### API Quality



\* The API returns valid JSON responses.

\* The API uses appropriate HTTP status codes.

\* Invalid input returns a clear validation error.

\* Missing employees or tasks return `404 Not Found`.

\* Successfully created resources return `201 Created`.

\* Successfully deleted resources return `204 No Content`.

\* The API endpoints can be tested using Swagger.

\* The project can be built and started without errors.



\## 8. Technical Backlog



The technical backlog contains the implementation tasks required to build the Onboarding API MVP.



The tasks should be completed approximately in the following order.



\### 1. Create the ASP.NET Core Web API Project



\* Create a new ASP.NET Core Web API project.

\* Use the current supported .NET version.

\* Enable Swagger/OpenAPI.

\* Confirm that the application builds and starts successfully.



\*\*Priority:\*\* High



\### 2. Create the Project Structure



Create folders for the main parts of the application:



\* `Controllers`

\* `Models`

\* `Data`

\* `DTOs`

\* `Services`



\*\*Priority:\*\* High



\### 3. Create the Employee Model



Create the `Employee` model with the following properties:



\* `Id`

\* `FirstName`

\* `LastName`

\* `Email`

\* `JobTitle`

\* `Department`

\* `StartDate`

\* `CreatedAt`



\*\*Priority:\*\* High



\### 4. Create the Onboarding Task Model



Create the `OnboardingTask` model with the following properties:



\* `Id`

\* `Title`

\* `Description`

\* `DueDate`

\* `Status`

\* `ResponsibleRole`

\* `EmployeeId`

\* `CreatedAt`

\* `CompletedAt`



\*\*Priority:\*\* High



\### 5. Create the Task Status Enum



Create a task status type with the following values:



\* `Pending`

\* `InProgress`

\* `Completed`



\*\*Priority:\*\* High



\### 6. Configure the Database



\* Add Entity Framework Core.

\* Create the application database context.

\* Configure the relationship between employees and onboarding tasks.

\* Add the database connection configuration.

\* Create the first database migration.

\* Create the database.



\*\*Priority:\*\* High



\### 7. Create Employee DTOs



Create DTOs for:



\* Creating an employee

\* Updating an employee

\* Returning employee information



DTOs should prevent API users from directly controlling database-specific properties such as IDs and creation dates.



\*\*Priority:\*\* Medium



\### 8. Create Onboarding Task DTOs



Create DTOs for:



\* Creating an onboarding task

\* Updating an onboarding task

\* Returning onboarding task information



\*\*Priority:\*\* Medium



\### 9. Implement Employee Endpoints



Implement the following operations:



\* Create an employee

\* Get all employees

\* Get one employee

\* Update an employee

\* Delete an employee



\*\*Priority:\*\* High



\### 10. Implement Onboarding Task Endpoints



Implement the following operations:



\* Create a task for an employee

\* Get all tasks for an employee

\* Get one task

\* Update a task

\* Delete a task

\* Mark a task as completed



\*\*Priority:\*\* High



\### 11. Implement Onboarding Status



Create logic that calculates:



\* Total number of tasks

\* Number of completed tasks

\* Number of pending tasks

\* Number of tasks in progress

\* Number of overdue tasks

\* Completion percentage



\*\*Priority:\*\* Medium



\### 12. Add Input Validation



Validate important input such as:



\* Required names

\* Valid email addresses

\* Required task titles

\* Valid start dates

\* Valid deadlines

\* Valid task statuses



\*\*Priority:\*\* High



\### 13. Add Error Handling



The API should return clear responses when:



\* An employee does not exist.

\* An onboarding task does not exist.

\* Input data is invalid.

\* A task is connected to the wrong employee.

\* An unexpected server error occurs.



\*\*Priority:\*\* Medium



\### 14. Test the API with Swagger



Use Swagger to verify that:



\* Employees can be created, read, updated, and deleted.

\* Tasks can be created, read, updated, completed, and deleted.

\* Invalid requests return appropriate errors.

\* Onboarding progress is calculated correctly.



\*\*Priority:\*\* High



\### 15. Add Automated Tests



Create tests for important application logic, including:



\* Employee creation

\* Task creation

\* Task completion

\* Overdue task calculation

\* Onboarding completion percentage



More extensive unit and integration testing will continue during the GitHub Actions and CI sprint.



\*\*Priority:\*\* Medium



\### 16. Update Project Documentation



Update the project documentation with:



\* Project purpose

\* Technology choices

\* Local setup instructions

\* API endpoint overview

\* Database instructions

\* Example API requests



\*\*Priority:\*\* Medium



\## Definition of Done for the MVP



The technical MVP is complete when:



\* The project builds without errors.

\* The database can be created successfully.

\* Employee endpoints work correctly.

\* Onboarding task endpoints work correctly.

\* Onboarding progress can be calculated.

\* Input validation and basic error handling work.

\* The API can be tested through Swagger.

\* The project documentation explains how to run the application.



