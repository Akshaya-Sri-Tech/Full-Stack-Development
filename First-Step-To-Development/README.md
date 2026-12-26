Development Tools Installation
1. Node.js
Download the LTS version from https://nodejs.org/ and install it.
Verify:
```bash
node -v
npm -v
```
2. React
Create a React app using Vite:
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```
3. Angular
Install the Angular CLI:
```bash
npm install -g @angular/cli
ng new my-angular-app
cd my-angular-app
ng serve --open
```
4. Express
Create a Node.js project and install Express:
```bash
mkdir my-express-app
cd my-express-app
npm init -y
npm install express
```
5. MongoDB
Download and install MongoDB Community Server from https://www.mongodb.com/try/download/community.
Follow the installer steps and start the MongoDB service. Verify the installation with:
```bash
mongosh
```