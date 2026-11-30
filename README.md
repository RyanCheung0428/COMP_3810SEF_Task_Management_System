# TaskFlow Personal Task Manager

## Project Info

TaskFlow is a personal task manager for the COMP 3810SEF Fall 2026 group project. Users log in to create, search, edit, and delete private tasks. The web interface and REST API provide access to the same tasks.

## Group Info

**Group number** `G032`

| Member | Name | Student ID (SID) | Responsibilities |
| --- | --- | --- | --- |
| 1 | Won King Wing | 14393987 | Login, logout, sessions, and access control |
| 2 | Li Yuen Kwan | 14457650 | Registration and password reset |
| 3 | Cheung Wang Yan | 14302664 | Task list, search, filters, and completing or reopening tasks |
| 4 | Chiu Ching Yi | 13196515 | Creating, editing, and deleting tasks, plus validation and the cURL demo |
| 5 | CHAN Ka Leong | 13172609 | Site-wide CSS and responsive styling |
| 6 | GAN Zhuoming | 14281639 | Google Cloud Run deployment |

## Project File Overview

### Server and validation

| File | Purpose |
| --- | --- |
| [`server.js`](./server.js) | Connects to MongoDB and starts the Express application. Sets up EJS, static assets, MongoDB-backed sessions, page and API routes, and error handling. |
| [`task-input.js`](./task-input.js) | Defines task defaults and allowed statuses. Validates task fields and turns search inputs into MongoDB filters. |

### Routes

| File | Purpose |
| --- | --- |
| [`routes/auth.js`](./routes/auth.js) | Handles registration, password reset, login, and logout under `/api/auth`. Configures Passport's username and password strategy and provides the login check for the task API. |
| [`routes/tasks.js`](./routes/tasks.js) | Renders the task list and the create and edit pages. Preserves the current search and status view when users navigate between them. |
| [`routes/api.js`](./routes/api.js) | Provides JSON endpoints to list, read, create, update, and delete tasks under `/api/tasks`. Scopes each operation to the signed-in user's tasks. |

### MongoDB models

| File | Purpose |
| --- | --- |
| [`models/User.js`](./models/User.js) | Defines user records with a unique username, a password hash, and an authentication version used to invalidate older sessions after a password reset. |
| [`models/Task.js`](./models/Task.js) | Defines each task's owner, title, description, status, due date, and timestamps. Indexes tasks by owner and creation date for newest-first lists. |

### Browser assets

| File | Purpose |
| --- | --- |
| [`public/forms.js`](./public/forms.js) | Sends form submissions to the API and displays success or validation messages. Loads tasks and handles search, sorting, and task actions in the browser. |
| [`public/styles.css`](./public/styles.css) | Styles the page layout, forms, task list, and status indicators. Adapts the layout for small screens and makes keyboard focus visible. |

### EJS templates

| File | Purpose |
| --- | --- |
| [`views/header.ejs`](./views/header.ejs) | Opens the shared HTML layout, loads the CSS and JavaScript, and renders the site header and logout control. |
| [`views/footer.ejs`](./views/footer.ejs) | Closes the shared `<main>`, `<body>`, and `<html>` elements after each page's content. |
| [`views/login.ejs`](./views/login.ejs) | Renders the username and password form, with links to register or reset a password. |
| [`views/register.ejs`](./views/register.ejs) | Renders the account creation form and a link back to the login page. |
| [`views/forgot-password.ejs`](./views/forgot-password.ejs) | Renders the password reset form with fields for the username, new password, and confirmation. |
| [`views/tasks.ejs`](./views/tasks.ejs) | Renders search, sort, status filters, and the **Add task** link. Provides the row template that the browser fills with task data from the API. |
| [`views/task-form.ejs`](./views/task-form.ejs) | Renders the shared create and edit form for a task's title, description, and due date, with space for field errors. |
| [`views/error.ejs`](./views/error.ejs) | Displays the HTTP status and error message for page requests, with a link back to TaskFlow. |

### Project setup and documentation

| File | Purpose |
| --- | --- |
| [`package.json`](./package.json) | Defines `npm start` and requires Node.js 22.12 or newer. Lists the direct dependencies `bcryptjs`, `connect-mongo`, `dotenv`, `ejs`, `express`, `express-session`, `mongodb`, `mongoose`, `passport`, and `passport-local`. |
| [`package-lock.json`](./package-lock.json) | Records exact dependency versions so `npm ci` can reproduce the installation. |
| [`Dockerfile`](./Dockerfile) | Builds the app image with Node.js 24 and installs production dependencies. Runs `npm start` as the image's unprivileged `node` user. |
| [`compose.yaml`](./compose.yaml) | Builds and runs the local app container. Maps its port to localhost and passes the database, session, cookie, and proxy settings into the container. |
| [`.env.example`](./.env.example) | Provides a local configuration template with fields for the port, MongoDB connection, session secret, secure cookies, and proxy handling. |
| [`.dockerignore`](./.dockerignore) | Excludes local dependencies, environment files, Git metadata, and test output from the Docker build context. |
| [`.gitignore`](./.gitignore) | Keeps local dependencies, private environment files, submission archives, demo cookies, and test output out of Git. |
| [`README.md`](./README.md) | Introduces the project and group roles, explains the files and setup, and documents the web and API workflows. |

## Operation Guide

### Run locally with Docker Compose

1. Prepare a MongoDB Atlas connection string with `/taskflow` before its query options. Use a database user with read and write access to that database and add your machine's public IP address to the Atlas IP access list.
2. Create `.env` from the example if needed. Set `MONGODB_URI` to your connection string and `SESSION_SECRET` to the output of `openssl rand -hex 32`. Use `COOKIE_SECURE=false` and `TRUST_PROXY=false` for local HTTP. [Environment template](./.env.example)
3. Run `docker compose up --build` from the project directory. Open `http://localhost:3000` when using the default port.

### Cloud deployment on Google Cloud Run

TaskFlow runs as an Express container on Google Cloud Run. The same hosted HTTPS address serves the web pages and REST API. [Open the Cloud Run demo](https://comp-3810sef-group032.cloud.run)

- A push to the configured GitHub branch triggers Cloud Build to build the image from the root `Dockerfile` and deploy a new Cloud Run revision. [Cloud Run continuous deployment](https://docs.cloud.google.com/run/docs/continuous-deployment)
- Cloud Run handles HTTPS and forwards requests to Express on the port supplied through `PORT`. The cloud setup uses `TRUST_PROXY=true` so Express recognizes proxied HTTPS requests and `COOKIE_SECURE=true` so the session cookie travels over HTTPS. [Cloud Run container runtime](https://docs.cloud.google.com/run/docs/container-contract)
- Secret Manager supplies `MONGODB_URI` for the Atlas connection and `SESSION_SECRET` for signing session cookies. MongoDB Atlas stores accounts, tasks, and server-side sessions across container restarts and deployments. [Cloud Run secrets](https://docs.cloud.google.com/run/docs/configuring/services/secrets)

### Use the web pages

For the hosted demo, use `testtest` as both the username and password. For local use, open `/register`, choose a username and a password of at least eight characters, and click **Create account**.

1. **Log in.** Open `/login`, enter your username and password, and click **Log in** to open **Tasks**.
2. **Create a task.** Click **+ Add task**, enter a **Title**, optionally add a **Description** and **Due date**, and click **Save task**.
3. **Find tasks.** Use **Search** to match a title, description, or due date. Use **In progress** or **Completed** to filter by status, and **Sort** to switch between **Newest** and **Date**.
4. **Update a task.** Open its **⋯** menu, choose **Edit**, and click **Save task** after making changes. Use the check button beside a task to complete or reopen it.
5. **Delete a task.** Open its **⋯** menu, choose **Delete**, and confirm.
6. **Log out.** Click **Log out** to return to the login page.

### Use the REST API

Task requests require a login session cookie. Send `Content-Type: application/json` with `POST` and `PUT` requests. Send an empty JSON object (`{}`) when logging out.

| HTTP method | URI | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register an account |
| `POST` | `/api/auth/login` | Log in and establish a session |
| `POST` | `/api/auth/reset-password` | Reset a password |
| `POST` | `/api/auth/logout` | Log out |
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | List tasks with optional `title` and `status` filters |
| `GET` | `/api/tasks/:id` | Get a task by ID |
| `PUT` | `/api/tasks/:id` | Update a task |
| `DELETE` | `/api/tasks/:id` | Delete a task |

### cURL Demo

Log in once before the demo. The `-c cookies.txt` option saves the session cookie.

```bat
curl -c cookies.txt --json "{\"username\":\"testtest\",\"password\":\"testtest\"}" "https://comp-3810sef-group032.cloud.run/api/auth/login"
```

A successful login prints `{"message":"Signed in."}`. Run the remaining commands from the same folder so `-b cookies.txt` can read the saved cookie.

**Create.** Copy the `_id` from the response.

```bat
curl -b cookies.txt --json "{\"title\":\"Demo task\"}" "https://comp-3810sef-group032.cloud.run/api/tasks"
```

**Read.** List your tasks.

```bat
curl -X GET -b cookies.txt https://comp-3810sef-group032.cloud.run/api/tasks
```

**Update.** Replace `TASK_ID` with the `_id` from the create response.

```bat
curl -X PUT -b cookies.txt --json "{\"status\":\"Completed\"}" "https://comp-3810sef-group032.cloud.run/api/tasks/TASK_ID"
```

**Delete.** Replace `TASK_ID` with the same `_id`.

```bat
curl -X DELETE -b cookies.txt https://comp-3810sef-group032.cloud.run/api/tasks/TASK_ID
```
