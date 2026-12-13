# JOIN – Task Management & Contact Management

JOIN is a web-based task management application that combines a Kanban board with contact management. It helps users organize tasks, track progress, manage deadlines, and keep assigned contacts in one place.

The project was developed as a group project at Developer Akademie.

## Preview

## My Contribution

As part of this team project, I was responsible for designing and implementing the following parts of the application:

### Login Page
- Design and implementation of the login interface
- Styling and layout of the login form
- Integration of the JOIN branding

### Sign Up Page
- Design and implementation of the registration interface
- Styling and layout of the signup form

### JOIN Logo
- Design of the JOIN logo
- Integration of the logo into the application

**My focus:** Frontend design, user interface development, and responsive implementation.



### Summary

![JOIN Summary dashboard](./assets/img/summary.png)

### Add Task

![JOIN Add Task page](./assets/img/addTask.png)

## Project Structure

Page logic, API communication, database operations, and HTML templates are separated into individual files. The list below is not necessarily complete.

| File                   | Responsibility                                          |
| ---------------------- | ------------------------------------------------------- |
| `js/script.js`           | Shared functionality, session handling, navigation, profile menu |
| `login.js`             | Login and guest login                                   |
| `authApi.js`           | Authentication-related database requests                |
| `signup.js`            | Signup form validation                                  |
| `firebaseConfig.js`    | Firebase configuration and request helper               |
| `board.js`             | Kanban board interactions                               |
| `tasksApi.js`          | Task database operations                                |
| `tasksDb.js`           | Task data structure and constants                       |
| `tasksTemplates.js`    | Task and board HTML templates                           |
| `addTask.js`           | Creating and editing tasks                              |
| `contacts.js`          | Contact management interactions                         |
| `contactsApi.js`       | Contact database operations                             |
| `contactsDb.js`        | Contact data structure and initial data                 |
| `contactsTemplates.js` | Contact-related HTML templates                          |
| `summary.js`           | Summary dashboard calculations and display              |

## Data Storage

JOIN uses the **Firebase Realtime Database**. The API modules communicate with it through REST requests and handle data for users, tasks, and contacts.

> **Warning:** The privacy policy currently refers to Supabase, while the code uses Firebase Realtime Database. This must be corrected before the project is presented as production-ready.

## Project Context

JOIN is an educational group project. It demonstrates frontend development, REST-based database communication, authentication flows, task management, and responsive user interfaces. It is not intended to replace a full business CRM or enterprise project management platform.
