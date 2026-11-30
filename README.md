# TaskFlow Personal Task Manager

## Project Info

TaskFlow is a personal task manager for the COMP 3810SEF Fall 2026 group project. Users log in to create, search, edit, and delete private tasks. The web interface and REST API provide access to the same tasks.

## Group Info

**Group number** `G032`

| Member | Name | Student ID (SID) | Responsibilities |
| --- | --- | --- | --- |
| 1 | Won King Wing | 14393987 | Login, logout, sessions, and access control |
| 2 | TBD | TBD | Registration and password reset |
| 3 | Cheung Wang Yan | 14302664 | Task list, search, filters, and completing or reopening tasks |
| 4 | TBD | TBD | Creating, editing, and deleting tasks, plus validation and the cURL demo |
| 5 | CHAN Ka Leong | 13172609 | Site-wide CSS and responsive styling |
| 6 | GAN Zhuoming | 14281639 | Google Cloud Run deployment |

## Project File Overview

| File or directory | Purpose |
| --- | --- |
| [`server.js`](./server.js) | Starts Express, connects to MongoDB, and configures sessions, EJS, and routes. |
| [`package.json`](./package.json) | Defines `npm start` and lists the direct dependencies `bcryptjs`, `connect-mongo`, `dotenv`, `ejs`, `express`, `express-session`, `mongodb`, `mongoose`, `passport`, and `passport-local`. |
| [`package-lock.json`](./package-lock.json) | Pins the dependency versions installed by `npm ci`. |
| [`public/`](./public/) | `forms.js` calls the API, handles form submissions, and updates the task list. `styles.css` styles the pages and controls. |
| [`views/`](./views/) | EJS templates for login, registration, password reset, the task list, the shared create and edit form, and errors. Includes a shared header and footer. |
| [`models/`](./models/) | `User.js` defines accounts and `Task.js` defines tasks and their owners. |
| [`routes/`](./routes/) | `auth.js` handles accounts and sessions, `tasks.js` serves task pages, and `api.js` handles task CRUD requests. |
| [`task-input.js`](./task-input.js) | Validates task fields and search filters. |
| [`Dockerfile`](./Dockerfile) and [`compose.yaml`](./compose.yaml) | Build and run the app in a container. |

## Operation Guide

### Run locally with Docker Compose

1. Prepare a MongoDB Atlas connection string with `/taskflow` before its query options. Use a database user with read and write access to that database and add your machine's public IP address to the Atlas IP access list.
2. Create `.env` from the example if needed. Set `MONGODB_URI` to your connection string and `SESSION_SECRET` to the output of `openssl rand -hex 32`. Use `COOKIE_SECURE=false` and `TRUST_PROXY=false` for local HTTP. [Environment template](./.env.example)
3. Run `docker compose up --build` from the project directory. Open `http://localhost:3000` when using the default port.

### Use the web pages

For the hosted demo, use `testtest` as both the username and password. For local use, open `/register`, choose a username and a password of at least eight characters, and click **Create account**. [Open the Cloud Run demo](https://comp-3810sef-group032.cloud.run)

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

#### Windows cmd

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
