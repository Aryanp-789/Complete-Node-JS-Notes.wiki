Welcome to the Complete-Node-JS-Notes wiki!
# Node.js Complete Notes – Beginner to Advanced
### With Express.js, MongoDB, Authentication, Projects and Interview Questions

**Purpose:** Practical reference handbook for learning, revision and interviews. Examples use modern JavaScript. Verify version-specific details in official documentation.

## Contents
1. Node.js Fundamentals
2. Architecture and Internals
3. Modules
4. NPM and Package Management
5. Core Modules
6. File System
7. Asynchronous JavaScript
8. Events and Event Loop
9. Buffers and Streams
10. HTTP Module
11. Express.js
12. Routing and Middleware
13. REST APIs and CRUD
14. MongoDB and Mongoose
15. Authentication and Authorization
16. Validation, Errors and Security
17. Testing and Debugging
18. Deployment
19. Advanced Node.js
20. Projects
21. Interview Questions
22. Quick Revision

---

# 1. Node.js Fundamentals

### What is Node.js?
**Definition:** JavaScript runtime built on Google's V8 engine.

Node.js executes JavaScript outside the browser. It is used for APIs, servers, command-line tools, automation and real-time applications.

**Interview answer:** Node.js is an open-source, cross-platform JavaScript runtime that uses the V8 engine to execute JavaScript outside the browser.

### Is Node.js a programming language?
No. JavaScript is the language; Node.js is the runtime.

### Why use Node.js?
- Same language across frontend and backend.
- Asynchronous, event-driven I/O.
- Large NPM ecosystem.
- Useful for APIs, streaming and real-time apps.

### When is Node.js not ideal?
CPU-heavy synchronous work can block the event loop. Use worker threads, background jobs or a separate service for heavy computation.

### Install and verify

```bash
node -v
npm -v
```

Create `app.js`:

```js
console.log("Hello from Node.js");
```

Run it:

```bash
node app.js
```

### REPL
**Definition:** Interactive JavaScript command environment.

Start with `node`; exit with `.exit`.

### Node.js vs Browser JavaScript

| Node.js | Browser |
|---|---|
| Runs outside browser | Runs in browser |
| File-system APIs available | Local file access is restricted |
| Uses `process` | Uses browser APIs such as `window` |
| Builds servers and tools | Builds browser interfaces |

**Quick revision:** Node.js is a runtime, V8 executes JavaScript, and Node is especially useful for I/O-heavy applications.

---

# 2. Architecture and Internals

### V8
**Definition:** Google's JavaScript execution engine.

V8 compiles and executes JavaScript.

### libuv
**Definition:** Library supporting asynchronous I/O.

libuv provides the event loop and a worker pool for selected operations.

### Event-driven architecture
**Definition:** Program flow responds to events.

### Non-blocking I/O
**Definition:** I/O can proceed without waiting synchronously.

Node.js can start an I/O operation and handle other work while it is pending.

### Is Node.js single-threaded?
JavaScript callbacks generally execute on one main event-loop thread per isolate. Node.js also uses operating-system asynchronous I/O and worker threads for selected tasks.

### Thread pool
libuv uses background workers for selected operations such as some file-system, DNS and cryptographic tasks. It does not run every request on a separate thread.

### Blocking vs non-blocking

```js
import fs from "node:fs";

// Blocking
const text = fs.readFileSync("notes.txt", "utf8");

// Non-blocking
fs.readFile("notes.txt", "utf8", (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
```

### Concurrency vs parallelism
- Concurrency: tasks make progress over overlapping periods.
- Parallelism: tasks execute at the same instant on separate processing resources.

**Quick revision:** V8 executes JavaScript; libuv supports asynchronous I/O; long synchronous work blocks the event loop.

---

# 3. Modules: CommonJS and ES Modules

### Module
**Definition:** Reusable, separate unit of code.

### CommonJS

```js
// math.cjs
function add(a, b) {
  return a + b;
}
module.exports = { add };

// app.cjs
const { add } = require("./math.cjs");
console.log(add(2, 3));
```

### ES Modules

```js
// math.js
export function add(a, b) {
  return a + b;
}

// app.js
import { add } from "./math.js";
console.log(add(2, 3));
```

Configure `"type": "module"` in `package.json`, or use `.mjs` files.

### Default and named exports

```js
export const appName = "Task API";
export default function greet(name) {
  return `Hello ${name}`;
}
```

```js
import greet, { appName } from "./module.js";
```

### CommonJS vs ESM

| CommonJS | ESM |
|---|---|
| `require()` | `import` |
| `module.exports` | `export` |
| Common in older Node projects | Standard JavaScript module system |

### `__dirname` in ESM

```js
import path from "node:path";
import { fileURLToPath } from "node:url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

**Quick revision:** CommonJS uses `require` and `module.exports`; ESM uses `import` and `export`.

---

# 4. NPM and Package Management

### NPM
**Definition:** Node.js package manager and registry.

```bash
npm init -y
npm install express
npm install --save-dev nodemon
npm uninstall express
npm install -g nodemon
npx nodemon app.js
```

### package.json
**Definition:** Project metadata and dependency manifest.

```json
{
  "name": "node-api",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "node --test"
  }
}
```

### package-lock.json
Records the resolved dependency tree to support repeatable installs. Commit it for applications.

### Dependencies
- `dependencies`: packages needed by the application.
- `devDependencies`: tools mainly needed during development and testing.

### Semantic versioning
`MAJOR.MINOR.PATCH`
- Major: potentially breaking changes.
- Minor: backward-compatible features.
- Patch: backward-compatible fixes.

### Useful commands

```bash
npm install
npm ci
npm update
npm list
npm audit
npm run dev
```

**Quick revision:** `package.json` describes the project; `package-lock.json` records exact dependency resolution; `npm ci` is useful in CI.

---

# 5. Core Modules

### Path
**Definition:** Utilities for working with file paths.

```js
import path from "node:path";

path.join("public", "images", "logo.png");
path.resolve("src", "app.js");
path.basename("/app/data/file.txt");
path.extname("photo.jpg");
path.dirname("/app/data/file.txt");
```

### OS
**Definition:** Operating-system information.

```js
import os from "node:os";

console.log(os.platform());
console.log(os.arch());
console.log(os.cpus().length);
console.log(os.totalmem());
console.log(os.freemem());
```

### URL
**Definition:** URL parsing and construction.

```js
const url = new URL("https://example.com/products?id=10");
console.log(url.hostname);
console.log(url.pathname);
console.log(url.searchParams.get("id"));
```

### Process
**Definition:** Information about the current Node process.

```js
console.log(process.version);
console.log(process.platform);
console.log(process.cwd());
console.log(process.env.PORT);
```

### Environment variables
**Definition:** External application configuration.

```js
const port = process.env.PORT || 3000;
```

Use `.env` locally with a package such as `dotenv`. Never commit secret environment files.

**Quick revision:** `path` handles paths, `os` gives OS details, `url` parses URLs, and `process` exposes process information.

---

# 6. File System

### File System module
**Definition:** APIs for reading and changing files.

Prefer asynchronous methods in server request handlers.

```js
import {
  readFile, writeFile, appendFile, unlink, mkdir, readdir, stat
} from "node:fs/promises";

const content = await readFile("notes.txt", "utf8");
await writeFile("notes.txt", "Learning Node.js");
await appendFile("notes.txt", "\\nNew topic");
await mkdir("uploads", { recursive: true });
const files = await readdir(".");
const info = await stat("notes.txt");
await unlink("notes.txt");
```

- `readFile`: reads a file.
- `writeFile`: creates or replaces a file.
- `appendFile`: adds content.
- `mkdir`: creates a directory.
- `readdir`: lists directory entries.
- `stat`: gets file information.
- `unlink`: deletes a file.

### Sync vs async
Synchronous file methods block the JavaScript thread. Asynchronous methods let other work continue while I/O is pending.

### Safe file handling
Validate paths and names, prevent path traversal, limit upload sizes, and do not trust file extensions alone.

**Quick revision:** Prefer async file APIs in servers; validate file paths and uploads.

---

# 7. Asynchronous JavaScript

### Synchronous
**Definition:** Executes statements in sequence.

### Asynchronous
**Definition:** Allows work to complete later without blocking the current flow.

### Callback
**Definition:** Function passed to another function.

```js
import { readFile } from "node:fs";

readFile("notes.txt", "utf8", (error, data) => {
  if (error) return console.error(error);
  console.log(data);
});
```

### Callback hell
**Definition:** Deeply nested callbacks that are hard to maintain.

Use named functions, Promises or async/await to improve readability.

### Promise
**Definition:** Object representing a future result.

States: pending, fulfilled, rejected.

```js
const task = new Promise((resolve, reject) => {
  const success = true;
  if (success) resolve("Done");
  else reject(new Error("Failed"));
});

task.then(console.log).catch(console.error);
```

### Promise methods
- `Promise.all`: fulfills when all fulfill; rejects if one rejects.
- `Promise.allSettled`: waits for all results.
- `Promise.race`: settles with the first settled result.
- `Promise.any`: fulfills with the first fulfilled result.

### async/await
**Definition:** Readable syntax for Promise-based code.

```js
async function getUser() {
  try {
    return await fetchUser();
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

An async function always returns a Promise.

### Sequential vs parallel

```js
// Sequential
const user = await getUser();
const posts = await getPosts();

// Parallel, if independent
const [user2, posts2] = await Promise.all([
  getUser(),
  getPosts()
]);
```

**Quick revision:** Callback is a passed function; Promise represents a future result; async/await makes Promise code easier to read. Always handle rejections.

---

# 8. Events, Event Loop and Timers

### EventEmitter
**Definition:** Built-in event-listener pattern.

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("userCreated", user => console.log(user.name));
emitter.emit("userCreated", { name: "Aryan" });
```

Methods:
- `on()`: add listener.
- `once()`: run once.
- `emit()`: trigger event.
- `off()`: remove listener.

### Event loop
**Definition:** Mechanism that schedules callbacks and asynchronous work.

High-level phases include timers, pending callbacks, poll, check and close callbacks. Do not assume one simple callback order in every context.

### Timers

```js
const timeout = setTimeout(() => console.log("Once"), 1000);
const interval = setInterval(() => console.log("Repeat"), 2000);

clearTimeout(timeout);
clearInterval(interval);

setImmediate(() => console.log("Check phase"));
process.nextTick(() => console.log("Next tick"));
```

- `setTimeout`: schedules once after a delay.
- `setInterval`: schedules repeatedly.
- `setImmediate`: schedules in the check phase.
- `process.nextTick`: runs before the event loop continues to its next phase; excessive use can starve I/O.

Promise reactions use the microtask queue.

**Quick revision:** EventEmitter handles custom events; event loop coordinates asynchronous callbacks; timers are not exact real-time guarantees.

---

# 9. Buffers and Streams

### Buffer
**Definition:** Fixed-length container for raw bytes.

```js
const buffer = Buffer.from("Hello");
console.log(buffer);
console.log(buffer.toString("utf8"));
```

`Buffer.alloc(size)` initializes memory. Use `Buffer.allocUnsafe()` only when you understand that memory may contain old data until overwritten.

### Stream
**Definition:** Data processed in chunks.

Types:
- Readable: data can be read.
- Writable: data can be written.
- Duplex: readable and writable.
- Transform: modifies data while passing it through.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("input.txt"),
  createWriteStream("copy.txt")
);
```

### Backpressure
**Definition:** Slowing a producer when a consumer cannot keep up.

Streams manage flow so large data does not need to be loaded fully into memory.

**Quick revision:** Buffer stores bytes; streams process chunks; backpressure prevents a fast producer from overwhelming a slow consumer.

---

# 10. HTTP Module

### HTTP
**Definition:** Protocol for client-server communication.

```js
import http from "node:http";

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "Hello Node" }));
});

server.listen(3000, () => console.log("Server on 3000"));
```

### Request properties
- `req.method`
- `req.url`
- `req.headers`

### Response methods
- `res.statusCode`
- `res.setHeader()`
- `res.writeHead()`
- `res.write()`
- `res.end()`

### HTTP methods

| Method | Purpose |
|---|---|
| GET | Read |
| POST | Create or submit |
| PUT | Replace |
| PATCH | Partially update |
| DELETE | Remove |

### Common status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

**Quick revision:** `http.createServer()` creates a server; request contains client information; response sends data back.

---

# 11. Express.js Fundamentals

### Express.js
**Definition:** Minimal web framework for Node.js.

It simplifies routing, middleware and HTTP request handling.

### Install

```bash
npm install express
```

### Basic server

```js
import express from "express";

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Hello Express");
});

app.listen(PORT, () => console.log(`Server running on ${PORT}`));
```

### Send responses

```js
res.send("Hello");
res.json({ message: "Success" });
res.status(201).json({ message: "Created" });
```

### Request properties
- `req.params`: route parameters.
- `req.query`: query string.
- `req.body`: parsed body.
- `req.headers`: headers.
- `req.method`: HTTP method.

### Nodemon
**Definition:** Development tool that restarts Node when files change.

```bash
npm install --save-dev nodemon
```

```json
{
  "scripts": {
    "dev": "nodemon server.js",
    "start": "node server.js"
  }
}
```

**Quick revision:** Express is a Node web framework; `express.json()` parses JSON request bodies; `res.json()` sends JSON.

---

# 12. Express Routing and Middleware

### Routing
**Definition:** Mapping HTTP requests to handler functions.

```js
app.get("/users", (req, res) => res.json([]));
app.post("/users", (req, res) => res.status(201).json(req.body));
```

### Route parameters

```js
app.get("/users/:id", (req, res) => {
  res.json({ id: req.params.id });
});
```

### Query parameters
For `/products?category=books`:

```js
app.get("/products", (req, res) => {
  res.json({ category: req.query.category });
});
```

### Express Router
**Definition:** Modular route handler.

```js
import { Router } from "express";

const router = Router();
router.get("/", (req, res) => res.json([]));
router.get("/:id", (req, res) => res.json({ id: req.params.id }));

export default router;
```

```js
app.use("/api/users", userRouter);
```

### Middleware
**Definition:** Function that runs during the request-response cycle.

```js
function logger(req, res, next) {
  console.log(req.method, req.url);
  next();
}
app.use(logger);
```

Middleware can read or modify request/response, end the response, or call `next()`.

### Middleware types
- Built-in: `express.json()`, `express.static()`.
- Application-level: `app.use()`.
- Router-level: `router.use()`.
- Third-party: CORS, logging packages.
- Error-handling: `(err, req, res, next)`.

### Error middleware

```js
function errorHandler(err, req, res, next) {
  console.error(err);
  res.status(err.statusCode || 500).json({
    message: err.statusCode ? err.message : "Internal server error"
  });
}
app.use(errorHandler);
```

Register error middleware after routes. Middleware order matters.

**Quick revision:** Router organizes endpoints; middleware runs during request handling; error middleware has four parameters.

---

# 13. REST APIs and CRUD

### API
**Definition:** Contract for software communication.

### REST
**Definition:** Architectural style for resource-based HTTP APIs.

### CRUD
Create, Read, Update, Delete.

| Action | Method | Endpoint |
|---|---|---|
| Get all users | GET | `/api/users` |
| Get one user | GET | `/api/users/:id` |
| Create user | POST | `/api/users` |
| Replace user | PUT | `/api/users/:id` |
| Partial update | PATCH | `/api/users/:id` |
| Delete user | DELETE | `/api/users/:id` |

### Basic in-memory CRUD example

```js
import express from "express";

const app = express();
app.use(express.json());

let users = [];
let nextId = 1;

app.get("/api/users", (req, res) => res.json(users));

app.get("/api/users/:id", (req, res) => {
  const user = users.find(u => u.id === Number(req.params.id));
  if (!user) return res.status(404).json({ message: "User not found" });
  res.json(user);
});

app.post("/api/users", (req, res) => {
  const { name, email } = req.body;
  if (!name || !email) {
    return res.status(400).json({ message: "Name and email required" });
  }
  const user = { id: nextId++, name, email };
  users.push(user);
  res.status(201).json(user);
});

app.patch("/api/users/:id", (req, res) => {
  const user = users.find(u => u.id === Number(req.params.id));
  if (!user) return res.status(404).json({ message: "User not found" });
  if (typeof req.body.name === "string") user.name = req.body.name;
  if (typeof req.body.email === "string") user.email = req.body.email;
  res.json(user);
});

app.delete("/api/users/:id", (req, res) => {
  const index = users.findIndex(u => u.id === Number(req.params.id));
  if (index < 0) return res.status(404).json({ message: "User not found" });
  users.splice(index, 1);
  res.status(204).end();
});

app.listen(3000);
```

This is for learning only; data disappears on restart. Production needs persistent storage, validation, authorization and safe update-field allow-lists.

### Pagination, filtering and sorting
- Pagination: `?page=1&limit=10`
- Filtering: `?status=active`
- Sorting: `?sort=createdAt`

Validate query values and allow-list sort fields.

### API versioning
Example: `/api/v1/users`.

### Postman
**Definition:** Tool for sending and testing API requests.

**Quick revision:** REST exposes resources; CRUD maps to create/read/update/delete; validate inputs; paginate large result sets.

---

# 14. MongoDB and Mongoose

### MongoDB
**Definition:** Document-oriented NoSQL database.

MongoDB stores BSON documents in collections.

### SQL vs MongoDB

| SQL | MongoDB |
|---|---|
| Tables | Collections |
| Rows | Documents |
| Columns | Fields |
| Relational model | Document model |

### Database terms
- Database: contains collections.
- Collection: group of documents.
- Document: record with fields.
- `_id`: unique identifier by default.

### Mongoose
**Definition:** ODM library for MongoDB and Node.js.

It provides schemas, models, validation and query helpers.

### Install and connect

```bash
npm install mongoose
```

```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGODB_URI);
console.log("MongoDB connected");
```

Keep the connection string in environment variables.

### Schema and model

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, lowercase: true },
  age: { type: Number, min: 0 }
}, { timestamps: true });

const User = mongoose.model("User", userSchema);
```

`unique` is an index option, not a normal Mongoose validator. Handle duplicate-key errors.

### CRUD operations

```js
// Create
const user = await User.create({ name: "Aryan", email: "aryan@example.com" });

// Read
const users = await User.find();
const oneUser = await User.findById(id);

// Update
const updated = await User.findByIdAndUpdate(
  id,
  { name: "New Name" },
  { new: true, runValidators: true }
);

// Delete
const deleted = await User.findByIdAndDelete(id);
```

Allow-list fields when updating; do not blindly pass the entire request body.

### Validation
Common rules: `required`, `min`, `max`, `minlength`, `maxlength`, `enum`, custom validators.

### Relationships
- Embedding: store related data inside a document.
- Referencing: store another document's ID.

Choose based on access patterns and data lifecycle.

### populate()
**Definition:** Replaces referenced IDs with related documents.

```js
const posts = await Post.find().populate("author");
```

### Index
**Definition:** Data structure that speeds up selected queries.

Indexes use storage and add write overhead. Create them based on query patterns.

### Aggregation
**Definition:** Pipeline for transforming and analyzing documents.

```js
const result = await Order.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$userId", total: { $sum: "$amount" } } }
]);
```

### MongoDB Atlas
**Definition:** Managed cloud MongoDB service.

Configure network access and database users securely.

**Quick revision:** MongoDB stores documents; Mongoose is an ODM; schema defines structure; model performs database operations.

---

# 15. Authentication and Authorization

### Authentication
**Definition:** Verifying who a user is.

### Authorization
**Definition:** Checking what a user can access.

### Typical login flow
1. User submits credentials.
2. Validate input.
3. Find account.
4. Verify password hash.
5. Create a session or token.
6. Verify credentials on later requests.
7. Check permissions before protected actions.

### Password hashing
**Definition:** One-way transformation for password storage.

Never store plain-text passwords. Use a password hashing algorithm such as Argon2id or bcrypt with suitable settings.

```bash
npm install bcrypt
```

```js
import bcrypt from "bcrypt";

const passwordHash = await bcrypt.hash(password, 12);
const isValid = await bcrypt.compare(password, passwordHash);
```

### JWT
**Definition:** Signed token carrying claims.

A signed JWT is not automatically encrypted. Never put passwords or secrets in its payload.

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

Use a strong secret, verify allowed algorithms and validate claims.

### Bearer token middleware

```js
function authenticateToken(req, res, next) {
  const header = req.headers.authorization;
  const token = header?.startsWith("Bearer ") ? header.slice(7) : null;

  if (!token) return res.status(401).json({ message: "Token required" });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ message: "Invalid or expired token" });
  }
}
```

This is a basic example. Production systems also need issuer/audience checks where appropriate, key management and a token revocation/rotation strategy.

### Role-based access control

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

Use after authentication middleware.

### Sessions vs JWT

| Sessions | JWT |
|---|---|
| Server stores session state | Token carries signed claims |
| Easy server-side invalidation | Revocation needs additional design |
| Often uses a session cookie | Often sent as bearer token or cookie |

Neither is automatically more secure; choose based on application requirements.

### Cookies
Browser cookies may use `HttpOnly`, `Secure` and `SameSite`. Cookie authentication must consider CSRF protection.

### Logout
Destroy the server session, or use short-lived access tokens and a refresh-token rotation/revocation strategy.

**Quick revision:** Authentication = identity; authorization = permission; hash passwords; verify JWTs; plan logout and revocation.

---

# 16. Validation, Error Handling and Security

### Validation
**Definition:** Checking data before processing it.

Validate body, params, query strings, files and external inputs.

### Sanitization
**Definition:** Normalizing or cleaning input for safe use.

Validation and sanitization are different. Use context-aware output encoding and safe database APIs.

### Central error handler

```js
app.use((err, req, res, next) => {
  console.error(err);
  const status = err.statusCode || 500;
  res.status(status).json({
    message: status === 500 ? "Internal server error" : err.message
  });
});
```

Do not expose stack traces to clients in production.

### 404 handler

```js
app.use((req, res) => {
  res.status(404).json({ message: "Route not found" });
});
```

Place after valid routes and before error middleware.

### CORS
**Definition:** Browser mechanism controlling cross-origin access.

CORS is not authentication.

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

Use an explicit origin allow-list in production.

### Helmet
**Definition:** Express middleware for security headers.

```bash
npm install helmet
```

```js
import helmet from "helmet";
app.use(helmet());
```

### Rate limiting
**Definition:** Restricting request frequency.

Use especially for login, password reset and expensive endpoints. Configure trusted proxies correctly.

### Common security risks
- SQL/NoSQL injection
- XSS
- CSRF
- Broken access control
- Brute-force attacks
- Unsafe file uploads
- Secret leaks
- Dependency vulnerabilities
- SSRF
- Sensitive data exposure

### Security checklist
- Use HTTPS.
- Validate untrusted input.
- Hash passwords securely.
- Keep secrets outside source code.
- Use least-privilege database access.
- Restrict CORS origins.
- Rate-limit sensitive endpoints.
- Update dependencies.
- Do not return sensitive fields.
- Do not log passwords or tokens.

**Quick revision:** Validate inputs; CORS is not authentication; use HTTPS, Helmet, rate limits and least privilege.

---

# 17. Testing and Debugging

### Testing
**Definition:** Checking software behavior against expectations.

Types:
- Unit: tests a small function or module.
- Integration: tests connected components.
- End-to-end: tests a complete user flow.
- API: tests HTTP endpoints.

### Built-in Node test runner

```js
import test from "node:test";
import assert from "node:assert/strict";

function add(a, b) {
  return a + b;
}

test("adds two numbers", () => {
  assert.equal(add(2, 3), 5);
});
```

Run:

```bash
node --test
```

### Supertest
**Definition:** Library for testing HTTP servers and Express apps.

Install as a development dependency and use it to send requests and assert responses.

### Debugging
- Read the full error message.
- Check the stack trace.
- Add focused logs.
- Use the VS Code debugger.
- Reproduce with a small test.
- Inspect requests safely.

```bash
node --inspect app.js
node --inspect-brk app.js
```

Do not expose the debugger port publicly.

### Logging
Use structured logs and levels such as debug, info, warn and error. Avoid logging credentials and personal data.

**Quick revision:** Unit tests check small units; integration tests check interactions; end-to-end tests check full flows.

---

# 18. Deployment and Production

### Deployment
**Definition:** Releasing an application to an environment.

### Production checklist
- Use a supported Node.js LTS release.
- Set environment variables.
- Secure database credentials.
- Configure HTTPS.
- Add health checks and logs.
- Handle graceful shutdown.
- Set request and resource limits.
- Back up persistent data.
- Monitor errors and performance.

### Start script

```json
{
  "scripts": {
    "start": "node src/server.js"
  }
}
```

```bash
npm start
```

### Port configuration

```js
const PORT = process.env.PORT || 3000;
app.listen(PORT);
```

### Graceful shutdown

```js
const server = app.listen(PORT);

process.on("SIGTERM", () => {
  server.close(() => {
    console.log("HTTP server closed");
    process.exit(0);
  });
});
```

A real app should also close database connections and other resources, with a timeout.

### Reverse proxy
**Definition:** Server that forwards requests to an application server.

### CI/CD
**Definition:** Automated build, test and deployment pipeline.

### Monitoring
Monitor latency, error rate, throughput, CPU, memory, event-loop delay and database performance.

**Quick revision:** Configure secrets externally; use LTS; add monitoring, health checks and graceful shutdown.

---

# 19. Advanced Node.js Concepts

### Worker Threads
**Definition:** Threads for CPU-intensive JavaScript work.

```js
import { Worker } from "node:worker_threads";

const worker = new Worker(new URL("./worker.js", import.meta.url));
worker.on("message", result => console.log(result));
worker.on("error", console.error);
```

### Child Processes
**Definition:** Start and manage another operating-system process.

Common APIs: `spawn`, `exec`, `execFile`, `fork`. Avoid passing untrusted input to shell commands.

### Cluster
**Definition:** Multiple Node.js processes for multiple CPU cores.

### Microservices
**Definition:** Independently deployable services with focused responsibilities.

Benefits include independent deployment and scaling; costs include network failures and distributed-system complexity.

### WebSockets
**Definition:** Persistent, two-way client-server connection.

Useful for chat, notifications and collaboration. Libraries include `ws` and Socket.IO.

### Caching
**Definition:** Temporarily storing reusable data.

Examples: in-memory cache, Redis, HTTP cache and CDN. Define expiry and invalidation rules.

### Message queue
**Definition:** System for asynchronous task delivery.

Useful for emails, reports and background jobs. Design retries, idempotency and dead-letter handling.

### Idempotency
**Definition:** Repeating an operation has the same intended effect.

Useful for payment and retryable operations.

### Transactions
**Definition:** Operations committed or rolled back together.

Use transactions when related database writes must succeed or fail as a unit.

### Connection pooling
**Definition:** Reusing database connections.

Configure pool sizes according to app instances and database limits.

### Memory leak
**Definition:** Memory retained after it is no longer needed.

Common causes: unremoved listeners, unbounded caches, uncleared timers and long-lived references.

### Profiling
Measure CPU, memory and event-loop delay before optimizing.

### Scalability
- Vertical: increase one machine's resources.
- Horizontal: add more instances.
- Stateless services are easier to scale horizontally.

**Quick revision:** Worker threads handle CPU-heavy JavaScript; child processes run separate processes; queues handle background work; profile before optimizing.

---

# 20. Practical Projects

## Project 1: Notes REST API — Beginner
Features:
- Create, read, update and delete notes.
- Express routes and controllers.
- MongoDB and Mongoose.
- Validation and error handling.

Suggested structure:

```text
notes-api/
├── src/
│   ├── config/database.js
│   ├── controllers/noteController.js
│   ├── models/Note.js
│   ├── routes/noteRoutes.js
│   ├── middleware/errorHandler.js
│   └── server.js
├── .env
├── .gitignore
└── package.json
```

## Project 2: User Authentication API — Intermediate
Features:
- Register and login.
- Password hashing.
- Session or JWT authentication.
- Protected profile route.
- Roles and permissions.
- Logout and token/session lifecycle.

## Project 3: Task Manager API — Intermediate
Features:
- User registration and login.
- CRUD tasks.
- Users access only their own tasks.
- Status and priority filters.
- Pagination.
- Validation and tests.

## Project 4: E-commerce Backend — Advanced
Features:
- User and admin roles.
- Products and categories.
- Search and pagination.
- Cart and orders.
- Inventory checks.
- Payment-provider integration.
- Order status and authorization.

Do not store raw payment-card details yourself; use a compliant payment provider.

## Project 5: Real-time Chat — Advanced
Features:
- Authentication.
- WebSocket connection.
- One-to-one and group chat.
- Persistent messages.
- Online status.
- Delivery/read status.
- Room access control.

## Project checklist
- [ ] Define requirements and data model.
- [ ] Create Git repository.
- [ ] Configure environment variables.
- [ ] Connect database.
- [ ] Build routes and controllers.
- [ ] Add validation and error handling.
- [ ] Add authentication/authorization where needed.
- [ ] Test success and failure cases.
- [ ] Write README and API documentation.
- [ ] Deploy and verify.

---

# 21. Node.js Interview Questions

## Beginner

**1. What is Node.js?**  
An open-source, cross-platform JavaScript runtime built on V8.

**2. Is Node.js single-threaded?**  
JavaScript callbacks generally run on one main event-loop thread per isolate, while Node.js also uses OS asynchronous I/O and worker threads for selected work.

**3. What is V8?**  
Google's JavaScript engine that compiles and executes JavaScript.

**4. What is NPM?**  
The package manager and registry commonly used with Node.js.

**5. What is a module?**  
A reusable unit of code that can export functionality.

**6. Node.js vs JavaScript?**  
JavaScript is a language; Node.js is a runtime for executing it outside the browser.

**7. What is package.json?**  
Project metadata, scripts and dependency declarations.

**8. What is package-lock.json?**  
A record of the resolved dependency tree.

**9. What is REPL?**  
An interactive environment for running JavaScript expressions.

**10. What is Express?**  
A minimal web framework for Node.js.

## Intermediate

**11. What is the event loop?**  
The mechanism that coordinates timers, I/O callbacks and asynchronous work.

**12. What is callback hell?**  
Deeply nested callbacks that are difficult to maintain.

**13. What is a Promise?**  
An object representing the eventual result of an asynchronous operation.

**14. What is async/await?**  
Syntax for writing Promise-based code clearly.

**15. What is middleware?**  
A function that runs during the Express request-response cycle.

**16. What is REST?**  
An architectural style for resource-based APIs using HTTP.

**17. What is CORS?**  
A browser-enforced mechanism controlling cross-origin access.

**18. What is JWT?**  
A compact token format that carries signed claims.

**19. Authentication vs authorization?**  
Authentication verifies identity; authorization checks permissions.

**20. What is Mongoose?**  
An ODM that provides schemas and models for MongoDB.

**21. What is Buffer?**  
A container for raw binary data.

**22. What is a Stream?**  
An API for processing data in chunks.

**23. What is EventEmitter?**  
A Node.js class for emitting and listening to named events.

**24. What is Nodemon?**  
A development tool that restarts Node when watched files change.

**25. What is dotenv?**  
A package that loads `.env` values into `process.env`.

## Advanced

**26. process.nextTick vs setImmediate?**  
`process.nextTick` callbacks run before the event loop continues to the next phase; `setImmediate` schedules work in the check phase.

**27. setTimeout vs setInterval?**  
`setTimeout` runs once after a delay; `setInterval` schedules repeated callbacks.

**28. What are worker threads?**  
Threads that can execute JavaScript in parallel, useful for CPU-intensive tasks.

**29. What is clustering?**  
Running multiple Node.js processes to use multiple CPU cores.

**30. What is a child process?**  
A separate operating-system process started by a Node application.

**31. What is backpressure?**  
A flow-control mechanism that prevents a fast producer from overwhelming a slower consumer.

**32. What is a memory leak?**  
Unintended retention of memory that the application no longer needs.

**33. What is caching?**  
Temporarily storing reusable data to reduce repeated work.

**34. What is a microservice?**  
An independently deployable service focused on a business capability.

**35. How do you secure a Node API?**  
Validate input, hash passwords, enforce authorization, use HTTPS, configure CORS, rate-limit sensitive endpoints and protect secrets.

**36. How do you handle Express errors?**  
Use try/catch or async error propagation and centralized error middleware.

**37. How do you improve Node performance?**  
Profile first, avoid blocking the event loop, optimize database queries, stream large data and cache appropriate results.

**38. PUT vs PATCH?**  
PUT generally replaces a resource; PATCH applies a partial update.

**39. SQL vs MongoDB?**  
SQL databases commonly store relational data in tables; MongoDB stores documents in collections.

**40. What is graceful shutdown?**  
Stopping safely by finishing or rejecting in-flight work and closing connections and resources.

## Scenario-based questions

**41. Your API is slow. What do you check?**  
Logs, metrics, database queries, network latency, event-loop delay, external API calls and CPU/memory. Profile before changing code.

**42. How do you protect a private route?**  
Authenticate the request, verify the session/token and check permissions before returning protected data.

**43. How do you prevent duplicate registration?**  
Normalize email, validate it, enforce a unique database index and handle duplicate-key errors.

**44. How do you upload a large file?**  
Use streaming, enforce size/type limits, validate content and store it in suitable object storage where appropriate.

**45. How do you run independent asynchronous tasks together?**  
Use `Promise.all()` when all results are required, or `Promise.allSettled()` when each result should be handled separately.

---

# 22. Quick Revision Checklist

## Node.js Core
- [ ] Runtime, V8 and libuv
- [ ] Event loop
- [ ] CommonJS and ES Modules
- [ ] NPM and package files
- [ ] Core modules
- [ ] File system
- [ ] Callbacks, Promises and async/await
- [ ] Events and timers
- [ ] Buffers and streams
- [ ] HTTP server

## Express.js
- [ ] Express setup
- [ ] Routes and Router
- [ ] Params, query and body
- [ ] Middleware
- [ ] CRUD APIs
- [ ] Error handling
- [ ] CORS and security headers

## MongoDB and Mongoose
- [ ] Database, collection and document
- [ ] Connection setup
- [ ] Schema and model
- [ ] CRUD operations
- [ ] Validation and indexes
- [ ] References and populate
- [ ] Aggregation

## Authentication and Security
- [ ] Password hashing
- [ ] Sessions and JWT
- [ ] Authentication middleware
- [ ] Role-based authorization
- [ ] Cookies and CSRF
- [ ] Input validation
- [ ] Rate limiting
- [ ] Environment variables

## Professional skills
- [ ] Testing and debugging
- [ ] Git and GitHub
- [ ] Deployment
- [ ] Logging and monitoring
- [ ] Graceful shutdown
- [ ] Performance basics
- [ ] Build and deploy at least two APIs

---

# Official Learning Resources

- Node.js API: https://nodejs.org/docs/latest/api/
- Node.js Learn: https://nodejs.org/en/learn
- NPM: https://docs.npmjs.com/
- Express: https://expressjs.com/
- MongoDB Manual: https://www.mongodb.com/docs/manual/
- Mongoose: https://mongoosejs.com/docs/
- MDN JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript

---

# Final Note

Use this handbook as a structured revision reference. Practise each code example, build the projects, test failure cases and explain concepts in your own words. For production work, follow official documentation and current security guidance.
