# Firebase Todo App

A modern Todo application built using **HTML, CSS, JavaScript, Firebase Authentication, and Cloud Firestore**.

The application allows users to create personal task lists, track completion progress, analyze productivity trends, and securely manage tasks using Firebase Authentication.

---

## Features

### Authentication

* User Registration (Email & Password)
* User Login
* Secure User Logout
* Firebase Authentication Integration

### Task Management

* Add New Tasks
* Mark Tasks as Complete
* Delete Tasks
* Clear Completed Tasks
* Filter Tasks:

  * All Tasks
  * Active Tasks
  * Completed Tasks
  * Forwarded Tasks

### Productivity Tracking

* Completion Progress Bar
* Same-Day Completion Tracking
* Forwarded Task Detection
* Task Statistics Dashboard
* Completion Rate Analytics
* Best Streak Calculation
* Last 7 Days Activity Chart
* 14-Day Consistency Timeline

### Cloud Storage

* Tasks stored in Firebase Firestore
* Real-time synchronization
* User-specific task isolation

---

## Technologies Used

### Frontend

* HTML5
* CSS3
* Vanilla JavaScript

### Backend Services

* Firebase Authentication
* Firebase Firestore Database
* Firebase Hosting

### UI Libraries

* Tabler Icons
* Google Fonts (Lora, DM Mono)

---

## Project Structure

```text
todo-app/
│
├── public/
│   └── index.html
│
├── firebase.json
├── .firebaserc
├── README.md
│
└── firestore.rules
```

---

## Firebase Configuration

Create a Firebase project and enable:

### Authentication

Enable:

```text
Authentication
└── Sign-in Method
    └── Email/Password
```

### Firestore Database

Create a Firestore Database and configure security rules.

Example development rule:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/sharath6402/ToDo-app.git

cd ToDo-app
```

### Install Firebase CLI

```bash
npm install -g firebase-tools
```

### Login to Firebase

```bash
firebase login
```

### Initialize Firebase

```bash
firebase init
```

Select:

```text
Hosting
Firestore
Authentication
```

---

## Deployment

Deploy to Firebase Hosting:

```bash
firebase deploy
```

After deployment:

```text
https://your-project-id.web.app
```

---

## Local Development

Serve locally using Firebase:

```bash
firebase serve
```

or

```bash
firebase emulators:start
```

---

## Dashboard Metrics

The application tracks:

### Same-Day Completion Rate

Percentage of tasks completed on the day they were created.

### Forwarded Tasks

Tasks completed after their creation day.

### Best Streak

Number of consecutive days where all tasks created on that day were completed.

### Productivity Timeline

14-day visual history of completed and forwarded tasks.

---

## Future Improvements

* Task Categories
* Task Priority Levels
* Due Dates
* Dark Mode
* Google Sign-In
* Task Search
* Task Reminders
* Mobile PWA Support
* Calendar Integration
* Export Tasks to CSV/PDF

---

## Author

**Sharath T S**

GitHub:
https://github.com/sharath6402

---

## License

This project is licensed under the MIT License.
