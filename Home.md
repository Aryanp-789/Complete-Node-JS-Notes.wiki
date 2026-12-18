# Complete Backend Development Handbook
## Node.js + Express.js + MongoDB + Mongoose
### Beginner to Advanced | Theory, Diagrams, Examples, Projects and Interview Preparation

**Purpose:** A detailed learning and revision handbook for MERN-stack backend development.  
**Approach:** Understand the concept first, then study how it works, see a diagram, read an example, and practise it.  
**Audience:** Beginner to job-ready junior backend developer.

> This handbook is designed to explain concepts, not just list code snippets. Examples use modern JavaScript and ES modules. Library APIs and defaults can change, so check official documentation for the version you install.

---

# How to Study This Handbook

For every topic, follow this order:

1. Read the definition.
2. Understand the detailed theory and why the concept exists.
3. Trace the diagram or request flow.
4. Run the example yourself.
5. Change the example and observe the result.
6. Answer the interview questions without looking.
7. Build the related feature in a project.

**Important:** Do not just copy code. Type it, run it, break it intentionally, debug it and explain it in your own words.

---

# Table of Contents

1. Backend and Web Fundamentals
2. Node.js Introduction
3. Node.js Architecture and Internals
4. JavaScript Concepts Required for Node.js
5. Modules and Project Structure
6. NPM, package.json and Dependency Management
7. Node.js Core Modules
8. File System and File Handling
9. Asynchronous Programming
10. Event Loop, Events and Timers
11. Buffers and Streams
12. HTTP and Web Server Fundamentals
13. Express.js Introduction and Setup
14. Express Routing and Request/Response
15. Middleware in Express
16. REST API Design and CRUD
17. MongoDB Fundamentals
18. MongoDB CRUD and Query Operators
19. Mongoose: Schema, Model and Validation
20. MongoDB Relationships, Populate and Aggregation
21. Authentication and Authorization
22. Security for Node.js APIs
23. Error Handling, Logging and Configuration
24. Testing and Debugging
25. Deployment and Production
26. Advanced Node.js and Backend Concepts
27. Complete Backend Project Architecture
28. Practical Projects
29. Interview Questions and Answers
30. Final Revision Checklist
31. Official Documentation

---

# 1. Backend and Web Fundamentals

## 1.1 What is frontend development?

**Definition:** The part of an application users see and interact with.

Frontend includes pages, buttons, forms, navigation, layouts and user interactions. Common technologies are HTML, CSS and JavaScript. React is a frontend library.

## 1.2 What is backend development?

**Definition:** The server-side part that handles application logic and data.

The backend receives requests, validates information, checks permissions, communicates with databases or external services, and sends responses.

### Example: Login process

A user enters an email and password in a React application. The frontend sends those details to a backend API. The backend checks the user record and verifies the password. If valid, it creates a session or token and sends a response.

## 1.3 What is a client-server architecture?

**Definition:** A system where a client requests services from a server.

```text
+-------------+       HTTP Request       +-------------+
|   Client    | ------------------------> |   Server    |
| React / Web |                            | Node.js API |
|             | <------------------------ |             |
+-------------+       HTTP Response      +-------------+
                                               |
                                               | Database query
                                               v
                                         +-----------+
                                         | Database  |
                                         | MongoDB   |
                                         +-----------+
```

- Client: sends requests and displays responses.
- Server: processes requests and applies business rules.
- Database: stores persistent application data.

## 1.4 What is an API?

**Definition:** A defined way for software systems to communicate.

An API specifies what requests a system accepts and what responses it returns. A frontend can call backend APIs to read or modify application data.

## 1.5 What is an endpoint?

**Definition:** A specific API URL that handles a request.

Example: `GET /api/users` is an endpoint used to retrieve users.

## 1.6 What is HTTP?

**Definition:** Protocol used for web communication.

HTTP defines how clients and servers exchange requests and responses. HTTPS is HTTP protected by TLS encryption.

## 1.7 Request-response cycle

```text
Client
  |
  | 1. Request: method + URL + headers + body
  v
Backend Server
  |
  | 2. Route matches request
  v
Middleware
  |
  | 3. Validate / authenticate / process
  v
Controller / Business Logic
  |
  | 4. Read or write data
  v
Database
  |
  | 5. Return result
  v
Backend Server
  |
  | 6. HTTP response: status + headers + body
  v
Client
```

## 1.8 HTTP methods

| Method | Purpose | Example |
|---|---|---|
| GET | Read a resource | Get all products |
| POST | Create or submit | Register a user |
| PUT | Replace a resource | Replace profile data |
| PATCH | Partially update | Change username |
| DELETE | Remove a resource | Delete a product |

## 1.9 HTTP status codes

| Status | Meaning | Typical use |
|---|---|---|
| 200 | OK | Successful request |
| 201 | Created | Resource created |
| 204 | No Content | Successful response without body |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Authenticated but not permitted |
| 404 | Not Found | Resource or route missing |
| 409 | Conflict | Duplicate or conflicting state |
| 422 | Unprocessable Content | Valid syntax, invalid meaning |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 503 | Service Unavailable | Service temporarily unavailable |

## 1.10 JSON

**Definition:** Text format for exchanging structured data.

Example:

```json
{
  "name": "Aryan",
  "role": "Developer",
  "skills": ["JavaScript", "Node.js", "React"]
}
```

JSON supports objects, arrays, strings, numbers, booleans and null. It does not support functions or `undefined`.

## 1.11 What is a database?

**Definition:** Organized system for storing and retrieving data.

A database allows an application to keep data after the server restarts. Examples include MongoDB, PostgreSQL and MySQL.

## 1.12 SQL vs NoSQL

| SQL databases | NoSQL databases |
|---|---|
| Commonly relational | Several data models |
| Tables and rows | Documents, key-value, graph, etc. |
| Often use SQL | Query methods depend on database |
| Examples: PostgreSQL, MySQL | Example: MongoDB |

**Quick revision**
- Frontend handles user interaction.
- Backend handles server-side logic.
- API allows systems to communicate.
- HTTP defines request-response communication.
- Database stores persistent data.

---

# 2. Node.js Introduction

## 2.1 What is Node.js?

**Definition:** A JavaScript runtime built on Google's V8 engine.

Node.js allows JavaScript to run outside a web browser. Developers use it to create web servers, REST APIs, command-line applications, automation tools and real-time services.

### Why was Node.js useful?

Before Node.js became popular, JavaScript mainly ran in browsers. Node.js made it possible to use JavaScript for server-side development too.

## 2.2 Is Node.js a programming language?

No. JavaScript is the programming language. Node.js is the runtime environment that executes JavaScript outside the browser.

## 2.3 Main features of Node.js

### Asynchronous
Node.js can start an I/O operation and continue other work while waiting for its result.

### Event-driven
Applications can react to events such as requests, completed operations and custom events.

### Non-blocking I/O
Asynchronous I/O allows the JavaScript thread to avoid waiting synchronously for many operations.

### Cross-platform
Node.js runs on operating systems such as Windows, macOS and Linux.

### NPM ecosystem
Developers can install reusable libraries and tools through NPM.

## 2.4 Where is Node.js used?

- REST API development
- Backend services for React applications
- Chat and notification systems
- Streaming services
- Command-line tools
- Automation scripts
- Microservices
- Real-time collaboration applications

## 2.5 When should Node.js not be used alone?

CPU-heavy work such as complex image processing, large scientific calculations or intensive video encoding can block the event loop if performed synchronously. Use worker threads, queues, native tools or separate compute services.

## 2.6 Install Node.js

Download an LTS version from the official website: https://nodejs.org/

Check installation:

```bash
node -v
npm -v
```

The first command prints the Node.js version; the second prints the NPM version.

## 2.7 Run the first Node.js program

Create `app.js`:

```js
console.log("Hello from Node.js");
```

Run:

```bash
node app.js
```

## 2.8 REPL

**Definition:** Interactive environment for executing JavaScript.

REPL stands for Read-Eval-Print Loop. Start it by typing `node` in the terminal. You can test expressions without creating a file.

## 2.9 Node.js vs browser JavaScript

| Node.js | Browser JavaScript |
|---|---|
| Runs outside browser | Runs inside browser |
| Has Node core modules | Has browser APIs |
| Can create HTTP servers | Can access DOM |
| Uses `process` | Commonly uses `window` |
| Used for backend and tools | Used for browser interactions |

**Interview answer:** Node.js is an open-source, cross-platform JavaScript runtime based on V8. It is commonly used to build scalable network applications using an event-driven, non-blocking I/O model.

---

# 3. Node.js Architecture and Internals

## 3.1 What is V8?

**Definition:** Google's engine for executing JavaScript.

V8 parses JavaScript, compiles it and executes the resulting machine code. Node.js embeds V8 so JavaScript can run outside a browser.

## 3.2 What is libuv?

**Definition:** Library that supports Node.js asynchronous I/O.

libuv provides the event loop and a worker pool for selected operations. It helps Node.js work with operating-system I/O and background tasks.

## 3.3 What is the event-driven architecture?

**Definition:** Architecture where program behavior responds to events.

For example, a server receives an HTTP request. A callback handles it. When an asynchronous database operation completes, its result is made available to the application.

## 3.4 What is non-blocking I/O?

**Definition:** I/O that does not synchronously stop JavaScript execution while waiting.

Example: when Node.js starts reading a file asynchronously, it can continue running other JavaScript. When the read completes, a callback or Promise continuation handles the result.

## 3.5 Is Node.js single-threaded?

The main JavaScript execution in a Node.js isolate generally runs on one event-loop thread. However, Node.js is not limited to one thread for all work. The operating system, libuv worker pool and worker threads can perform work elsewhere.

## 3.6 What is the libuv thread pool?

Some operations use a background worker pool, including selected file-system, DNS and cryptographic operations. The exact behavior depends on the API and operating system.

Do not say that every asynchronous operation uses the thread pool. Network I/O commonly relies on operating-system facilities instead.

## 3.7 Node.js architecture diagram

```text
                 Node.js Application
                         |
                         v
                JavaScript Call Stack
                         |
                         v
                   Node.js Bindings
                         |
                         v
                       libuv
                 /       |       \
                /        |        \
          Event Loop   Worker   OS Async I/O
                       Pool
                \        |        /
                 \       |       /
                  Completed Work
                         |
                         v
                Callback / Promise
                         |
                         v
                JavaScript Call Stack
```

This is a simplified learning diagram. Actual execution depends on the API and operating system.

## 3.8 Blocking vs non-blocking code

```js
import fs from "node:fs";

// Synchronous: blocks until the file read finishes.
const data = fs.readFileSync("notes.txt", "utf8");
console.log(data);

// Asynchronous: other JavaScript can run while I/O is pending.
fs.readFile("notes.txt", "utf8", (error, result) => {
  if (error) return console.error(error);
  console.log(result);
});

console.log("This may print before the async read completes");
```

## 3.9 Concurrency vs parallelism

- Concurrency: several tasks make progress during overlapping time periods.
- Parallelism: tasks execute at the same time on separate processing resources.

## 3.10 Why is Node.js good for I/O-heavy applications?

A server often waits for database queries, file reads or network responses. Non-blocking I/O lets the JavaScript thread handle other work during these waits. This can support many concurrent connections efficiently.

## 3.11 Why can CPU-heavy code be a problem?

A long synchronous calculation prevents the event loop from processing other callbacks. Requests may become slow even if the server has available network capacity.

**Interview answer:** Node.js uses V8 to execute JavaScript and libuv to support its event loop and asynchronous I/O. Its event-driven, non-blocking model is useful for I/O-heavy applications, but CPU-heavy synchronous work can block the event loop.

---

# 4. JavaScript Concepts Required for Node.js

## 4.1 Variables: let, const and var

- `const`: binding cannot be reassigned.
- `let`: block-scoped variable that can be reassigned.
- `var`: function-scoped and has older hoisting behavior.

Prefer `const` by default and `let` when reassignment is needed.

## 4.2 Functions

A function is a reusable block of code.

```js
function add(a, b) {
  return a + b;
}

const multiply = (a, b) => a * b;
```

## 4.3 Objects and arrays

Objects store named properties. Arrays store ordered collections.

```js
const user = { name: "Aryan", role: "Developer" };
const skills = ["JavaScript", "Node.js", "MongoDB"];
```

## 4.4 Destructuring

**Definition:** Extracting values from arrays or objects.

```js
const { name, role } = user;
const [firstSkill, secondSkill] = skills;
```

## 4.5 Spread operator

**Definition:** Expands iterable values or object properties.

```js
const updatedUser = { ...user, role: "Backend Developer" };
const allSkills = [...skills, "Express"];
```

## 4.6 Rest parameters

**Definition:** Collects remaining arguments into an array.

```js
function total(...numbers) {
  return numbers.reduce((sum, number) => sum + number, 0);
}
```

## 4.7 Array methods

- `map()`: creates a transformed array.
- `filter()`: keeps matching items.
- `find()`: returns the first matching item.
- `reduce()`: combines values into one result.
- `some()`: checks whether any item matches.
- `every()`: checks whether all items match.

## 4.8 Callback functions

A callback is a function passed to another function to be called later or during an operation.

## 4.9 Scope

**Definition:** Where a variable can be accessed.

Common scopes include global, function and block scope.

## 4.10 Closure

**Definition:** Function retaining access to its outer lexical scope.

Closures are useful for private state, callbacks and function factories.

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

## 4.11 `this`

`this` depends on how a function is called. In an object method, it often refers to the object before the dot. Arrow functions do not create their own `this`; they capture it from the surrounding scope.

## 4.12 Error handling

JavaScript errors can be thrown and caught using `try/catch`. Promise rejections should also be handled.

```js
try {
  JSON.parse("{invalid}");
} catch (error) {
  console.error(error.message);
}
```

**Quick revision:** Strong JavaScript fundamentals make Node.js, Express middleware and asynchronous code easier to understand.

---

# 5. Modules and Project Structure

## 5.1 What is a module?

**Definition:** Reusable, independent unit of code.

Modules divide an application into smaller files. This improves organization, testing and reuse.

## 5.2 CommonJS

CommonJS uses `require()` to import and `module.exports` to export.

```js
// calculator.cjs
function add(a, b) {
  return a + b;
}

module.exports = { add };
```

```js
// app.cjs
const { add } = require("./calculator.cjs");
console.log(add(10, 20));
```

## 5.3 ES Modules

ES Modules use `import` and `export`.

```js
// calculator.js
export function add(a, b) {
  return a + b;
}
```

```js
// app.js
import { add } from "./calculator.js";
console.log(add(10, 20));
```

Set `"type": "module"` in `package.json`, or use `.mjs` files.

## 5.4 Named and default exports

```js
export const appName = "Task API";

export default function greet(name) {
  return `Hello ${name}`;
}
```

```js
import greet, { appName } from "./module.js";
```

## 5.5 CommonJS vs ES Modules

| CommonJS | ES Modules |
|---|---|
| `require()` | `import` |
| `module.exports` | `export` |
| Common in older Node apps | Standard JavaScript module system |
| Loads through CommonJS rules | Static module structure |

## 5.6 What is a project structure?

**Definition:** Organized arrangement of application files.

A clean structure separates configuration, routes, controllers, models, middleware and services.

```text
backend/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
├── tests/
├── .env
├── .gitignore
└── package.json
```

### Purpose of folders

| Folder | Responsibility |
|---|---|
| config | Database and app configuration |
| controllers | Handle request and response |
| middleware | Shared request-processing functions |
| models | Database schemas and models |
| routes | Endpoint definitions |
| services | Business logic |
| utils | Reusable helper functions |
| tests | Automated tests |

## 5.7 Separation of concerns

**Definition:** Each module has a focused responsibility.

For example, a route defines the endpoint, a controller handles HTTP details, a service contains business rules, and a model communicates with the database.

**Quick revision:** CommonJS uses `require`; ESM uses `import`; a modular structure makes code easier to maintain.

---

# 6. NPM, package.json and Dependency Management

## 6.1 What is NPM?

**Definition:** Package manager and registry for JavaScript packages.

NPM installs packages, manages versions, runs scripts and helps developers share reusable code.

## 6.2 Initialize a project

```bash
npm init
npm init -y
```

This creates `package.json`.

## 6.3 Install dependencies

```bash
npm install express
npm install mongoose
npm install dotenv
```

## 6.4 Development dependencies

```bash
npm install --save-dev nodemon
```

Development dependencies are primarily tools used during development, testing or building.

## 6.5 package.json

**Definition:** Project metadata and dependency manifest.

```json
{
  "name": "backend-api",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

Versions are examples; install compatible current versions rather than assuming these are latest.

## 6.6 package-lock.json

**Definition:** File recording resolved dependency versions.

It helps reproduce dependency installation across machines and CI environments. Commit it for applications.

## 6.7 Semantic versioning

Format: `MAJOR.MINOR.PATCH`

- Major: may include breaking changes.
- Minor: backward-compatible features.
- Patch: backward-compatible fixes.

## 6.8 Useful NPM commands

```bash
npm install
npm ci
npm update
npm uninstall package-name
npm list
npm audit
npm run dev
```

## 6.9 What is npx?

**Definition:** Tool for running package commands.

It can run a package command without requiring a global installation.

## 6.10 What is nodemon?

**Definition:** Development utility that restarts Node after file changes.

Nodemon is for development. Production deployment should use the platform's process management or an appropriate production process manager.

**Quick revision:** `package.json` describes the project; lock file records resolved dependencies; `npm ci` is useful for clean CI installs.

---

# 7. Node.js Core Modules

Core modules are provided by Node.js and do not need separate NPM installation.

## 7.1 Path module

**Definition:** Utilities for working with file-system paths.

```js
import path from "node:path";

console.log(path.join("public", "images", "logo.png"));
console.log(path.resolve("src", "app.js"));
console.log(path.basename("/app/data/file.txt"));
console.log(path.dirname("/app/data/file.txt"));
console.log(path.extname("photo.jpg"));
```

- `join()`: joins path parts.
- `resolve()`: creates an absolute path.
- `basename()`: returns final path segment.
- `dirname()`: returns directory portion.
- `extname()`: returns extension.

## 7.2 OS module

**Definition:** Provides operating-system information.

```js
import os from "node:os";

console.log(os.platform());
console.log(os.arch());
console.log(os.cpus().length);
console.log(os.totalmem());
console.log(os.freemem());
```

## 7.3 URL module

**Definition:** Parses and constructs URLs.

```js
const url = new URL("https://example.com/products?id=20");

console.log(url.hostname);
console.log(url.pathname);
console.log(url.searchParams.get("id"));
```

## 7.4 Process object

**Definition:** Information and control for the current process.

```js
console.log(process.version);
console.log(process.platform);
console.log(process.cwd());
console.log(process.env.NODE_ENV);
```

## 7.5 Environment variables

Environment variables hold configuration that can differ between development, testing and production.

```js
const port = process.env.PORT || 3000;
```

Use `.env` locally with `dotenv`, and keep secrets out of Git.

## 7.6 Crypto module

**Definition:** Built-in cryptographic functionality.

Node's `crypto` module supports hashing, random values, keys and cryptographic operations. For password storage, use a password-hashing algorithm designed for passwords, such as Argon2id or bcrypt, rather than a fast general-purpose hash.

## 7.7 Events module

Provides `EventEmitter`, which lets code register listeners and emit custom events.

**Quick revision:** Learn `path`, `os`, `url`, `process`, `crypto` and `events` because they are commonly used in backend applications.

---

# 8. File System and File Handling

## 8.1 What is the File System module?

**Definition:** Node.js APIs for reading and changing files.

The `node:fs` module supports reading, writing, updating, deleting and watching files and directories.

## 8.2 Synchronous and asynchronous file operations

Synchronous operations block JavaScript until they finish. Asynchronous operations allow the program to continue while I/O is pending.

For servers, asynchronous methods are usually preferred in request-handling paths.

## 8.3 Read a file

```js
import { readFile } from "node:fs/promises";

const data = await readFile("notes.txt", "utf8");
console.log(data);
```

## 8.4 Write a file

```js
import { writeFile } from "node:fs/promises";

await writeFile("notes.txt", "Learning Node.js");
```

By default, `writeFile` replaces existing content.

## 8.5 Append content

```js
import { appendFile } from "node:fs/promises";

await appendFile("notes.txt", "\nNew chapter");
```

## 8.6 Delete a file

```js
import { unlink } from "node:fs/promises";

await unlink("notes.txt");
```

## 8.7 Create and read directories

```js
import { mkdir, readdir } from "node:fs/promises";

await mkdir("uploads", { recursive: true });
const files = await readdir("uploads");
console.log(files);
```

## 8.8 File information

```js
import { stat } from "node:fs/promises";

const details = await stat("notes.txt");
console.log(details.size);
console.log(details.isFile());
```

## 8.9 File uploads in backend applications

A server may receive an image or document from a client. A typical upload flow is:

```text
Client selects file
       |
       v
HTTP multipart request
       |
       v
Upload middleware
       |
       v
Validate size, type and permissions
       |
       v
Store file (disk or object storage)
       |
       v
Save file reference in database
       |
       v
Return response
```

Never trust a filename or MIME type supplied by the client without validation. Limit file size and restrict allowed file types.

## 8.10 Path traversal

**Definition:** Accessing files outside an intended directory.

For example, untrusted path input containing `../` may attempt to escape an upload folder. Resolve paths against a trusted base directory and verify the final path remains inside that directory.

**Quick revision:** Use asynchronous file operations; validate uploaded files; protect against path traversal.

---

# 9. Asynchronous Programming

## 9.1 What is synchronous execution?

**Definition:** Code runs in sequence and waits for each statement to finish.

A synchronous operation can block later JavaScript execution until it completes.

## 9.2 What is asynchronous execution?

**Definition:** Work can finish later while other code continues.

This is important for file access, network calls and database operations.

## 9.3 Callback

**Definition:** Function passed to another function for later execution.

```js
import { readFile } from "node:fs";

readFile("notes.txt", "utf8", (error, data) => {
  if (error) return console.error(error);
  console.log(data);
});
```

## 9.4 Error-first callback pattern

Many Node.js callback APIs use `(error, result)`. If an error exists, handle it first. Otherwise process the result.

## 9.5 Callback hell

**Definition:** Deeply nested callbacks that are hard to read.

It can make error handling and program flow difficult to follow. Promises and async/await help flatten asynchronous code.

## 9.6 Promise

**Definition:** Object representing an eventual asynchronous result.

Promise states:
- Pending
- Fulfilled
- Rejected

```js
const promise = new Promise((resolve, reject) => {
  const success = true;
  if (success) resolve("Completed");
  else reject(new Error("Something failed"));
});

promise
  .then(result => console.log(result))
  .catch(error => console.error(error));
```

## 9.7 Promise chaining

A `.then()` callback can return a value or another Promise. The next `.then()` receives the resolved value. Errors can be handled with `.catch()`.

## 9.8 async/await

**Definition:** Syntax for writing Promise-based code clearly.

```js
async function loadUser() {
  try {
    const user = await getUserFromDatabase();
    return user;
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

An `async` function always returns a Promise.

## 9.9 Promise.all

Waits for all Promises to fulfill. It rejects when one input rejects.

```js
const [users, products] = await Promise.all([
  getUsers(),
  getProducts()
]);
```

Use it when tasks are independent and all results are required.

## 9.10 Promise.allSettled

Waits until all input Promises settle and returns each outcome. Useful when one failed task should not hide the other results.

## 9.11 Promise.race

Settles with the first input Promise that settles, whether fulfilled or rejected.

## 9.12 Promise.any

Fulfills with the first fulfilled Promise. It rejects with an AggregateError if every input rejects.

## 9.13 Sequential vs parallel operations

```js
// Sequential: second operation waits for the first.
const user = await getUser();
const orders = await getOrders();

// Parallel: independent operations run together.
const [user2, orders2] = await Promise.all([
  getUser(),
  getOrders()
]);
```

Do not run operations in parallel when the second depends on the first result.

## 9.14 Common async mistakes
- Forgetting `await`.
- Not returning a Promise from a helper.
- Ignoring rejected Promises.
- Running dependent tasks in parallel.
- Using `forEach` when awaiting each async operation is required.
- Creating unhandled rejections.

**Quick revision:** Callback is a passed function; Promise represents a future result; async/await is Promise syntax; use Promise combinators according to the task.

---

# 10. Event Loop, Events and Timers

## 10.1 What is the event loop?

**Definition:** Mechanism coordinating callbacks and asynchronous operations.

The event loop lets Node.js process timers, I/O callbacks and other scheduled work while JavaScript executes.

## 10.2 Call stack

**Definition:** Structure tracking currently executing function calls.

When a function is called, it is added to the call stack. When it returns, it is removed.

## 10.3 Event loop diagram

```text
          JavaScript Code
                 |
                 v
             Call Stack
                 |
          Start async work
                 |
                 v
        Operating System / libuv
                 |
          Operation completes
                 |
                 v
       Event Loop scheduling
                 |
                 v
       Callback / Promise work
                 |
                 v
             Call Stack
```

This is a simplified conceptual diagram, not a complete representation of every queue and phase.

## 10.4 Event loop phases

At a high level, Node.js event-loop phases include:
1. Timers
2. Pending callbacks
3. Idle/prepare (internal)
4. Poll
5. Check
6. Close callbacks

The details and timing can vary with Node.js versions and execution context.

## 10.5 Microtasks

Promise reaction callbacks are processed through the microtask mechanism. Node.js also has the `process.nextTick` queue, which has special scheduling priority.

## 10.6 process.nextTick

Schedules a callback to run after the current operation, before the event loop continues to its next phase. Recursive or excessive use can starve I/O.

## 10.7 setTimeout

Schedules a callback to run after a minimum delay. It is not an exact real-time guarantee.

## 10.8 setInterval

Schedules a callback repeatedly at a specified interval. Clear it when it is no longer needed.

## 10.9 setImmediate

Schedules a callback in the event loop's check phase.

## 10.10 EventEmitter

**Definition:** Built-in pattern for emitting and listening to events.

```js
import { EventEmitter } from "node:events";

const events = new EventEmitter();

events.on("orderPlaced", order => {
  console.log("Order:", order.id);
});

events.emit("orderPlaced", { id: 101 });
```

Methods:
- `on()`: register listener.
- `once()`: register one-time listener.
- `emit()`: emit event.
- `off()`: remove listener.

## 10.11 Where are events used?

Examples include order notifications, logging, file operations and internal application events.

**Quick revision:** Event loop coordinates asynchronous callbacks; `nextTick`, Promise microtasks and timers have different scheduling behavior; EventEmitter handles custom events.

---

# 11. Buffers and Streams

## 11.1 What is a Buffer?

**Definition:** Fixed-length container for raw bytes.

Buffers are useful for binary data such as images, files, audio and network packets.

```js
const buffer = Buffer.from("Hello");
console.log(buffer);
console.log(buffer.toString("utf8"));
```

## 11.2 Buffer allocation

```js
const safeBuffer = Buffer.alloc(10);
const data = Buffer.from("Node");
```

`Buffer.alloc()` initializes memory. `Buffer.allocUnsafe()` may expose old memory contents until overwritten, so use it only when you understand the implications.

## 11.3 What is a Stream?

**Definition:** Interface for processing data in chunks.

Instead of loading an entire large file into memory, a stream can process it piece by piece.

## 11.4 Four stream types

| Type | Purpose |
|---|---|
| Readable | Data can be read |
| Writable | Data can be written |
| Duplex | Readable and writable |
| Transform | Changes data while passing it through |

## 11.5 Readable stream

```js
import { createReadStream } from "node:fs";

const stream = createReadStream("large.txt", "utf8");

stream.on("data", chunk => console.log(chunk));
stream.on("end", () => console.log("Completed"));
stream.on("error", console.error);
```

## 11.6 Writable stream

```js
import { createWriteStream } from "node:fs";

const output = createWriteStream("output.txt");
output.write("Hello ");
output.write("Node.js");
output.end();
```

## 11.7 Pipe and pipeline

`pipe()` connects a readable stream to a writable stream. `pipeline()` is often preferred for composed streams because it provides better error handling.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("input.txt"),
  createWriteStream("copy.txt")
);
```

## 11.8 Backpressure

**Definition:** Flow control when a consumer is slower than a producer.

Backpressure prevents a fast producer from overwhelming a slow consumer and helps control memory use.

**Quick revision:** Buffers represent bytes; streams process chunks; backpressure controls data flow.

---

# 12. HTTP and Web Server Fundamentals

## 12.1 What is HTTP?

HTTP is a request-response protocol used by clients and servers.

## 12.2 HTTP request parts

A request can contain:
- Method
- URL/path
- Headers
- Optional body

## 12.3 HTTP response parts

A response contains:
- Status code
- Headers
- Optional body

## 12.4 Create a server using Node's HTTP module

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "Hello from Node.js" }));
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

## 12.5 Request object

Important properties include:
- `req.method`
- `req.url`
- `req.headers`

## 12.6 Response object

Important methods include:
- `res.writeHead()`
- `res.setHeader()`
- `res.write()`
- `res.end()`

## 12.7 What is a web server?

**Definition:** Software that receives and responds to HTTP requests.

Node's HTTP module can create a server directly. Express builds on Node's HTTP capabilities and provides easier routing and middleware.

**Quick revision:** HTTP carries requests and responses; Express simplifies building HTTP applications.

---

# 13. Express.js Introduction and Setup

## 13.1 What is Express.js?

**Definition:** Minimal web framework for Node.js.

Express provides routing, middleware support and convenient request/response methods. It is widely used to build REST APIs.

## 13.2 Why use Express?

Without a framework, developers must manually handle URL parsing, route matching, request bodies and response logic. Express provides a simpler structure for these common tasks.

## 13.3 Install Express

```bash
mkdir backend
cd backend
npm init -y
npm install express
npm install --save-dev nodemon
```

Set `"type": "module"` in `package.json` if using ES module syntax.

## 13.4 First Express server

```js
import express from "express";

const app = express();
const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.send("Welcome to Express");
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## 13.5 JSON body parser

```js
app.use(express.json());
```

This middleware parses incoming JSON request bodies and makes the parsed data available as `req.body`. Register it before routes that need it.

## 13.6 URL-encoded body parser

```js
app.use(express.urlencoded({ extended: true }));
```

This parses URL-encoded form bodies.

## 13.7 Send responses

```js
res.send("Hello");
res.json({ message: "Success" });
res.status(201).json({ message: "Created" });
res.status(204).end();
```

## 13.8 Nodemon

Nodemon watches files and restarts the development server when changes occur.

```json
{
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js"
  }
}
```

Run:

```bash
npm run dev
```

## 13.9 Express application flow

```text
Client Request
     |
     v
Express Application
     |
     v
Global Middleware
     |
     v
Route Matching
     |
     v
Route Middleware
     |
     v
Controller
     |
     v
Service / Model
     |
     v
Database
     |
     v
Response to Client
```

**Quick revision:** Express is a Node web framework; `express.json()` parses JSON; `app.listen()` starts the HTTP server.

---

# 14. Express Routing and Request/Response

## 14.1 What is routing?

**Definition:** Mapping a request method and path to handler logic.

```js
app.get("/users", (req, res) => {
  res.json({ message: "All users" });
});

app.post("/users", (req, res) => {
  res.status(201).json(req.body);
});
```

## 14.2 Route parameters

Route parameters identify a resource in the path.

```js
app.get("/users/:id", (req, res) => {
  res.json({ userId: req.params.id });
});
```

For `/users/25`, `req.params.id` is `"25"`.

## 14.3 Query parameters

Query parameters filter or control a request.

For `/products?category=books&page=2`:

```js
app.get("/products", (req, res) => {
  res.json({
    category: req.query.category,
    page: req.query.page
  });
});
```

## 14.4 Request body

The request body contains data sent by the client, often with POST, PUT or PATCH. Parse it with appropriate middleware and validate it before use.

## 14.5 Route parameters vs query parameters vs body

| Source | Example | Typical purpose |
|---|---|---|
| Params | `/users/25` | Identify a resource |
| Query | `?page=2` | Filter, sort, paginate |
| Body | `{ "name": "A" }` | Submit resource data |

## 14.6 Express Router

**Definition:** Separate route group for modular APIs.

`routes/userRoutes.js`:

```js
import { Router } from "express";

const router = Router();

router.get("/", (req, res) => {
  res.json({ message: "All users" });
});

router.get("/:id", (req, res) => {
  res.json({ id: req.params.id });
});

export default router;
```

In `app.js`:

```js
import userRoutes from "./routes/userRoutes.js";

app.use("/api/users", userRoutes);
```

## 14.7 Route organization

Separate routes by resource: users, products, orders, authentication and so on. Keep route files focused on mapping paths to middleware and controllers.

**Quick revision:** Params identify resources; query strings filter or paginate; body carries submitted data; Router organizes endpoint groups.

---

# 15. Middleware in Express

## 15.1 What is middleware?

**Definition:** Function that runs during the request-response cycle.

Middleware can execute code, inspect or modify the request, modify the response, end the response, or pass control to the next middleware.

## 15.2 Middleware flow

```text
Request
   |
   v
Middleware 1 (logging)
   |
   v
Middleware 2 (JSON parsing)
   |
   v
Middleware 3 (authentication)
   |
   v
Route Handler
   |
   v
Response
```

If middleware neither sends a response nor calls `next()`, the request may remain pending.

## 15.3 Basic custom middleware

```js
function logger(req, res, next) {
  console.log(req.method, req.originalUrl);
  next();
}

app.use(logger);
```

## 15.4 Middleware types

### Application-level middleware
Registered on the Express app with `app.use()` or HTTP method functions.

### Router-level middleware
Registered on an Express Router.

### Built-in middleware
Examples: `express.json()`, `express.urlencoded()` and `express.static()`.

### Third-party middleware
Packages that provide features such as CORS, security headers and request logging.

### Error-handling middleware
Uses four parameters: `(err, req, res, next)`.

## 15.5 Authentication middleware

Authentication middleware verifies credentials, such as a session or token, and attaches trusted user information to the request.

A check that merely confirms an Authorization header exists is not sufficient authentication.

## 15.6 Authorization middleware

Authorization checks whether an authenticated user is allowed to perform an action. For example, only an admin may delete a user account.

## 15.7 Error middleware

```js
function errorHandler(err, req, res, next) {
  console.error(err);

  const status = err.statusCode || 500;
  res.status(status).json({
    message: status === 500 ? "Internal server error" : err.message
  });
}

app.use(errorHandler);
```

Register it after routes and not-found handling. Express versions differ in how rejected async handlers are propagated; understand the behavior of the version used in your project.

## 15.8 Middleware order

Order matters. Common order:
1. Security and request logging middleware.
2. Body parsing middleware.
3. Cookie or session middleware if used.
4. Routes and route-specific middleware.
5. Not-found handler.
6. Error handler.

**Quick revision:** Middleware runs during request handling; `next()` continues the chain; error middleware has four arguments; order matters.

---

# 16. REST API Design and CRUD

## 16.1 What is REST?

**Definition:** Architectural style for resource-based network APIs.

REST APIs commonly use resources, stateless requests, standard HTTP methods and meaningful status codes.

## 16.2 What is CRUD?

CRUD stands for Create, Read, Update and Delete.

## 16.3 CRUD endpoint structure

| Operation | HTTP method | Endpoint |
|---|---|---|
| Get all users | GET | `/api/users` |
| Get one user | GET | `/api/users/:id` |
| Create user | POST | `/api/users` |
| Replace user | PUT | `/api/users/:id` |
| Partially update | PATCH | `/api/users/:id` |
| Delete user | DELETE | `/api/users/:id` |

## 16.4 Controller

**Definition:** Function that handles an HTTP request and response.

Controllers should coordinate validation, services and responses. Keep complex business rules out of large route callbacks.

## 16.5 Service layer

**Definition:** Module containing application business logic.

For example, a user service may create accounts, check business rules and call the user model.

## 16.6 Model layer

**Definition:** Application representation of database data.

With Mongoose, a model provides methods to create, read, update and delete MongoDB documents.

## 16.7 Request validation

Validate:
- Required fields.
- Data types.
- String lengths.
- Email formats.
- Allowed enum values.
- Numeric ranges.
- Resource ownership and permissions.

Never assume client-side validation is enough.

## 16.8 Pagination

**Definition:** Returning a large result set in smaller pages.

Example: `GET /api/products?page=1&limit=10`.

Validate page and limit. Put a maximum limit on client requests.

## 16.9 Filtering and sorting

Example: `/api/products?category=books&sort=price`.

Allow-list sortable fields and validate filter values. Do not pass arbitrary user-supplied query objects directly into MongoDB.

## 16.10 API versioning

Example: `/api/v1/users`.

Versioning helps evolve an API while managing compatibility for clients.

## 16.11 Postman

**Definition:** Tool for sending and testing API requests.

Use it to test methods, headers, authentication, query parameters, request bodies, status codes and error responses.

**Quick revision:** REST organizes APIs around resources; CRUD maps to HTTP operations; validate all inputs; use pagination for large collections.

---

# 17. MongoDB Fundamentals

## 17.1 What is MongoDB?

**Definition:** Document-oriented NoSQL database.

MongoDB stores records as BSON documents inside collections. BSON is a binary representation of JSON-like documents with additional data types.

## 17.2 Why use MongoDB?

- Flexible document structure.
- Natural fit for JSON-like application data.
- Supports indexes and aggregation.
- Supports replication and sharding.
- Integrates with Node.js through drivers and ODMs such as Mongoose.

MongoDB is not automatically better than SQL. Choose a database based on data relationships, consistency requirements, query patterns and operational needs.

## 17.3 MongoDB terminology

| MongoDB | Relational database analogy |
|---|---|
| Database | Database |
| Collection | Table (rough analogy) |
| Document | Row (rough analogy) |
| Field | Column (rough analogy) |
| `_id` | Unique record identifier |

These are useful comparisons, but document databases and relational databases have different data models.

## 17.4 Document example

```json
{
  "_id": "generated-id",
  "name": "Aryan",
  "email": "aryan@example.com",
  "skills": ["Node.js", "React"],
  "active": true
}
```

A document can contain nested objects and arrays.

## 17.5 Collections

**Definition:** Groups of related MongoDB documents.

For example, an application might have `users`, `products`, `orders` and `reviews` collections.

## 17.6 `_id` field

MongoDB documents normally have a unique `_id` field. If not supplied, the driver or database creates an ObjectId by default.

## 17.7 ObjectId

**Definition:** Common BSON identifier type used by MongoDB.

ObjectIds are unique identifiers with an embedded time component. Do not treat them as secure secrets or authorization tokens.

## 17.8 MongoDB Compass

**Definition:** GUI for viewing and managing MongoDB data.

Compass helps browse databases, collections and documents, build queries and inspect indexes.

## 17.9 MongoDB Atlas

**Definition:** Managed cloud MongoDB service.

Atlas hosts MongoDB clusters and provides tools for access management, monitoring and backups. Configure database users and network access securely.

## 17.10 MongoDB local vs Atlas

- Local MongoDB: database runs on your computer or server.
- Atlas: database is hosted and managed in the cloud.

**Quick revision:** MongoDB stores BSON documents in collections; `_id` uniquely identifies a document; Atlas is managed cloud MongoDB.

---

# 18. MongoDB CRUD and Query Operators

## 18.1 Connect using the MongoDB Node.js driver

The official MongoDB driver can be used directly. Mongoose is an alternative ODM.

```bash
npm install mongodb
```

```js
import { MongoClient } from "mongodb";

const client = new MongoClient(process.env.MONGODB_URI);

await client.connect();
const db = client.db("appDatabase");
const users = db.collection("users");
```

## 18.2 Insert one document

```js
await users.insertOne({
  name: "Aryan",
  email: "aryan@example.com"
});
```

## 18.3 Insert many documents

```js
await users.insertMany([
  { name: "Asha", active: true },
  { name: "Ravi", active: false }
]);
```

## 18.4 Find documents

```js
const allUsers = await users.find({}).toArray();
const activeUsers = await users.find({ active: true }).toArray();
```

## 18.5 Find one document

```js
const user = await users.findOne({ email: "aryan@example.com" });
```

## 18.6 Update one document

```js
await users.updateOne(
  { email: "aryan@example.com" },
  { $set: { active: true } }
);
```

## 18.7 Delete one document

```js
await users.deleteOne({ email: "aryan@example.com" });
```

## 18.8 Comparison operators

| Operator | Meaning |
|---|---|
| `$eq` | Equal |
| `$ne` | Not equal |
| `$gt` | Greater than |
| `$gte` | Greater than or equal |
| `$lt` | Less than |
| `$lte` | Less than or equal |
| `$in` | Matches one value in a list |
| `$nin` | Matches none of a list |

Example:

```js
const products = await db.collection("products")
  .find({ price: { $gte: 100, $lte: 500 } })
  .toArray();
```

## 18.9 Logical operators

- `$and`: all conditions must match.
- `$or`: at least one condition matches.
- `$not`: negates a condition.
- `$nor`: none of the conditions match.

```js
const result = await users.find({
  $or: [
    { role: "admin" },
    { active: true }
  ]
}).toArray();
```

## 18.10 Projection

**Definition:** Selecting which fields to return.

```js
const result = await users.find(
  {},
  { projection: { name: 1, email: 1 } }
).toArray();
```

Projection reduces unnecessary data transfer. Be careful not to return sensitive fields.

## 18.11 Sorting and limiting

```js
const recentUsers = await users.find({})
  .sort({ createdAt: -1 })
  .limit(10)
  .toArray();
```

## 18.12 Indexes

**Definition:** Data structures that improve selected query performance.

Indexes can make reads faster, but they use storage and add overhead to writes. Create indexes based on actual query patterns and measure performance.

```js
await users.createIndex({ email: 1 }, { unique: true });
```

## 18.13 Unique index

A unique index prevents duplicate indexed values. Existing duplicate data can prevent index creation. Handle duplicate-key errors in application code.

## 18.14 Aggregation pipeline

**Definition:** Sequence of stages that transforms and analyzes documents.

```js
const summary = await db.collection("orders").aggregate([
  { $match: { status: "paid" } },
  { $group: {
      _id: "$userId",
      totalAmount: { $sum: "$amount" }
  }},
  { $sort: { totalAmount: -1 } }
]).toArray();
```

Common stages:
- `$match`: filter documents.
- `$group`: group and calculate.
- `$project`: shape output.
- `$sort`: sort results.
- `$limit`: limit output.
- `$unwind`: expand an array into documents.
- `$lookup`: join data from another collection.

**Quick revision:** CRUD uses insert, find, update and delete; query operators filter; indexes speed selected queries; aggregation processes data in stages.

---

# 19. Mongoose: Schema, Model and Validation

## 19.1 What is Mongoose?

**Definition:** Object Data Modeling library for MongoDB and Node.js.

Mongoose provides schemas, models, validation, middleware and convenient query APIs.

## 19.2 What is an ODM?

**Definition:** Object Document Mapper.

An ODM maps application objects to document database records. Mongoose is an ODM for MongoDB.

## 19.3 Install Mongoose

```bash
npm install mongoose
```

## 19.4 Connect to MongoDB

```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGODB_URI);
console.log("MongoDB connected");
```

Keep the connection string in environment variables. Handle connection failures during startup.

## 19.5 What is a Schema?

**Definition:** Definition of document fields, types and rules.

A schema describes the expected structure and validation behavior of a Mongoose document.

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  email: {
    type: String,
    required: true,
    lowercase: true
  },
  age: {
    type: Number,
    min: 0
  }
}, { timestamps: true });
```

## 19.6 What is a Model?

**Definition:** Constructor used to work with a MongoDB collection.

```js
const User = mongoose.model("User", userSchema);
export default User;
```

The model provides methods for creating, finding, updating and deleting documents.

## 19.7 Schema vs Model

| Schema | Model |
|---|---|
| Defines structure and rules | Performs database operations |
| Describes document shape | Represents a collection interface |
| Used to create a model | Created from a schema |

## 19.8 Create a document

```js
const user = await User.create({
  name: "Aryan",
  email: "aryan@example.com",
  age: 23
});
```

## 19.9 Read documents

```js
const users = await User.find();
const user = await User.findById(id);
const activeUsers = await User.find({ active: true });
```

## 19.10 Update a document

```js
const updatedUser = await User.findByIdAndUpdate(
  id,
  { name: "Updated Name" },
  { new: true, runValidators: true }
);
```

Use an allow-list of permitted update fields. Do not pass arbitrary request bodies directly into update operations.

## 19.11 Delete a document

```js
const deletedUser = await User.findByIdAndDelete(id);
```

## 19.12 Mongoose validation

Common schema validators:
- `required`
- `min` and `max`
- `minlength` and `maxlength`
- `enum`
- custom validators

Validation helps enforce data rules, but API input should also be validated before database operations.

## 19.13 What does unique mean?

`unique: true` requests a unique database index. It is not a normal Mongoose validator. Handle MongoDB duplicate-key errors.

## 19.14 Timestamps

```js
new mongoose.Schema(
  { name: String },
  { timestamps: true }
);
```

Mongoose can maintain `createdAt` and `updatedAt` fields.

## 19.15 Mongoose middleware

Mongoose middleware runs before or after certain model and document operations. It is sometimes called hooks. Use it for appropriate cross-cutting model behavior, not as a substitute for clear application services.

## 19.16 `lean()`

`lean()` returns plain JavaScript objects rather than full Mongoose documents. It can reduce overhead for read-only queries, but those objects do not have normal document methods or change tracking.

**Quick revision:** Schema defines structure; model performs database operations; validation checks fields; unique is an index; `lean()` returns plain objects.

---

# 20. MongoDB Relationships, Populate and Aggregation

## 20.1 Why do relationships matter?

Applications often store related data. For example, an order belongs to a user, and a post may have an author.

MongoDB supports embedding related data or referencing documents by ID.

## 20.2 Embedding

**Definition:** Store related data inside the same document.

Example:

```json
{
  "name": "Aryan",
  "address": {
    "city": "Pune",
    "country": "India"
  }
}
```

Advantages:
- Related data can be read together.
- Fewer separate queries.
- Useful for bounded data that belongs to a parent.

Disadvantages:
- Repeated data can become duplicated.
- Large or frequently changing nested data can be difficult to manage.

## 20.3 Referencing

**Definition:** Store another document's identifier.

Example: an order stores a `userId` that refers to a user document.

Advantages:
- Related data can be maintained separately.
- Useful for shared or large related records.

Disadvantages:
- May require additional queries or joins.
- Application must handle missing references and consistency.

## 20.4 One-to-one, one-to-many and many-to-many

- One-to-one: one user has one profile.
- One-to-many: one user has many posts.
- Many-to-many: students can join many courses, and courses can have many students.

Choose embedding or referencing based on how the application reads and updates data.

## 20.5 Mongoose populate

**Definition:** Loads referenced documents for a query.

```js
const posts = await Post.find().populate("author");
```

Use field selection and limits when populating large relationships.

## 20.6 Aggregation in Mongoose

```js
const report = await Order.aggregate([
  { $match: { status: "delivered" } },
  { $group: {
      _id: "$userId",
      orderCount: { $sum: 1 },
      total: { $sum: "$amount" }
  }}
]);
```

Aggregation is useful for reports, summaries and multi-stage data transformations.

## 20.7 Transactions

**Definition:** Operations committed or rolled back as a unit.

Transactions help when several database writes must succeed or fail together. They require a deployment configuration that supports transactions, such as a replica set or sharded cluster.

**Quick revision:** Embed for data naturally read together; reference shared or separately managed data; populate resolves references; aggregation transforms documents; transactions group writes.

---

# 21. Authentication and Authorization

## 21.1 What is authentication?

**Definition:** Verifying the identity of a user.

Example: verifying a user's email and password during login.

## 21.2 What is authorization?

**Definition:** Checking what an authenticated user is allowed to do.

Example: an admin can delete a product, but a normal user cannot.

## 21.3 Authentication flow

```text
Register / Login Request
          |
          v
    Validate Input
          |
          v
    Find User Record
          |
          v
 Verify Password Hash
          |
          v
 Create Session / Token
          |
          v
 Send Secure Credential
          |
          v
 Client Requests Protected API
          |
          v
 Verify Credential + Check Permission
          |
          v
 Return Protected Data
```

## 21.4 Password hashing

**Definition:** One-way transformation used to store passwords safely.

Never store plain-text passwords. Use a password-hashing algorithm designed for passwords, such as Argon2id or bcrypt.

```bash
npm install bcrypt
```

```js
import bcrypt from "bcrypt";

const passwordHash = await bcrypt.hash(password, 12);
const isCorrect = await bcrypt.compare(password, passwordHash);
```

The work factor should be selected using current guidance and measured on the deployment hardware.

## 21.5 What is JWT?

**Definition:** Compact token format carrying signed claims.

JWT commonly contains claims such as a subject and expiry time. A signed JWT is not automatically encrypted, so do not put passwords or secrets in its payload.

## 21.6 Create and verify JWT

```bash
npm install jsonwebtoken
```

```js
import jwt from "jsonwebtoken";

const token = jwt.sign(
  { sub: user.id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: "15m" }
);

const payload = jwt.verify(token, process.env.JWT_SECRET);
```

Use a strong secret or signing key. Verify signatures, allowed algorithms and relevant claims such as issuer, audience and expiry.

## 21.7 Authentication middleware

```js
function authenticateToken(req, res, next) {
  const header = req.headers.authorization;
  const token = header?.startsWith("Bearer ")
    ? header.slice(7)
    : null;

  if (!token) {
    return res.status(401).json({ message: "Authentication required" });
  }

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}
```

This is a learning example. A production system also needs suitable key management, claim validation and a token rotation/revocation design.

## 21.8 Role-based access control (RBAC)

**Definition:** Assigning permissions through user roles.

```js
function allowRoles(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ message: "Forbidden" });
    }
    next();
  };
}
```

Use this after authentication middleware.

## 21.9 Sessions vs JWT

| Sessions | JWT |
|---|---|
| Server stores session state | Token carries signed claims |
| Often uses session ID cookie | Often sent as bearer token or cookie |
| Easy server-side invalidation | Revocation needs additional design |
| Requires session storage | Stateless verification is possible |

Neither is automatically more secure. Choose based on the application's requirements.

## 21.10 Cookies

Cookies can store session identifiers or tokens. For browser authentication, consider:
- `HttpOnly`: JavaScript cannot read the cookie.
- `Secure`: cookie is sent over secure connections.
- `SameSite`: controls cross-site sending behavior.

Cookie-based authentication must consider CSRF protection.

## 21.11 Logout

For sessions, destroy the server-side session. For JWT-based systems, use short-lived access tokens and a refresh-token rotation/revocation strategy when logout must invalidate future use.

**Quick revision:** Authentication verifies identity; authorization checks permissions; hash passwords; verify JWTs; plan token expiry, rotation and logout.

---

# 22. Security for Node.js APIs

## 22.1 Why is backend security important?

The backend protects user data, business rules and application resources. A secure-looking frontend does not protect the API because attackers can send requests directly.

## 22.2 Input validation

**Definition:** Checking incoming data before processing it.

Validate request body, route parameters, query strings, file uploads and external data.

## 22.3 Sanitization

**Definition:** Normalizing or cleaning input for a particular use.

Validation and sanitization are different. Use safe database APIs and context-aware output encoding. Sanitizing text alone does not prevent every injection attack.

## 22.4 NoSQL injection

NoSQL injection occurs when untrusted input changes the meaning of a database query.

Protection:
- Validate expected types.
- Allow-list accepted fields.
- Do not pass arbitrary request objects directly into database filters.
- Avoid unsafe query construction.
- Use least-privilege database access.

## 22.5 CORS

**Definition:** Browser mechanism controlling cross-origin resource access.

CORS is not authentication or a firewall. It controls which browser origins may read responses.

```bash
npm install cors
```

```js
import cors from "cors";

app.use(cors({
  origin: ["https://your-frontend.example"],
  methods: ["GET", "POST", "PATCH", "DELETE"]
}));
```

Use explicit allowed origins in production. Be careful when combining credentials with CORS.

## 22.6 Helmet

**Definition:** Express middleware for security-related HTTP headers.

```bash
npm install helmet
```

```js
import helmet from "helmet";
app.use(helmet());
```

Review the configuration against the needs of your application.

## 22.7 Rate limiting

**Definition:** Restricting how frequently a client can call an endpoint.

Rate limiting can reduce brute-force login attempts and abuse of expensive endpoints. Configure it correctly behind trusted proxies.

## 22.8 HTTPS

HTTPS protects data in transit using TLS. Production APIs should use HTTPS.

## 22.9 Environment variables and secrets

Do not hard-code:
- Database connection strings.
- JWT secrets.
- API keys.
- Email credentials.
- Payment provider secrets.

Use environment variables or a secrets manager. Do not commit `.env` files.

## 22.10 Common security risks

| Risk | Meaning | Basic protection |
|---|---|---|
| Injection | Input changes query meaning | Validate and use safe query APIs |
| XSS | Malicious script runs in a browser | Output encoding and safe rendering |
| CSRF | Browser sends unwanted authenticated request | CSRF protection and cookie controls |
| Broken access control | User accesses unauthorized data | Check ownership and permissions |
| Brute force | Repeated credential guesses | Rate limits and monitoring |
| Data exposure | Sensitive data returned or leaked | Minimize response fields and protect logs |
| SSRF | Server is tricked into making unsafe requests | Validate destinations and restrict network access |
| Unsafe upload | Malicious or oversized file uploaded | File validation, size limits and safe storage |

## 22.11 Security checklist

- Use HTTPS.
- Validate all untrusted input.
- Hash passwords securely.
- Verify credentials and permissions on the server.
- Keep secrets outside source code.
- Use least-privilege database accounts.
- Restrict CORS origins.
- Rate-limit sensitive endpoints.
- Keep dependencies updated.
- Avoid returning password hashes and sensitive fields.
- Do not log passwords, tokens or secrets.
- Back up data and test recovery.

**Quick revision:** CORS is not authentication; validate every input; use HTTPS, secure headers, rate limits and least privilege.

---

# 23. Error Handling, Logging and Configuration

## 23.1 What is error handling?

**Definition:** Detecting and managing failures safely.

An API should return useful status codes and messages without exposing internal details.

## 23.2 Types of errors

- Validation errors: request data is invalid.
- Authentication errors: credentials are missing or invalid.
- Authorization errors: user lacks permission.
- Not-found errors: resource does not exist.
- Database errors: storage operation failed.
- Unexpected errors: unhandled application failure.

## 23.3 try/catch

```js
try {
  const result = await performOperation();
  console.log(result);
} catch (error) {
  console.error(error);
}
```

## 23.4 Centralized error middleware

```js
app.use((err, req, res, next) => {
  console.error(err);

  const status = err.statusCode || 500;
  const message = status === 500
    ? "Internal server error"
    : err.message;

  res.status(status).json({ message });
});
```

Register it after routes. In production, avoid sending stack traces to clients.

## 23.5 404 handler

```js
app.use((req, res) => {
  res.status(404).json({ message: "Route not found" });
});
```

Place after valid routes and before the error handler.

## 23.6 Logging

**Definition:** Recording application events and failures.

Useful logs include:
- Request received.
- Request completed.
- Database connection status.
- Authentication failures.
- Unexpected errors.
- Background job status.

Do not log passwords, access tokens or sensitive personal data.

## 23.7 Environment configuration

Use separate configuration for development, testing and production. Validate required environment variables at application startup.

## 23.8 dotenv

```bash
npm install dotenv
```

```js
import "dotenv/config";

console.log(process.env.PORT);
```

Use a `.env.example` file with placeholder values for documentation. Keep the real `.env` out of Git.

**Quick revision:** Use try/catch for expected async failures; centralize unexpected errors; log safely; validate configuration at startup.

---

# 24. Testing and Debugging

## 24.1 What is software testing?

**Definition:** Checking whether software behaves as expected.

Testing finds defects and helps prevent regressions when code changes.

## 24.2 Unit testing

**Definition:** Testing one small function or module.

```js
import test from "node:test";
import assert from "node:assert/strict";

function add(a, b) {
  return a + b;
}

test("adds two values", () => {
  assert.equal(add(2, 3), 5);
});
```

Run with:

```bash
node --test
```

## 24.3 Integration testing

**Definition:** Testing how connected components work together.

Example: test an API route with its controller and test database.

## 24.4 End-to-end testing

**Definition:** Testing a complete user workflow.

Example: register, log in, create a task and retrieve it.

## 24.5 API testing

Check:
- Method and URL.
- Request headers.
- Request body.
- Status code.
- Response structure.
- Validation errors.
- Authentication and authorization.
- Database side effects.

## 24.6 Postman

Postman helps send HTTP requests, save request collections and test API behavior.

## 24.7 Supertest

Supertest can send HTTP requests to an Express application in automated tests.

## 24.8 Debugging

**Definition:** Finding and fixing the cause of a defect.

Good debugging process:
1. Reproduce the issue.
2. Read the error and stack trace.
3. Identify the failing layer.
4. Inspect values safely.
5. Create a small test.
6. Fix the root cause.
7. Re-run related tests.

## 24.9 Node inspector

```bash
node --inspect app.js
node --inspect-brk app.js
```

The debugger port should not be exposed publicly.

**Quick revision:** Unit tests cover small units; integration tests cover connected parts; end-to-end tests cover complete workflows.

---

# 25. Deployment and Production

## 25.1 What is deployment?

**Definition:** Releasing an application to a running environment.

## 25.2 Development vs production

| Development | Production |
|---|---|
| Local testing | Real users |
| Detailed debugging | Safe error messages |
| Test data | Real persistent data |
| Local environment file | Managed secrets/configuration |
| Frequent restarts | Managed process lifecycle |

## 25.3 Production checklist

- Use a supported Node.js LTS version.
- Set environment variables securely.
- Configure the database connection.
- Use HTTPS.
- Add health checks.
- Configure logs and monitoring.
- Handle graceful shutdown.
- Set request and upload limits.
- Back up persistent data.
- Run tests before release.

## 25.4 Start script

```json
{
  "scripts": {
    "start": "node src/server.js"
  }
}
```

Run:

```bash
npm start
```

## 25.5 Port configuration

```js
const PORT = process.env.PORT || 3000;
app.listen(PORT);
```

Hosting platforms often provide the port through an environment variable.

## 25.6 Graceful shutdown

**Definition:** Stopping a service without abruptly abandoning resources.

```js
const server = app.listen(PORT);

process.on("SIGTERM", () => {
  server.close(() => {
    console.log("HTTP server closed");
    process.exit(0);
  });
});
```

A real application should also close database connections and other resources and use a timeout to prevent indefinite shutdown.

## 25.7 Reverse proxy

**Definition:** Server that forwards incoming requests to another server.

A reverse proxy can handle TLS termination, routing, compression and other edge concerns.

## 25.8 CI/CD

**Definition:** Automated integration, testing and deployment workflow.

A pipeline commonly installs dependencies, runs linting and tests, builds artifacts and deploys approved changes.

## 25.9 Monitoring

Monitor:
- Request latency.
- Error rate.
- Request volume.
- CPU and memory.
- Event-loop delay.
- Database performance.
- Background job failures.

**Quick revision:** Use LTS Node; configure secrets externally; handle shutdown; monitor errors and performance.

---

# 26. Advanced Node.js and Backend Concepts

## 26.1 Worker Threads

**Definition:** Threads for CPU-intensive JavaScript work.

Worker threads allow JavaScript to execute in separate threads and communicate through messages or shared memory. They are generally useful for CPU-heavy tasks, not ordinary asynchronous I/O.

## 26.2 Child Processes

**Definition:** Separate operating-system processes started by Node.js.

Common APIs:
- `spawn()`
- `exec()`
- `execFile()`
- `fork()`

Avoid passing untrusted input into shell commands.

## 26.3 Cluster

**Definition:** Multiple Node.js processes that can share server workloads.

Cluster can help use multiple CPU cores. Hosting platforms and process managers may offer other scaling options.

## 26.4 Microservices

**Definition:** Independently deployable services with focused responsibilities.

Benefits:
- Independent deployment.
- Independent scaling.
- Separate ownership.

Challenges:
- Network failures.
- Distributed data consistency.
- More complex monitoring.
- Service-to-service security.

## 26.5 WebSockets

**Definition:** Persistent, two-way client-server connection.

WebSockets are useful for chat, live notifications and collaboration. Libraries include `ws` and Socket.IO.

## 26.6 Caching

**Definition:** Temporarily storing reusable data.

Cache layers include:
- In-memory cache.
- Redis or another distributed cache.
- HTTP cache.
- CDN cache.

Define expiration and invalidation rules. Avoid sharing private user-specific data across users.

## 26.7 Message queues

**Definition:** Systems for asynchronous task delivery.

Queues are useful for email, report generation, image processing and other background tasks. Plan retries, idempotency and dead-letter handling.

## 26.8 Idempotency

**Definition:** Repeating an operation has the same intended effect.

Idempotency is useful for payment and retryable APIs. An idempotency key can help prevent duplicate processing.

## 26.9 Database transactions

**Definition:** Operations committed or rolled back as one unit.

Use transactions when related writes must succeed or fail together.

## 26.10 Connection pooling

**Definition:** Reusing database connections.

Pooling reduces repeated connection setup. Configure pool sizes according to the number of application instances and database limits.

## 26.11 Memory leaks

**Definition:** Memory retained after it is no longer needed.

Common causes:
- Event listeners not removed.
- Unbounded caches.
- Timers not cleared.
- Long-lived references.
- Growing arrays or maps.

## 26.12 Profiling

**Definition:** Measuring application resource usage.

Profile CPU, memory and event-loop delay before optimizing. Fix measured bottlenecks rather than guessing.

## 26.13 Scalability

- Vertical scaling: increase resources on one machine.
- Horizontal scaling: add more application instances.
- Stateless services are easier to scale horizontally.
- Shared state may require a database, cache or message broker.

**Quick revision:** Worker threads handle CPU-heavy JavaScript; child processes run separate processes; queues handle background work; measure before optimizing.

---

# 27. Complete Backend Project Architecture

## 27.1 Recommended folder structure

```text
backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── authenticate.js
│   │   ├── errorHandler.js
│   │   └── notFound.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── userRoutes.js
│   ├── services/
│   │   └── userService.js
│   ├── utils/
│   │   └── asyncHandler.js
│   ├── app.js
│   └── server.js
├── tests/
├── .env
├── .env.example
├── .gitignore
└── package.json
```

## 27.2 What is the role of app.js?

`app.js` creates the Express application and registers middleware, routes and error handlers. It normally does not open the network port.

## 27.3 What is the role of server.js?

`server.js` loads configuration, connects to the database and starts listening for HTTP requests.

## 27.4 Why separate app.js and server.js?

It makes the Express application easier to test without opening a real network port. It also separates app configuration from process startup.

## 27.5 Request flow in a structured application

```text
Request
  |
  v
app.js middleware
  |
  v
Route
  |
  v
Authentication / Validation
  |
  v
Controller
  |
  v
Service (business rules)
  |
  v
Model (database operation)
  |
  v
MongoDB
  |
  v
Controller response
  |
  v
Client
```

## 27.6 Route example

```js
import { Router } from "express";
import { getUsers, createUser } from "../controllers/userController.js";

const router = Router();

router.get("/", getUsers);
router.post("/", createUser);

export default router;
```

## 27.7 Controller example

```js
import User from "../models/User.js";

export async function getUsers(req, res, next) {
  try {
    const users = await User.find().select("-passwordHash");
    res.json(users);
  } catch (error) {
    next(error);
  }
}

export async function createUser(req, res, next) {
  try {
    const { name, email } = req.body;
    const user = await User.create({ name, email });
    res.status(201).json({
      id: user.id,
      name: user.name,
      email: user.email
    });
  } catch (error) {
    next(error);
  }
}
```

This is a teaching example. A real registration controller must validate input, hash passwords and handle duplicate email errors.

## 27.8 Model example

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, lowercase: true }
}, { timestamps: true });

export default mongoose.model("User", userSchema);
```

## 27.9 Why not put everything in server.js?

A huge server file becomes difficult to read, test and maintain. Separation of concerns makes responsibilities clear and helps teams work on different parts.

---

# 28. Practical Projects

## Project 1: Notes REST API — Beginner

**Goal:** Learn Express routing and MongoDB CRUD.

Features:
- Create note.
- Get all notes.
- Get one note.
- Update note.
- Delete note.
- Validate title and content.
- Handle not-found cases.

Suggested stack: Node.js, Express, MongoDB, Mongoose.

## Project 2: User Authentication API — Intermediate

**Goal:** Learn account management and protected routes.

Features:
- Register.
- Hash password.
- Login.
- Session or JWT.
- Protected profile.
- Logout.
- Role-based permissions.
- Input validation.

## Project 3: Task Manager API — Intermediate

**Goal:** Build a complete CRUD backend.

Features:
- User registration and login.
- Create, update and delete tasks.
- Each user accesses only their own tasks.
- Task status and priority.
- Filtering and pagination.
- Automated tests.

## Project 4: E-commerce Backend — Advanced

**Goal:** Learn connected resources and business workflows.

Features:
- Users and admin roles.
- Products and categories.
- Search, filter and pagination.
- Cart and orders.
- Inventory checks.
- Payment provider integration.
- Order status and authorization.

Never store raw payment-card details yourself. Use a suitable payment provider.

## Project 5: Real-time Chat Application — Advanced

**Goal:** Learn real-time communication.

Features:
- User authentication.
- WebSocket connection.
- One-to-one and group chat.
- Message persistence.
- Online status.
- Delivery/read status.
- Room access control.

## Project 6: Job Application Tracker API — Portfolio Project

**Goal:** Build a practical application with users and data filtering.

Features:
- Register and login.
- Add job application.
- Company, role, status and date fields.
- Update interview status.
- Search and filter.
- Dashboard statistics.
- Private user data.
- Pagination and validation.

## Project development checklist

- [ ] Define requirements.
- [ ] Design database collections and fields.
- [ ] Create Git repository.
- [ ] Set up Node and Express.
- [ ] Connect MongoDB.
- [ ] Create schemas and models.
- [ ] Build routes and controllers.
- [ ] Add validation and error handling.
- [ ] Add authentication and authorization.
- [ ] Test success and failure cases.
- [ ] Write README and API documentation.
- [ ] Deploy and verify the live API.

---

# 29. Interview Questions and Answers

## Beginner Questions

### 1. What is Node.js?
Node.js is an open-source, cross-platform JavaScript runtime built on Google's V8 engine.

### 2. Is Node.js a language?
No. JavaScript is the language; Node.js is the runtime.

### 3. What is V8?
V8 is Google's JavaScript engine that compiles and executes JavaScript.

### 4. What is NPM?
NPM is the package manager and registry commonly used with Node.js.

### 5. What is Express.js?
Express is a minimal web framework for Node.js used to build web applications and APIs.

### 6. What is MongoDB?
MongoDB is a document-oriented NoSQL database that stores BSON documents in collections.

### 7. What is Mongoose?
Mongoose is an ODM library that provides schemas and models for MongoDB in Node.js.

### 8. What is package.json?
It stores project metadata, scripts and dependency declarations.

### 9. What is package-lock.json?
It records the resolved dependency tree for more reproducible installs.

### 10. What is a module?
A module is a reusable unit of code that can export functionality.

## Intermediate Questions

### 11. What is the event loop?
The event loop coordinates timers, I/O callbacks and other asynchronous work in Node.js.

### 12. Why is Node.js called non-blocking?
Because asynchronous I/O lets JavaScript continue other work while many I/O operations are pending.

### 13. What is middleware?
Middleware is a function that runs during the Express request-response cycle.

### 14. What is routing?
Routing maps an HTTP method and path to a handler.

### 15. What is REST API?
A REST API exposes resources using HTTP methods and resource-oriented URLs.

### 16. What is CRUD?
CRUD means Create, Read, Update and Delete.

### 17. What is callback hell?
Deeply nested callbacks that are difficult to read and maintain.

### 18. What is a Promise?
A Promise represents the eventual fulfillment or rejection of an asynchronous operation.

### 19. What is async/await?
Syntax for writing Promise-based asynchronous code in a readable way.

### 20. What is CORS?
A browser-enforced mechanism controlling cross-origin access to resources.

### 21. What is JWT?
A compact token format carrying signed claims, commonly used in authentication systems.

### 22. Authentication vs authorization?
Authentication verifies identity; authorization checks permissions.

### 23. What is a MongoDB collection?
A group of related MongoDB documents.

### 24. What is a MongoDB document?
A record containing fields and values, stored as BSON.

### 25. What is a Mongoose schema?
A definition of document fields, types and validation rules.

### 26. What is a Mongoose model?
An interface used to perform database operations on a collection.

### 27. What is populate()?
A Mongoose feature that loads documents referenced by another document.

### 28. What is an index?
A data structure that improves selected query performance.

### 29. What is aggregation?
A MongoDB pipeline for filtering, grouping and transforming documents.

### 30. What is dotenv?
A package that loads environment variables from a `.env` file.

## Advanced Questions

### 31. Is Node.js single-threaded?
JavaScript callbacks generally run on one main event-loop thread per isolate, while Node.js also uses operating-system asynchronous I/O and worker threads for selected tasks.

### 32. What is libuv?
A library that provides the event loop and asynchronous I/O support used by Node.js.

### 33. process.nextTick vs setImmediate?
`process.nextTick` callbacks run before the event loop continues to its next phase; `setImmediate` schedules work in the check phase.

### 34. What are worker threads?
Worker threads run JavaScript in separate threads and are useful for CPU-intensive work.

### 35. What is clustering?
Clustering runs multiple Node.js processes so an application can use multiple CPU cores.

### 36. What is a stream?
A stream processes data incrementally in chunks.

### 37. What is backpressure?
Backpressure prevents a fast data producer from overwhelming a slower consumer.

### 38. What is a memory leak?
A memory leak occurs when an application retains memory it no longer needs.

### 39. What is connection pooling?
Reusing database connections instead of creating a new connection for every operation.

### 40. What is a transaction?
A group of database operations that commit or roll back together.

### 41. How do you secure a Node.js API?
Validate input, hash passwords, enforce authorization, use HTTPS, configure CORS, rate-limit sensitive routes and protect secrets.

### 42. How do you handle errors in Express?
Use try/catch or async error propagation and a centralized error-handling middleware.

### 43. How do you improve API performance?
Profile first, optimize database queries, use suitable indexes, avoid blocking the event loop, cache appropriate data and stream large responses.

### 44. PUT vs PATCH?
PUT generally replaces a resource; PATCH applies a partial update.

### 45. What is graceful shutdown?
Stopping an application safely by handling in-flight requests and closing connections and resources.

## MongoDB and Express Scenario Questions

### 46. How do you prevent duplicate email registration?
Normalize the email, validate it, enforce a unique database index and handle duplicate-key errors.

### 47. How do you protect a user's data?
Authenticate the request, check resource ownership and permissions on the server, and avoid trusting user IDs supplied by the client.

### 48. What happens if MongoDB is disconnected?
Database operations may fail. Handle connection errors, monitor connection state and avoid reporting successful writes when persistence failed.

### 49. How do you handle an invalid MongoDB ObjectId?
Validate the ID format or handle Mongoose cast errors and return a suitable client error or not-found response based on API design.

### 50. Why separate routes and controllers?
Routes define endpoint mapping; controllers handle request/response logic. Separation improves readability, testing and maintenance.

### 51. Why use a service layer?
It keeps business rules separate from HTTP handling and makes them reusable and easier to test.

### 52. How do you handle a large list API?
Use pagination, filtering, projection, suitable indexes and a maximum page size.

### 53. How do you prevent users from changing another user's record?
Verify the authenticated user's identity and enforce ownership in the database query or authorization layer.

### 54. What is the difference between 401 and 403?
401 means valid authentication is missing or not accepted; 403 means the request is understood but access is not permitted.

### 55. How do you test an API?
Test success cases, validation failures, authentication, authorization, missing records, database errors and response status codes.

---

# 30. Final Revision Checklist

## Backend Fundamentals
- [ ] Client-server architecture
- [ ] API and endpoint
- [ ] HTTP request and response
- [ ] HTTP methods and status codes
- [ ] JSON and database concepts

## Node.js Core
- [ ] Node runtime and V8
- [ ] libuv and event loop
- [ ] Blocking and non-blocking I/O
- [ ] CommonJS and ES Modules
- [ ] NPM and package files
- [ ] Core modules
- [ ] File System
- [ ] Callbacks, Promises and async/await
- [ ] Events and timers
- [ ] Buffers and streams
- [ ] HTTP server

## Express.js
- [ ] App setup
- [ ] Routing
- [ ] Params, query and body
- [ ] Express Router
- [ ] Middleware types
- [ ] Controllers and services
- [ ] CRUD APIs
- [ ] Error handling
- [ ] CORS and Helmet
- [ ] Request validation

## MongoDB and Mongoose
- [ ] Database, collection and document
- [ ] BSON and ObjectId
- [ ] MongoDB Atlas and Compass
- [ ] CRUD operations
- [ ] Query operators
- [ ] Projection, sort and limit
- [ ] Indexes
- [ ] Aggregation
- [ ] Schema and model
- [ ] Mongoose validation
- [ ] Embedding and referencing
- [ ] Populate
- [ ] Transactions

## Authentication and Security
- [ ] Password hashing
- [ ] Sessions and JWT
- [ ] Authentication middleware
- [ ] Role-based authorization
- [ ] Cookies and CSRF
- [ ] CORS
- [ ] Rate limiting
- [ ] Environment variables
- [ ] NoSQL injection prevention

## Professional Skills
- [ ] Unit and integration testing
- [ ] Postman and Supertest
- [ ] Debugging
- [ ] Git and GitHub
- [ ] Deployment
- [ ] Logging and monitoring
- [ ] Graceful shutdown
- [ ] Performance profiling
- [ ] Build and deploy at least two backend projects

---

# 31. Official Documentation

Use official documentation for accurate, current and version-specific information.

- Node.js API: https://nodejs.org/docs/latest/api/
- Node.js Learn: https://nodejs.org/en/learn
- NPM: https://docs.npmjs.com/
- Express: https://expressjs.com/
- MongoDB Manual: https://www.mongodb.com/docs/manual/
- MongoDB Node.js Driver: https://www.mongodb.com/docs/drivers/node/current/
- Mongoose: https://mongoosejs.com/docs/
- MDN JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript

---

# Final Note

This handbook covers the main theory and practical foundations of Node.js, Express.js, MongoDB and Mongoose. It is a structured learning resource, not a replacement for building applications.

For every major topic:
1. Explain the concept without reading.
2. Write a small example from memory.
3. Test both success and failure cases.
4. Build the feature into a project.
5. Read the official documentation when using it in production.
