# Firebase Todo App

A modern cloud-synchronized Todo application built using HTML, CSS, JavaScript, Firebase Authentication, Firebase Firestore, and Firebase Hosting.

The application allows users to securely manage tasks across multiple devices while keeping data synchronized in real time through Firestore.

---

## Features

### Authentication

* User Registration
* User Login
* Secure Logout
* Email & Password Authentication using Firebase Auth

### Task Management

* Create Tasks
* Complete Tasks
* Delete Tasks
* Filter Tasks
* Real-time Task Synchronization

### Cloud Synchronization

* Tasks stored in Firestore
* Real-time updates using Firestore Snapshot Listeners
* Same account accessible across multiple devices
* User-specific task isolation

### Productivity Tracking

* Completion Progress Tracking
* Forwarded Task Detection
* Daily Activity Metrics
* Task Completion Analytics

### User Profiles

Automatic creation of user profile documents:

```text
users/
 └── {uid}
```

Stores:

* Email
* Theme Preference
* Default Filter
* Account Metadata

---

## Technology Stack

### Frontend

* HTML5
* CSS3
* Vanilla JavaScript

### Backend Services

* Firebase Authentication
* Firebase Firestore Database
* Firebase Hosting

### Deployment

* Firebase Hosting

---

## Project Architecture

```text
Browser
   │
   ▼
Firebase Authentication
   │
   ▼
Firestore Database
   │
   ├── users
   │     └── uid
   │
   └── tasks
         └── taskId
```

---

## Firestore Collections

### users

```json
{
  "uid": "USER_ID",
  "email": "user@example.com",
  "theme": "light",
  "defaultFilter": "all",
  "createdAt": "timestamp"
}
```

### tasks

```json
{
  "uid": "USER_ID",
  "text": "Brush teeth",
  "done": false,
  "createdAt": "timestamp",
  "updatedAt": "timestamp",
  "createdDay": "2026-06-08",
  "completedDay": null,
  "forwarded": false
}
```

---

## Prerequisites

Install:

### Git

https://git-scm.com/downloads

### Node.js

https://nodejs.org

Verify:

```bash
node -v
npm -v
```

### Firebase CLI

```bash
npm install -g firebase-tools
```

Verify:

```bash
firebase --version
```

---

## Firebase Setup

### Create Firebase Project

1. Open Firebase Console
2. Create a new project
3. Enable Google Analytics (optional)

### Enable Authentication

Firebase Console

```text
Authentication
  └── Sign-in Method
         └── Email/Password
```

Enable Email/Password Authentication.

---

### Create Firestore Database

Firebase Console

```text
Firestore Database
   └── Create Database
```

Start in Test Mode during development.

---

## Firestore Security Rules

Replace rules with:

```javascript
rules_version = '2';

service cloud.firestore {

 match /databases/{database}/documents {

  match /tasks/{taskId} {

   allow create:
    if request.auth != null &&
       request.auth.uid ==
       request.resource.data.uid;

   allow read, update, delete:
    if request.auth != null &&
       request.auth.uid ==
       resource.data.uid;
  }

  match /users/{userId} {

   allow read, write:
    if request.auth != null &&
       request.auth.uid ==
       userId;
  }
 }
}
```

Publish the rules.

---

## Firestore Index

Create the following composite index:

### Collection

```text
tasks
```

### Fields

```text
uid         Ascending
createdAt   Descending
```

### Query Scope

```text
Collection
```

Wait until the index status becomes:

```text
Enabled
```

---

## Clone Repository

```bash
git clone https://github.com/sharath6402/ToDo-app.git

cd ToDo-app
```

---

## Configure Firebase

Open:

```text
index.html
```

Replace the Firebase configuration object with your own Firebase project credentials.

Example:

```javascript
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

---

## Run Locally

Open:

```text
index.html
```

or use:

```bash
npx serve .
```

---

## Deploy to Firebase

Login:

```bash
firebase login
```

Initialize:

```bash
firebase init hosting
```

Deploy:

```bash
firebase deploy
```

Example:

```text
https://your-project-id.web.app
```

---

## Future Improvements

* Dark Mode Synchronization
* Offline Firestore Persistence
* Progressive Web App (PWA)
* Notifications
* Task Categories
* Task Priorities
* AI Task Prioritization
* Recurring Tasks
* Calendar Integration

---

## Author

Sharath T S

GitHub:
https://github.com/sharath6402

---

## License

MIT License
