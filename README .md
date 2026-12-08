# UniSphere – Smart Campus Portal

UniSphere is a front-end campus management portal that brings common academic activities into one place. It provides separate dashboards for **Administrators** and **Students**, with navigation and available actions based on the selected role.

## Project Overview

The project is built with **HTML, CSS and vanilla JavaScript**. It runs in the browser and uses the browser's **Local Storage** to save demo users, courses, tasks, announcements, assignments, quizzes and results. It is a front-end prototype; it does not use a server-side database or production authentication system.

## Main Features

### 1. Login and Role Selection
- The welcome page lets the user select either Student or Administrator.
- The email is checked for a valid email format, and the demo password must contain at least four characters.
- After successful validation, the selected role is saved in Local Storage and the user is redirected to the matching dashboard.
- The password visibility button can show or hide the entered password.

### 2. Administrator Dashboard
Administrators can:
- View an overview of campus information and activity.
- Add new courses and edit or delete existing courses.
- View the weekly class schedule.
- Publish announcements under Academic, Examination, Event or General categories, and remove announcements.
- Review the task list and mark tasks as complete or pending.
- Publish assignments with a course, due date and instructions.
- Create one-question multiple-choice quizzes with four options and a selected correct answer.
- Delete published assignments and quizzes.

### 3. Student Dashboard
Students can:
- View their academic overview and course information.
- Browse courses and search or filter them by semester and completion status.
- View the weekly class schedule.
- Add personal academic tasks with a course, due date and priority.
- Filter tasks, mark them complete and delete them. The sidebar displays the number of pending tasks.
- Read campus announcements and filter them by category.
- View published assignments and mark an assignment as submitted.
- Attempt available multiple-choice quizzes and view the result.
- Update basic profile details in the My Profile section.

### 4. Shared Interface Features
- Responsive layout with a collapsible mobile sidebar.
- Light and dark theme toggle; the selected theme is saved in the browser.
- Notifications shortcut opens the announcements section.
- Sign-out clears the current demo login and returns to the welcome page.

## Technologies Used
- **HTML5** – page structure and forms
- **CSS3** – styling, responsive layout and themes
- **JavaScript (Vanilla JS)** – navigation, validation, dashboard rendering and application logic
- **Browser Local Storage** – saving prototype data between page reloads
- **Google Fonts** – DM Sans and Manrope typography

## Project Structure

```text
smart-campus-portal/
├── index.html          # Login and role-selection page
├── admin.html          # Administrator dashboard entry page
├── student.html        # Student dashboard entry page
├── css/
│   └── style.css       # Application styles and responsive design
├── js/
│   ├── login.js        # Login validation and role-based redirect
│   └── app.js          # Dashboard, features and Local Storage logic
└── README.md           # Project documentation
```

## How to Run the Project

1. Download and extract the project ZIP file.
2. Open the `smart-campus-portal` folder in **Visual Studio Code**.
3. Open `index.html` in a browser. You can also run it with the VS Code **Live Server** extension.
4. Select Student or Administrator on the login page.
5. Enter any valid email address and a password containing at least four characters, then click **Continue to portal**.
6. Use the dashboard sidebar to explore the features available for that role.

**Demo login:** This is a prototype, so no registered account is required. Use a valid-format email (for example, `student@example.com`) and any password with at least four characters. Select the role you want to explore.

## Data and Important Notes

- Data is saved in the current browser's Local Storage, so it remains available after refreshing the page in that browser.
- The prototype uses these Local Storage entries: `unisphereUser`, `unisphereCourses`, `unisphereAnnouncements`, `unisphereTasks`, `unisphereAssignments`, `unisphereQuizzes`, `unisphereSubmissions`, `unisphereQuizResults` and `unisphereTheme`.
- Clearing browser site data may remove the saved project data. Different browsers or devices do not share this data.
- The login is for demonstration only. Passwords are not authenticated by a server, and the app does not provide real multi-user access control or cloud synchronization.

## Purpose

UniSphere demonstrates how a role-based campus portal can organize course information, schedules, announcements, student tasks, assignments and quizzes through a simple, responsive web interface.
