# 🚀 First Step to Development

A beginner-friendly guide to downloading, installing and setting up the essential tools required for web development.

---

## 1. Node.js

Node.js is required to run JavaScript outside the browser and manage packages using npm.

**Installation**

- Visit the [official Node.js website](https://nodejs.org/).
- Download the **LTS version** for Windows.
- Open the `.msi` installer and follow the setup wizard.
- Complete the installation using the default settings.

**Verify Installation**

Open Command Prompt and execute:

```bash
node -v
npm -v
```

---

## 2. React

React is a JavaScript library used to build interactive user interfaces. I used Vite to create the React project.

**Setup**

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

Open the local URL displayed in the terminal to view the application.

---

## 3. Angular

Angular is a TypeScript-based framework used to build dynamic web applications.

**Installation & Setup**

Install Angular CLI globally:

```bash
npm install -g @angular/cli
```

Create and run an Angular project:

```bash
ng new my-angular-app
cd my-angular-app
ng serve --open
```

The application will automatically open in the browser.

---

## 4. Express

Express is a Node.js framework used to build web servers and backend APIs.

**Setup**

Create a project directory:

```bash
mkdir my-express-app
cd my-express-app
```

Initialize the project and install Express:

```bash
npm init -y
npm install express
```

Express is now installed and ready for backend development.

---

## 5. MongoDB

MongoDB is a NoSQL database used to store application data in flexible, document-based formats.

**Installation**

- Visit the [MongoDB Community Server website](https://www.mongodb.com/try/download/community).
- Select Windows and the MSI package.
- Download and run the installer.
- Choose the Complete installation option.
- Finish the setup and start the MongoDB service.

**Verify Installation**

Open Command Prompt and execute:

```bash
mongosh
```

---

## ✅ Result

Successfully downloaded, installed and configured Node.js, React, Angular, Express and MongoDB, setting up the environment for full-stack web development.