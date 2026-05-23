# 🧱 MERN Stack Blueprint — Beginner's Complete Guide

> **Purpose:** A personal step-by-step reference for building scalable MERN stack projects from scratch.
> **Stack:** MongoDB · Express.js · React.js · Node.js

---

## 📋 Table of Contents

1. [Pre-Requisites & Software](#1-pre-requisites--software)
2. [Project Folder Structure](#2-project-folder-structure)
3. [Backend Setup](#3-backend-setup)
4. [Useful Middleware Packages](#4-useful-middleware-packages)
5. [MVC Pattern — Routes & Controllers](#5-mvc-pattern--routes--controllers)
6. [HTTP Status Codes Cheat Sheet](#6-http-status-codes-cheat-sheet)
7. [MongoDB Atlas Setup](#7-mongodb-atlas-setup)
8. [Connecting MongoDB with Mongoose](#8-connecting-mongodb-with-mongoose)
9. [Creating a Schema (Model)](#9-creating-a-schema-model)
10. [User Registration & Login API](#10-user-registration--login-api)
11. [Password Hashing with bcryptjs](#11-password-hashing-with-bcryptjs)
12. [JSON Web Token (JWT) Authentication](#12-json-web-token-jwt-authentication)
13. [Auth Middleware](#13-auth-middleware)
14. [Final File Structure](#14-final-file-structure)
15. [Quick Reference — All NPM Packages](#15-quick-reference--all-npm-packages)

---

## 1. Pre-Requisites & Software

### Install Node.js

- Download from: https://nodejs.org → choose **LTS (Long Term Support)**
- Verify installation:

```bash
node -v
npm -v
```

### Required Knowledge

Before starting, make sure you're comfortable with:

- HTML, CSS, JavaScript
- React basics
- How Express works (request/response cycle)
- Basic MongoDB operations

### Database Tools

| Tool            | Purpose                                 | Link                                     |
| --------------- | --------------------------------------- | ---------------------------------------- |
| MongoDB Compass | GUI for local MongoDB                   | https://www.mongodb.com/products/compass |
| MongoDB Atlas   | Free online cloud database (512MB free) | https://cloud.mongodb.com                |

### Recommended VS Code Extensions

| Extension                   | Purpose                       |
| --------------------------- | ----------------------------- |
| Better Icons (vscode-icons) | Better file icon view         |
| Prettier                    | Auto code formatting          |
| Auto Close Tag              | Auto closes HTML/JSX tags     |
| Auto Import                 | Auto-detects and adds imports |
| ES7+ React/Redux/GraphQL    | React snippets                |
| ESLint                      | Highlights syntax mistakes    |

### VS Code Setting to Enable

> Go to **Settings → search "Format on Save" → Enable it**

---

## 2. Project Folder Structure

```
/fullstack
├── client/              ← React frontend
├── config/
│   └── db.js            ← MongoDB connection
├── controllers/
│   ├── testController.js
│   └── userController.js
├── middleware/
│   └── authMiddleware.js ← JWT protection
├── models/
│   └── userModel.js     ← Mongoose schema
├── routes/
│   ├── testRoute.js
│   └── userRoutes.js
├── .env                 ← Secret keys & config
├── server.js            ← Entry point
├── package.json
└── package-lock.json
```

> ⚠️ **Warning:** Never push `.env` to GitHub. Always add it to `.gitignore`.

---

## 3. Backend Setup

### Step 1 — Initialize Project

```bash
mkdir fullstack && cd fullstack
npm init -y
```

### Step 2 — Install Express

```bash
npm i express
```

### Step 3 — Create `server.js`

```js
const express = require("express");
const app = express();

// Middleware — parse incoming JSON
app.use(express.json());

// Test route
app.get("/test", (req, res) => {
  res.status(200).send({ message: "Welcome to the Node server!" });
});

// Start server
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Step 4 — Test in Browser or Postman

```
GET http://localhost:3000/test
```

Download Postman: https://www.postman.com

---

## 4. Useful Middleware Packages

### nodemon — Auto Restart Server

```bash
npm i -g nodemon
```

Add to `package.json`:

```json
"scripts": {
  "server": "nodemon server.js"
}
```

Run with:

```bash
npm run server
```

> 💡 **Tip:** Without nodemon, you must manually stop and restart the server after every change. With nodemon, it restarts automatically.

---

### morgan — Request Logger

```bash
npm i morgan
```

```js
const morgan = require("morgan");
app.use(morgan("dev"));
// Shows: GET /test 200 2.8 ms
```

> 💡 **Tip:** Always use morgan in development to see which routes are being hit and their response time.

---

### dotenv — Environment Variables

```bash
npm i dotenv
```

Create a `.env` file:

```
PORT=8000
MONGO_URL=your_mongodb_url
JWT_SECRET_KEY=your_secret_key
```

In `server.js` (must be at the very top):

```js
const dotenv = require("dotenv");
dotenv.config();

const PORT = process.env.PORT || 8000;
```

> ⚠️ **Warning:** Any change to `.env` or `package.json` requires a **manual server restart** — nodemon does not watch `.env` by default.

---

### colors — Colorful Terminal Output

```bash
npm i colors
```

```js
const colors = require("colors");
console.log("Server running".bgMagenta);
console.log("Connected to MongoDB".bgGreen);
```

---

### cors — Allow Cross-Origin Requests

```bash
npm i cors
```

```js
const cors = require("cors");
app.use(cors());
```

> 💡 **What is CORS?** When your React frontend (running on port 3000) calls your Express backend (running on port 8000), the browser blocks it by default. The `cors` package allows this cross-origin communication.
>
> ⚠️ **Tip for Production:** Don't use `app.use(cors())` blindly in production — configure allowed origins:
>
> ```js
> app.use(cors({ origin: "https://yourfrontend.com" }));
> ```

---

## 5. MVC Pattern — Routes & Controllers

**MVC = Model · View · Controller**

| Layer      | Role                      | Where              |
| ---------- | ------------------------- | ------------------ |
| Model      | Database schema & queries | `/models/`         |
| View       | Frontend / client         | `/client/` (React) |
| Controller | Logic & API handling      | `/controllers/`    |
| Router     | URL mapping               | `/routes/`         |

### Flow (always follow this order):

```
Request → server.js → routes → controller → (model if DB needed) → response
```

---

### Step 1 — Create a Route File

`/routes/testRoute.js`

```js
const express = require("express");
const router = express.Router();
const { testingController } = require("../controllers/testController");

// Routes
router.get("/", testingController);

module.exports = router;
```

---

### Step 2 — Create a Controller File

`/controllers/testController.js`

```js
const testingController = (req, res) => {
  res.status(200).send({
    success: true,
    message: "Response from MVC pattern",
  });
};

module.exports = { testingController };
```

> 💡 **Tip:** Use `module.exports = { func1, func2 }` (with curly braces) when exporting **multiple** functions. Use `module.exports = func` (without curly braces) when exporting only **one** function.

---

### Step 3 — Register Route in `server.js`

```js
app.use("/api/v1/test", require("./routes/testRoute"));
```

Test URL:

```
GET http://localhost:8000/api/v1/test
```

> 💡 **Adding More Routes Under the Same Base URL:**
> If you define `app.use('/api/v1/test', require('./routes/testRoute'))`, then inside `testRoute.js` you add sub-paths:
>
> ```js
> router.get('/', ...)         // → /api/v1/test/
> router.get('/all', ...)      // → /api/v1/test/all
> router.delete('/:id', ...)   // → /api/v1/test/:id
> ```

---

## 6. HTTP Status Codes Cheat Sheet

| Code  | Meaning               | When to Use                                    |
| ----- | --------------------- | ---------------------------------------------- |
| `200` | OK                    | Successful GET / general success               |
| `201` | Created               | User registered, record saved                  |
| `400` | Bad Request           | Missing or malformed request data              |
| `401` | Unauthorized          | Wrong password, invalid/missing token          |
| `403` | Forbidden             | Authenticated but not allowed (e.g. not admin) |
| `404` | Not Found             | User/resource doesn't exist                    |
| `409` | Conflict              | Duplicate entry (e.g. email already exists)    |
| `422` | Unprocessable Entity  | Validation failed                              |
| `500` | Internal Server Error | Unexpected server/database crash               |

> ⚠️ **Common Mistake:** Many beginners use `500` for everything. Try to return the **correct status code** — it makes debugging and frontend error handling much easier.

---

## 7. MongoDB Atlas Setup

1. Go to https://cloud.mongodb.com → Create a free account
2. Create a **free cluster** (M0 — 512MB free storage)
3. Under **Database Access** → Add a database user (username + password)
4. Under **Network Access** → Add IP Address
   - For development: click **"Allow Access from Anywhere"** → `0.0.0.0/0`
   - For production: whitelist only your server IP
5. Click **Connect** → **Compass** (for GUI) or **Drivers** (for your app)
6. Copy the connection string — it looks like:

```
mongodb+srv://<username>:<password>@cluster0.abc123.mongodb.net/<dbname>?retryWrites=true&w=majority
```

7. Paste it in your `.env`:

```
MONGO_URL=mongodb+srv://youruser:yourpass@cluster0.abc.mongodb.net/mydb
```

> 💡 **Tip:** Use **MongoDB Compass** to visually browse your database — install from https://www.mongodb.com/products/compass and paste the same connection string.

---

## 8. Connecting MongoDB with Mongoose

```bash
npm i mongoose
```

Create `/config/db.js`:

```js
const mongoose = require("mongoose");
const colors = require("colors");

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URL);
    console.log(`Connected to MongoDB: ${mongoose.connection.host}`.bgGreen);
  } catch (error) {
    console.log(`MongoDB Error: ${error}`.bgRed);
    process.exit(1); // Stop server if DB fails
  }
};

module.exports = connectDB;
```

In `server.js`, import and call it **after** dotenv config:

```js
const dotenv = require("dotenv");
dotenv.config();

const connectDB = require("./config/db");
connectDB();
```

> ⚠️ **Warning:** Always call `dotenv.config()` **before** `connectDB()`, otherwise `process.env.MONGO_URL` will be undefined.

---

## 9. Creating a Schema (Model)

Create `/models/userModel.js`:

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    username: {
      type: String,
      required: [true, "Username is required"],
    },
    email: {
      type: String,
      required: [true, "Email is required"],
      unique: true,
    },
    password: {
      type: String,
      required: [true, "Password is required"],
    },
  },
  { timestamps: true }, // adds createdAt and updatedAt automatically
);

const userModel = mongoose.model("users", userSchema);

module.exports = userModel;
```

> 💡 **What does `timestamps: true` do?** It automatically adds two fields to every document: `createdAt` and `updatedAt`. You never need to set them manually.

---

## 10. User Registration & Login API

### Step 1 — Create User Routes

`/routes/userRoutes.js`

```js
const express = require("express");
const router = express.Router();
const {
  registerController,
  loginController,
} = require("../controllers/userController");

// REGISTER || POST
router.post("/register", registerController);

// LOGIN || POST
router.post("/login", loginController);

module.exports = router;
```

### Step 2 — Register Route in `server.js`

```js
app.use("/api/v1/user", require("./routes/userRoutes"));
```

### Step 3 — Create User Controller (basic, without hashing yet)

`/controllers/userController.js`

```js
const userModel = require("../models/userModel");

const registerController = async (req, res) => {
  try {
    const { username, email, password } = req.body;

    // Validation
    if (!username || !email || !password) {
      return res.status(400).send({
        success: false,
        message: "Please provide all fields",
      });
    }

    // Check if user already exists
    const existingUser = await userModel.findOne({ email });
    if (existingUser) {
      return res.status(409).send({
        success: false,
        message: "User already exists with this email",
      });
    }

    // Save user
    const newUser = new userModel({ username, email, password });
    await newUser.save();

    res.status(201).send({
      success: true,
      message: "User registered successfully",
    });
  } catch (error) {
    console.log(error);
    res
      .status(500)
      .send({ success: false, message: "Register API Error", error });
  }
};
```

### Test in Postman

```
POST http://localhost:8000/api/v1/user/register
Body → raw → JSON:
{
  "username": "azan",
  "email": "azan@example.com",
  "password": "123456"
}
```

---

## 11. Password Hashing with bcryptjs

> ⚠️ **Never store plain text passwords in the database.** Always hash them.

```bash
npm i bcryptjs
```

**How hashing works:**

- `bcrypt.genSalt(10)` — generates a "salt" (random noise added to the password before hashing). The number `10` is the **cost factor** — higher = slower but more secure. `10` is the standard for most apps.
- `bcrypt.hash(password, salt)` — creates the irreversible hash
- `bcrypt.compare(plainText, hashedPassword)` — returns `true` or `false`

---

## 12. JSON Web Token (JWT) Authentication

```bash
npm i jsonwebtoken
```

Add to `.env`:

```
JWT_SECRET_KEY=your_very_long_random_secret_string
```

**What is JWT?**
A JWT (JSON Web Token) is a compact, signed token sent to the client after login. The client sends it back with future requests to prove identity — no need to store sessions on the server.

**Pros:**

- Stateless — no server-side session storage
- Works across multiple servers (scalable)
- Self-contained — carries user info (id, role, etc.)

**Cons:**

- Cannot be invalidated before expiry (unless you build a blocklist)
- If stolen, attacker has access until expiry
- Keep `JWT_SECRET_KEY` very secret and long

---

### Final `userController.js` (with bcrypt + JWT)

```js
const userModel = require("../models/userModel");
const bcrypt = require("bcryptjs");
const JWT = require("jsonwebtoken");

// REGISTER
const registerController = async (req, res) => {
  try {
    const { username, email, password } = req.body;

    // Validation
    if (!username || !email || !password) {
      return res
        .status(400)
        .send({ success: false, message: "Please provide all fields" });
    }

    // Check existing user
    const existingUser = await userModel.findOne({ email });
    if (existingUser) {
      return res
        .status(409)
        .send({ success: false, message: "User already exists" });
    }

    // Hash password
    const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(password, salt);

    // Save user
    const newUser = new userModel({
      username,
      email,
      password: hashedPassword,
    });
    await newUser.save();

    res
      .status(201)
      .send({ success: true, message: "User registered successfully" });
  } catch (error) {
    console.log(error);
    res
      .status(500)
      .send({ success: false, message: "Register API Error", error });
  }
};

// LOGIN
const loginController = async (req, res) => {
  try {
    const { email, password } = req.body;

    // Find user
    const user = await userModel.findOne({ email });
    if (!user) {
      return res
        .status(404)
        .send({ success: false, message: "Invalid email or password" });
    }

    // Compare password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res
        .status(401)
        .send({ success: false, message: "Invalid credentials" });
    }

    // Generate token
    const token = await JWT.sign({ id: user._id }, process.env.JWT_SECRET_KEY, {
      expiresIn: "1d",
    });

    res.status(200).send({
      success: true,
      message: "Login successful",
      token,
      user: {
        id: user._id,
        email: user.email,
        username: user.username,
      },
    });
  } catch (error) {
    console.log(error);
    res.status(500).send({ success: false, message: "Login API Error", error });
  }
};

module.exports = { registerController, loginController };
```

### Test Login in Postman

```
POST http://localhost:8000/api/v1/user/login
Body → raw → JSON:
{
  "email": "azan@example.com",
  "password": "123456"
}
```

You'll get a `token` back. **Save this token** — you'll need it for protected routes.

---

## 13. Auth Middleware

This middleware **protects routes** — only logged-in users with a valid JWT can access them.

Create `/middleware/authMiddleware.js`:

```js
const JWT = require("jsonwebtoken");

module.exports = async (req, res, next) => {
  try {
    // Token comes in header as: "Bearer <token>"
    const token = req.headers["authorization"].split(" ")[1];

    JWT.verify(token, process.env.JWT_SECRET_KEY, (err, decode) => {
      if (err) {
        return res
          .status(401)
          .send({ success: false, message: "Unauthorized user" });
      } else {
        if (!req.body) req.body = {};
        req.body.id = decode.id; // attach user id to request body
        next(); // pass to next middleware or controller
      }
    });
  } catch (error) {
    console.log(error);
    res
      .status(400)
      .send({ success: false, message: "Auth token required", error });
  }
};
```

### How to Use It on a Route

```js
const authMiddleware = require("../middleware/authMiddleware");

// Only logged-in users can access this
router.get("/profile", authMiddleware, profileController);
```

### How to Send Token in Postman

```
Headers tab:
Key:   Authorization
Value: Bearer <paste_your_token_here>
```

> 💡 **What is `next()`?** In Express middleware, `next()` means "I'm done, pass control to the next function in the chain." Without calling `next()`, the request will hang forever.

---

## 14. Final File Structure

```
/fullstack
├── client/                    ← React app (create with: npx create-react-app client)
├── config/
│   └── db.js                  ← MongoDB connection via mongoose
├── controllers/
│   ├── testController.js      ← Test route logic
│   └── userController.js      ← Register & Login logic
├── middleware/
│   └── authMiddleware.js      ← JWT token verification
├── models/
│   └── userModel.js           ← User schema (username, email, password)
├── routes/
│   ├── testRoute.js           ← /api/v1/test
│   └── userRoutes.js          ← /api/v1/user/register & /login
├── .env                       ← PORT, MONGO_URL, JWT_SECRET_KEY
├── .gitignore                 ← node_modules, .env
├── server.js                  ← Entry point
├── package.json
└── package-lock.json
```

### Final `server.js`

```js
const express = require("express");
const dotenv = require("dotenv");
const colors = require("colors");
const morgan = require("morgan");
const cors = require("cors");
const connectDB = require("./config/db");

// Load env vars
dotenv.config();

// Connect DB
connectDB();

const app = express();

// Middleware
app.use(cors());
app.use(express.json());
app.use(morgan("dev"));

// Routes
app.use("/api/v1/test", require("./routes/testRoute"));
app.use("/api/v1/user", require("./routes/userRoutes"));

// Start server
const PORT = process.env.PORT || 8000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`.bgMagenta);
});
```

---

## 15. Quick Reference — All NPM Packages

```bash
# Core
npm i express mongoose dotenv

# Middleware & utilities
npm i cors morgan colors

# Security & auth
npm i bcryptjs jsonwebtoken

# Dev tools
npm i -g nodemon
```

| Package        | Purpose                              |
| -------------- | ------------------------------------ |
| `express`      | Web framework                        |
| `mongoose`     | MongoDB ODM (schema + queries)       |
| `dotenv`       | Load `.env` variables                |
| `cors`         | Allow frontend-backend communication |
| `morgan`       | HTTP request logger                  |
| `colors`       | Colorize terminal output             |
| `bcryptjs`     | Hash & compare passwords             |
| `jsonwebtoken` | Create & verify JWT tokens           |
| `nodemon`      | Auto-restart server on file changes  |

---

> ✅ **You're now ready to build any scalable MERN backend!**
> Next steps: Set up your React client, connect it with Axios, and implement protected routes on the frontend using the JWT token stored in `localStorage`.
