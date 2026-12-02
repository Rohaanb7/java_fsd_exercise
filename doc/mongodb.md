# MongoDB Architecture & Full-Stack Implementation Guide — FSD-19 (Meeting Scheduling Management System)

> **Assignment ID:** FSD-19 | **Duration:** 3 Hours | **User Roles:** `ORGANIZER`, `PARTICIPANT`  
> **Critical Business Rule:** A participant must **never** be scheduled for overlapping meetings. Any scheduling attempt that creates a time conflict must be rejected.

---

## 1. What You Will Be Working On (Scope & Checklist)

This document breaks down everything you need to build and configure for **FSD-19**, with a deep focus on **MongoDB schema design, indexing, conflict detection queries, API-to-database integration, RBAC enforcement, and deployment**.

### Core Deliverables
1. **MongoDB Database Layer (Atlas / Local + Mongoose ODM)**
   - Persistent `users` and `meetings` collections (zero in-memory/hardcoded arrays).
   - Proper schema validation, unique constraints, references (`ObjectId`), and compound indexes.
2. **Authentication & Role-Based Access Control (JWT + RBAC)**
   - User registration & login (`ORGANIZER` and `PARTICIPANT`) with `bcrypt` password hashing.
   - JWT middleware protecting **all** backend meeting/user endpoints.
   - Strict role middleware (`401 Unauthorized` if no/invalid token, `403 Forbidden` if wrong role).
3. **Meeting Creation & Participant Assignment Engine**
   - `ORGANIZER` creates meetings with a date and time range (`startTime` < `endTime`).
   - `ORGANIZER` assigns one or more `PARTICIPANT` users to a meeting.
   - `ORGANIZER` views all scheduled meetings in real time from MongoDB.
   - `PARTICIPANT` views **only** meetings they are invited to.
4. **Time-Conflict Detection (Critical Evaluation Criterion)**
   - Every meeting creation (with initial participants) and every participant assignment checks MongoDB for overlapping time intervals for each target participant.
   - Conflicting requests are rejected with `409 Conflict` and a clear error message naming the conflicting participant and meeting.
5. **Frontend Application (React / Vite or Next.js)**
   - Login & Registration pages.
   - Role-protected dashboards for `ORGANIZER` and `PARTICIPANT`.
   - Clean error display when the backend returns a `409 Conflict` or `403 Forbidden`.
6. **GitHub Repository, Live Deployment & `README.md`**
   - Clean `frontend/` + `backend/` + `doc/` structure, meaningful commits, live URLs connected to MongoDB Atlas, and complete `README.md`.

---

## 2. Recommended Tech Stack & Project Structure

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Database** | MongoDB (MongoDB Atlas M0 Free Tier for live; Local/Compass for dev) | Persistent document storage |
| **ODM** | Mongoose (`mongoose`) | Schema validation, ObjectId refs, queries, indexes |
| **Backend** | Node.js + Express (`express`, `cors`, `dotenv`) | REST APIs, middleware, error handling |
| **Auth & Security** | `jsonwebtoken`, `bcryptjs` | JWT auth & hashed password storage |
| **Frontend** | React (Vite) + Axios + React Router | Role-based dashboards & forms |
| **Hosting** | Render / Railway (Backend) + Vercel / Netlify (Frontend) + MongoDB Atlas (DB) | Live deployment |

### Recommended Folder Structure

```text
meeting-scheduling-system/
├── doc/
│   └── mongodb.md                  # This detailed MongoDB & implementation guide
├── backend/
│   ├── config/
│   │   └── db.js                   # MongoDB connection setup
│   ├── models/
│   │   ├── User.js                 # User schema (ORGANIZER / PARTICIPANT)
│   │   └── Meeting.js              # Meeting schema + indexes + validation
│   ├── middleware/
│   │   ├── authMiddleware.js       # JWT verification (401)
│   │   └── roleMiddleware.js       # Role enforcement (403)
│   ├── controllers/
│   │   ├── authController.js       # Register, Login, Me
│   │   ├── userController.js       # List participants for assignment
│   │   └── meetingController.js    # Create, List, Assign Participants + Conflict Check
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   └── meetingRoutes.js
│   ├── utils/
│   │   └── conflictChecker.js      # Reusable MongoDB overlap query helper
│   ├── .env.example                # Template for env vars (commit this)
│   ├── .env                        # Actual secrets (NEVER commit this!)
│   ├── server.js                   # Express app entry point
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── api/axios.js            # Axios instance attaching Bearer JWT
│   │   ├── context/AuthContext.jsx # Stores user & token in localStorage/state
│   │   ├── components/
│   │   │   └── ProtectedRoute.jsx  # Enforces login & role on frontend views
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── OrganizerDashboard.jsx
│   │   │   └── ParticipantDashboard.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
├── .gitignore
└── README.md                       # Mandatory submission documentation
```

---

## 3. Environment Variables & MongoDB Connection Setup

The assignment **mandates** using environment variables for sensitive configuration. Never hardcode your MongoDB URI or JWT secret in source code.

### `backend/.env` (Local) & Hosting Dashboard (Production)

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/meeting_scheduler?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_64_char_secret_string
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

> **Important:** Add `.env` and `node_modules/` to `.gitignore` before your first commit. Commit `.env.example` with placeholder values so evaluators know what variables are required.

### `backend/config/db.js`

```js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    if (!process.env.MONGODB_URI) {
      throw new Error('MONGODB_URI is not defined in environment variables');
    }

    const conn = await mongoose.connect(process.env.MONGODB_URI);
    console.log(`MongoDB Connected: ${conn.connection.host}`);
  } catch (error) {
    console.error(`MongoDB Connection Error: ${error.message}`);
    process.exit(1); // Fail fast if DB cannot connect
  }
};

module.exports = connectDB;
```

---

## 4. MongoDB Database & Schema Design

### Architectural Choice: Two Collections (`users` + `meetings`)

In MongoDB, you have two ways to model meeting-to-participant assignments:
1. **Embedded Participant References Array inside `meetings` (Recommended for FSD-19):**
   - Each `Meeting` document stores `organizerId: ObjectId` and `participants: [ObjectId]`.
   - **Why it fits FSD-19:**
     - Assigning participants updates a single `Meeting` document atomically (`$addToSet`).
     - Conflict checking is a **single indexed query** on `meetings`: find any meeting where `participants` matches any target user AND time ranges overlap.
     - Listing meetings for an organizer or a participant is also a **single query** (`Meeting.find({})` vs `Meeting.find({ participants: userId })`) with `.populate('organizerId participants', 'name email role')`.
2. **Separate Junction Collection (`meetingParticipants`):**
   - Only needed if each participant RSVP has lots of per-user metadata (attendance status, notes, check-in timestamps) or thousands of participants per meeting. Not required here, and adds extra `$lookup` / multiple queries.

---

### Collection 1: `users` (`backend/models/User.js`)

Stores both `ORGANIZER` and `PARTICIPANT` accounts in one collection differentiated by `role`.

#### Schema Fields
| Field | Type | Constraints / Options | Description |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Auto-generated | Unique user identifier |
| `name` | `String` | Required, trimmed, min 2 chars | Display name shown in participant dropdowns & lists |
| `email` | `String` | Required, **unique**, lowercase, trimmed | Login identifier |
| `password` | `String` | Required, min 6 chars, `select: false` | Bcrypt-hashed password (never returned in queries by default) |
| `role` | `String` | Required, `enum: ['ORGANIZER', 'PARTICIPANT']` | Controls API & frontend permissions |
| `createdAt` | `Date` | Auto (`timestamps: true`) | Account creation time |
| `updatedAt` | `Date` | Auto (`timestamps: true`) | Last update time |

#### Indexes on `users`
- `{ email: 1 }` (`unique: true`) — fast login lookup and duplicate-email prevention.
- `{ role: 1 }` — fast lookup when the organizer fetches all `PARTICIPANT` users to assign to a meeting.

#### Mongoose Implementation (`backend/models/User.js`)

```js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, 'Name is required'],
      trim: true,
      minlength: [2, 'Name must be at least 2 characters'],
      maxlength: [100, 'Name cannot exceed 100 characters'],
    },
    email: {
      type: String,
      required: [true, 'Email is required'],
      unique: true,
      lowercase: true,
      trim: true,
      match: [/^\S+@\S+\.\S+$/, 'Please provide a valid email address'],
    },
    password: {
      type: String,
      required: [true, 'Password is required'],
      minlength: [6, 'Password must be at least 6 characters'],
      select: false, // Excluded from query results unless explicitly requested
    },
    role: {
      type: String,
      required: [true, 'Role is required'],
      enum: {
        values: ['ORGANIZER', 'PARTICIPANT'],
        message: 'Role must be either ORGANIZER or PARTICIPANT',
      },
    },
  },
  { timestamps: true }
);

userSchema.index({ role: 1 });

// Hash password before saving
userSchema.pre('save', async function () {
  if (!this.isModified('password')) return;
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
});

// Compare candidate password with stored hash
userSchema.methods.comparePassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

---

### Collection 2: `meetings` (`backend/models/Meeting.js`)

Stores scheduled meetings, their time intervals, the creating organizer, and assigned participants.

#### Crucial Design Decision: Store `startTime` and `endTime` as BSON `Date` (UTC)
Do **not** store date and time as separate string fields like `date: "2026-12-03"`, `start: "09:30"`, `end: "10:30"`.
- String comparisons break on timezones, 12h/24h formatting, and midnight-crossing meetings.
- Storing full ISO-8601 UTC `Date` objects (`2026-12-03T09:30:00.000Z`) allows MongoDB to use **B-tree range indexes** (`$lt`, `$gt`) directly and reliably.
- On the frontend, combine the user's date + start time + end time inputs into ISO strings (``new Date(`${date}T${startTime}`).toISOString()``) before sending to the API.

#### Schema Fields
| Field | Type | Constraints / Options | Description |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Auto-generated | Unique meeting identifier |
| `title` | `String` | Required, trimmed | Meeting subject/title |
| `description` | `String` | Optional, trimmed, default `''` | Optional agenda/notes |
| `startTime` | `Date` | Required | Meeting start timestamp (UTC) |
| `endTime` | `Date` | Required, must be `> startTime` | Meeting end timestamp (UTC) |
| `organizerId` | `ObjectId` | Ref `'User'`, required | The `ORGANIZER` who created the meeting |
| `participants` | `[ObjectId]` | Ref `'User'`, default `[]` | Array of assigned `PARTICIPANT` user IDs |
| `createdAt` | `Date` | Auto (`timestamps: true`) | Creation timestamp |
| `updatedAt` | `Date` | Auto (`timestamps: true`) | Update timestamp |

#### Indexes on `meetings`
1. `{ participants: 1, startTime: 1, endTime: 1 }`
   - **Multikey + Compound Index** — optimizes both:
     - Conflict detection queries (`participants: { $in: [...] }, startTime: { $lt: end }, endTime: { $gt: start }`)
     - Participant dashboard queries (`Meeting.find({ participants: userId }).sort({ startTime: 1 })`)
2. `{ organizerId: 1, startTime: 1 }`
   - Optimizes organizer queries sorted chronologically.
3. `{ startTime: 1 }`
   - Optimizes `ORGANIZER` "view all scheduled meetings" sorted by start time.

#### Mongoose Implementation (`backend/models/Meeting.js`)

```js
const mongoose = require('mongoose');

const meetingSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: [true, 'Meeting title is required'],
      trim: true,
      maxlength: [200, 'Title cannot exceed 200 characters'],
    },
    description: {
      type: String,
      trim: true,
      default: '',
      maxlength: [1000, 'Description cannot exceed 1000 characters'],
    },
    startTime: {
      type: Date,
      required: [true, 'Start time is required'],
    },
    endTime: {
      type: Date,
      required: [true, 'End time is required'],
      validate: {
        validator: function (value) {
          // Ensure endTime is strictly after startTime
          return this.startTime && value > this.startTime;
        },
        message: 'End time must be strictly after start time',
      },
    },
    organizerId: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User',
      required: [true, 'Organizer ID is required'],
    },
    participants: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
      },
    ],
  },
  { timestamps: true }
);

// Compound multikey index for fast conflict checks & participant lookups
meetingSchema.index({ participants: 1, startTime: 1, endTime: 1 });
meetingSchema.index({ organizerId: 1, startTime: 1 });
meetingSchema.index({ startTime: 1 });

module.exports = mongoose.model('Meeting', meetingSchema);
```

---

## 5. Critical Business Rule: Conflict Detection Logic (Deep Dive)

> **Rule:** *"A participant must not be scheduled for overlapping meetings. Any scheduling attempt that creates a time conflict for a participant must be rejected."*

### 5.1 Mathematical Overlap Formula

Given an existing meeting interval $[S_{\text{existing}}, E_{\text{existing}})$ and a proposed meeting interval $[S_{\text{new}}, E_{\text{new}})$, the two meetings **overlap** if and only if:

$$S_{\text{existing}} < E_{\text{new}} \quad \text{AND} \quad E_{\text{existing}} > S_{\text{new}}$$

### 5.2 Visual Verification of All Cases

Assume an existing meeting for Alice is **10:00 – 11:00**.

| Proposed Meeting | $S_{\text{existing}} < E_{\text{new}}$ | $E_{\text{existing}} > S_{\text{new}}$ | Conflict? | Reason |
| :--- | :--- | :--- | :--- | :--- |
| **09:00 – 10:00** (Back-to-back before) | `10:00 < 10:00` (**False**) | `11:00 > 09:00` (True) | **NO** | Ends exactly when existing starts |
| **11:00 – 12:00** (Back-to-back after) | `10:00 < 12:00` (True) | `11:00 > 11:00` (**False**) | **NO** | Starts exactly when existing ends |
| **09:30 – 10:30** (Overlap start) | `10:00 < 10:30` (True) | `11:00 > 09:30` (True) | **YES** | Partial overlap |
| **10:30 – 11:30** (Overlap end) | `10:00 < 11:30` (True) | `11:00 > 10:30` (True) | **YES** | Partial overlap |
| **10:15 – 10:45** (Contained inside) | `10:00 < 10:45` (True) | `11:00 > 10:15` (True) | **YES** | Completely inside existing |
| **09:00 – 12:00** (Wraps around) | `10:00 < 12:00` (True) | `11:00 > 09:00` (True) | **YES** | Completely encloses existing |
| **10:00 – 11:00** (Exact match) | `10:00 < 11:00` (True) | `11:00 > 10:00` (True) | **YES** | Identical time slot |

Using strict `<` and `>` handles **every** overlap case with one condition while permitting back-to-back meetings!

### 5.3 MongoDB Query & Reusable Helper (`backend/utils/conflictChecker.js`)

```js
const Meeting = require('../models/Meeting');

/**
 * Checks if any participant in `participantIds` already has a meeting overlapping [startTime, endTime).
 * @param {Object} params
 * @param {Array<string|ObjectId>} params.participantIds - Participant user IDs to check
 * @param {Date} params.startTime - Proposed start time (UTC Date)
 * @param {Date} params.endTime - Proposed end time (UTC Date)
 * @param {string|ObjectId|null} params.excludeMeetingId - Optional meeting ID to exclude (when updating/assigning to an existing meeting)
 * @returns {Promise<Array>} Detailed list of conflicts, empty if none
 */
async function findParticipantConflicts({
  participantIds,
  startTime,
  endTime,
  excludeMeetingId = null,
}) {
  if (!participantIds || participantIds.length === 0) {
    return [];
  }

  const query = {
    participants: { $in: participantIds },
    startTime: { $lt: endTime },
    endTime: { $gt: startTime },
  };

  if (excludeMeetingId) {
    query._id = { $ne: excludeMeetingId };
  }

  const conflictingMeetings = await Meeting.find(query)
    .populate('participants', 'name email')
    .select('title startTime endTime participants');

  if (conflictingMeetings.length === 0) {
    return [];
  }

  // Build readable conflict details per overlapping participant
  const targetIdSet = new Set(participantIds.map((id) => id.toString()));
  const conflicts = [];

  for (const meeting of conflictingMeetings) {
    for (const participant of meeting.participants) {
      if (targetIdSet.has(participant._id.toString())) {
        conflicts.push({
          participantId: participant._id,
          participantName: participant.name,
          participantEmail: participant.email,
          conflictingMeetingId: meeting._id,
          conflictingMeetingTitle: meeting.title,
          startTime: meeting.startTime,
          endTime: meeting.endTime,
        });
      }
    }
  }

  return conflicts;
}

module.exports = { findParticipantConflicts };
```

### 5.4 Edge Cases You Must Validate in the Controller
1. **Invalid IDs / Non-existent Users / Assigning an `ORGANIZER` as a `PARTICIPANT`:**
   - Before adding `participantIds`, verify in MongoDB:
     ```js
     const validParticipants = await User.find({
       _id: { $in: uniqueParticipantIds },
       role: 'PARTICIPANT',
     }).select('_id');
     ```
   - If `validParticipants.length !== uniqueParticipantIds.length`, reject with `400 Bad Request` (`"One or more selected users are invalid or not PARTICIPANT accounts"`).
2. **Duplicate Participant IDs in the Request or Already Assigned:**
   - Deduplicate incoming IDs with `[...new Set(participantIds.map(String))]`.
   - Use MongoDB `$addToSet: { participants: { $each: uniqueParticipantIds } }` when assigning to an existing meeting so the same participant isn't added twice.
3. **Invalid Time Range:**
   - Ensure `new Date(startTime)` and `new Date(endTime)` are valid dates and `endTime > startTime`. Reject otherwise with `400 Bad Request`.
4. **All-or-Nothing Rejection:**
   - If creating/updating a meeting with 3 participants `[A, B, C]` and **only B** has a conflict, reject the **entire request** with `409 Conflict` so the database never ends up in a partial state.
5. **Race Condition Awareness (MongoDB Transactions — Optional Bonus):**
   - If using MongoDB Atlas (which runs as a replica set), you can wrap the conflict check + save/update in a `mongoose.startSession()` transaction for strict serializability under concurrent requests. Note that standalone single-node local MongoDB does not support multi-document transactions unless configured as a replica set, so keep the standard query reliable first and only add transactions if using Atlas/replica set.

---

## 6. Authentication & Role-Based Access Control (RBAC)

### Permission Matrix

| Capability | `ORGANIZER` | `PARTICIPANT` | Unauthenticated |
| :--- | :---: | :---: | :---: |
| Register & Login | Yes | Yes | Yes (Public) |
| Create a meeting | **Yes** | No (`403`) | No (`401`) |
| Add/assign participants to a meeting | **Yes** | No (`403`) | No (`401`) |
| View all scheduled meetings | **Yes** | No (`403`) | No (`401`) |
| View list of available participants (for assignment) | **Yes** | No (`403`) | No (`401`) |
| View meetings they are invited to | Yes (or all) | **Yes** | No (`401`) |

### Middleware Implementation

#### `backend/middleware/authMiddleware.js`
```js
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const protect = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ message: 'Not authorized, token missing' });
    }

    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    // Fetch fresh user from MongoDB so deleted/changed roles are respected
    const user = await User.findById(decoded.userId).select('-password');
    if (!user) {
      return res.status(401).json({ message: 'Not authorized, user no longer exists' });
    }

    req.user = user;
    next();
  } catch (error) {
    return res.status(401).json({ message: 'Not authorized, invalid or expired token' });
  }
};

module.exports = { protect };
```

#### `backend/middleware/roleMiddleware.js`
```js
const authorizeRoles = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user || !allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: `Access denied. Required role: ${allowedRoles.join(' or ')}`,
      });
    }
    next();
  };
};

module.exports = { authorizeRoles };
```

---

## 7. Complete Backend API & MongoDB Operations Reference

All `/api/users` and `/api/meetings` routes must use `protect` middleware.

### 7.1 Auth Endpoints (`/api/auth`)

| Method & Route | Access | Request Body | MongoDB Operation | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `POST /api/auth/register` | Public | `{ name, email, password, role }` | `User.findOne({ email })` -> `User.create(...)` | `201` `{ token, user }`, `400` validation error, `409` email exists |
| `POST /api/auth/login` | Public | `{ email, password }` | `User.findOne({ email }).select('+password')` -> `comparePassword` | `200` `{ token, user }`, `401` invalid credentials |
| `GET /api/auth/me` | Authenticated | — | Returns `req.user` (already loaded from MongoDB) | `200` `{ user }`, `401` |

### 7.2 User Endpoints (`/api/users`)

| Method & Route | Access | Purpose | MongoDB Operation | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api/users/participants` | `ORGANIZER` only | Populate participant picker in Organizer UI | `User.find({ role: 'PARTICIPANT' }).select('name email role').sort({ name: 1 })` | `200` `{ participants }`, `403` if `PARTICIPANT` |

### 7.3 Meeting Endpoints (`/api/meetings`)

#### 1. `POST /api/meetings` (`ORGANIZER` only)
Creates a meeting (optionally with initial `participantIds`).
- **Body:**
  ```json
  {
    "title": "Sprint Planning",
    "description": "Q4 roadmap sync",
    "startTime": "2026-12-05T10:00:00.000Z",
    "endTime": "2026-12-05T11:00:00.000Z",
    "participantIds": ["674f...a1", "674f...b2"]
  }
  ```
- **MongoDB Flow:**
  1. Validate `startTime` & `endTime` (`endTime > startTime`).
  2. Deduplicate `participantIds` and verify all exist in `users` with `role: 'PARTICIPANT'`.
  3. Run `findParticipantConflicts({ participantIds, startTime, endTime })`.
  4. If `conflicts.length > 0`, return `409 Conflict`:
     ```json
     {
       "message": "Scheduling conflict detected for one or more participants",
       "conflicts": [
         {
           "participantId": "674f...a1",
           "participantName": "Alice",
           "participantEmail": "alice@example.com",
           "conflictingMeetingTitle": "Design Review",
           "startTime": "2026-12-05T09:30:00.000Z",
           "endTime": "2026-12-05T10:30:00.000Z"
         }
       ]
     }
     ```
  5. Otherwise `Meeting.create({ title, description, startTime, endTime, organizerId: req.user._id, participants: uniqueParticipantIds })`.
  6. Populate `organizerId` and `participants` and return `201 Created`.

#### 2. `POST /api/meetings/:id/participants` (`ORGANIZER` only)
Assigns one or more participants to an **existing** meeting.
- **Body:**
  ```json
  {
    "participantIds": ["674f...c3"]
  }
  ```
- **MongoDB Flow:**
  1. Find meeting by ID: `Meeting.findById(req.params.id)`. If not found -> `404`.
  2. (Optional ownership check: verify `meeting.organizerId.equals(req.user._id)` if organizers only edit their own meetings, or allow any `ORGANIZER` per assignment wording — clearly document your choice).
  3. Validate that all `participantIds` exist in `users` with `role: 'PARTICIPANT'`.
  4. Run `findParticipantConflicts({ participantIds: uniqueIds, startTime: meeting.startTime, endTime: meeting.endTime, excludeMeetingId: meeting._id })`.
  5. If `conflicts.length > 0` -> return `409 Conflict` with conflict details.
  6. Update meeting in MongoDB:
     ```js
     const updatedMeeting = await Meeting.findByIdAndUpdate(
       meeting._id,
       { $addToSet: { participants: { $each: uniqueIds } } },
       { new: true, runValidators: true }
     )
       .populate('organizerId', 'name email')
       .populate('participants', 'name email');
     ```
  7. Return `200 OK` with `{ meeting: updatedMeeting }`.

#### 3. `GET /api/meetings` (`ORGANIZER` or `PARTICIPANT`)
Role-aware real-time listing from MongoDB:
- If `req.user.role === 'ORGANIZER'`:
  ```js
  const meetings = await Meeting.find({})
    .populate('organizerId', 'name email')
    .populate('participants', 'name email')
    .sort({ startTime: 1 });
  ```
- If `req.user.role === 'PARTICIPANT'`:
  ```js
  const meetings = await Meeting.find({ participants: req.user._id })
    .populate('organizerId', 'name email')
    .populate('participants', 'name email')
    .sort({ startTime: 1 });
  ```

#### 4. `GET /api/meetings/:id` (`ORGANIZER` or invited `PARTICIPANT`)
- Fetch `Meeting.findById(req.params.id).populate(...)`.
- If `req.user.role === 'PARTICIPANT'` and `!meeting.participants.some(p => p._id.equals(req.user._id))`, return `403 Forbidden`.

#### 5. `DELETE /api/meetings/:id/participants/:participantId` & `DELETE /api/meetings/:id` (`ORGANIZER` only — helpful extras)
- Remove participant via `$pull: { participants: participantId }`.
- Delete meeting via `Meeting.findByIdAndDelete(id)`.

---

## 8. Frontend Requirements & Integration Points

Even though the assignment states *"UI design is not evaluated; logic and correctness matter"*, your frontend must cleanly demonstrate every rule end-to-end:

1. **Auth Pages (`/login`, `/register`)**
   - Registration form includes `name`, `email`, `password`, and `role` dropdown (`ORGANIZER` or `PARTICIPANT`).
   - Store returned `token` and `user` in `localStorage` + React `AuthContext`.
   - Redirect based on `user.role`:
     - `ORGANIZER` -> `/organizer`
     - `PARTICIPANT` -> `/participant`
2. **Frontend Route Guards (`ProtectedRoute.jsx`)**
   - If not logged in -> redirect to `/login`.
   - If logged in with wrong role (e.g., `PARTICIPANT` visits `/organizer`) -> redirect to their own dashboard or show `403 Access Denied`.
3. **Organizer Dashboard (`/organizer`)**
   - **Create Meeting Form:** Title, Description, Date, Start Time, End Time, and multi-select checkboxes for Participants (fetched from `GET /api/users/participants`).
   - **Conflict Error Banner:** When `POST /api/meetings` or `POST /api/meetings/:id/participants` returns HTTP `409`, display the exact conflict message + conflicting participant name and meeting time on screen!
   - **All Scheduled Meetings Table/List:** Shows title, organizer, formatted date & time range, assigned participants, and an inline **"Add Participant(s)"** dropdown/button per meeting.
4. **Participant Dashboard (`/participant`)**
   - Displays **only** meetings returned by `GET /api/meetings` (filtered by MongoDB on the backend for that participant's `_id`).
   - Shows meeting title, description, date, start/end time, organizer name/email, and fellow participants.
   - No create-meeting or assign-participant controls visible.

---

## 9. MongoDB Atlas Setup (For Live Deployment)

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and deploy a **M0 Free Shared Cluster**.
2. **Database Access:** Create a database user (e.g. `fsd19_admin`) with **Read and write to any database** permissions and save the password.
3. **Network Access:** Add IP `0.0.0.0/0` (Allow Access from Anywhere) so your hosted backend (Render / Railway) can connect without IP blocks.
4. **Connect -> Drivers:** Copy the SRV connection string, insert your password and database name (`meeting_scheduler`), and set it as `MONGODB_URI` in both `backend/.env` and your backend hosting dashboard's Environment Variables.
5. **Verify Indexes & Data:** Connect **MongoDB Compass** using the same URI to inspect `users` and `meetings` documents and verify indexes (`participants_1_startTime_1_endTime_1`, `email_1`, etc.) were created automatically by Mongoose.

---

## 10. Verification & Evaluation Test Checklist

Evaluation focuses on **conflict detection**, **role enforcement**, and **end-to-end integration**. Test all of these before submitting:

### A. Conflict Detection Tests (Critical)
- [ ] **Exact Overlap:** Schedule Alice `10:00–11:00`, then attempt Alice `10:00–11:00` -> Rejected (`409`).
- [ ] **Partial Overlap (Start & End):** Schedule Alice `10:00–11:00`, then attempt `09:30–10:30` and `10:30–11:30` -> Both Rejected (`409`).
- [ ] **Contained / Wrapping Overlap:** Attempt `10:15–10:45` and `09:00–12:00` for Alice -> Both Rejected (`409`).
- [ ] **Back-to-Back (Allowed!):** Attempt `11:00–12:00` and `09:00–10:00` for Alice -> Both Succeed (`201`/`200`).
- [ ] **Assigning to Existing Meeting:** Create Meeting 2 (`10:30–11:30`) with Bob only (succeeds), then try assigning Alice (who is in Meeting 1 `10:00–11:00`) -> Rejected (`409`), and verify in MongoDB that Meeting 2 still only contains Bob!
- [ ] **Multi-participant Atomic Rejection:** Create a meeting with `[Bob, Alice]` at `10:30–11:30` when only Alice is busy -> Entire meeting creation is rejected (`409`); Bob is not partially scheduled.

### B. Role Enforcement Tests
- [ ] Call `GET /api/meetings` or `POST /api/meetings` without `Authorization` header -> `401 Unauthorized`.
- [ ] Log in as `PARTICIPANT` and call `POST /api/meetings`, `POST /api/meetings/:id/participants`, or `GET /api/users/participants` -> `403 Forbidden`.
- [ ] Log in as `PARTICIPANT` and call `GET /api/meetings` -> Returns **only** meetings where that participant is in `participants`.
- [ ] Log in as `PARTICIPANT` in browser and navigate manually to `/organizer` -> Blocked/redirected.

### C. Persistence & End-to-End Tests
- [ ] Create users, create meetings, assign participants -> Restart backend server -> Refresh frontend -> All data persists identically from MongoDB.
- [ ] Deployed frontend calls deployed backend (no `localhost` URLs hardcoded in production frontend; use `VITE_API_URL` env var) and data persists in MongoDB Atlas.

---

## 11. Suggested 3-Hour Execution Plan & Git Commit Flow

| Time | Phase | Work & Suggested Git Commit |
| :--- | :--- | :--- |
| **0:00 – 0:25** | Setup & DB Config | Initialize `backend/`, `frontend/`, `.gitignore`, `.env.example`, `config/db.js`, connect MongoDB Atlas.<br>*Commit:* `chore: initialize project structure and MongoDB connection` |
| **0:25 – 0:55** | Models & Auth | Create `User.js`, `Meeting.js` (with indexes), `authMiddleware.js`, `roleMiddleware.js`, `authController.js`.<br>*Commit:* `feat(auth): add User model, JWT auth, and role-based middleware` |
| **0:55 – 1:40** | Meetings & Conflict Engine | Build `conflictChecker.js`, `userController.js`, `meetingController.js`, routes, and test every overlap edge case.<br>*Commit:* `feat(meetings): implement meeting CRUD, participant assignment, and overlap detection` |
| **1:40 – 2:30** | Frontend Integration | Build `AuthContext`, `ProtectedRoute`, `Login`, `Register`, `OrganizerDashboard`, `ParticipantDashboard`.<br>*Commit:* `feat(frontend): add auth pages and role-based organizer/participant dashboards` |
| **2:30 – 3:00** | Deploy, Test & README | Deploy backend + frontend, verify live MongoDB Atlas persistence, run Section 10 checklist, write mandatory `README.md`.<br>*Commit:* `docs: add comprehensive README with schema, endpoints, and live links` |

### Mandatory `README.md` Sections Reminder
Make sure your root `README.md` includes all 7 required items from the assignment sheet:
1. Project overview
2. Tech stack used
3. User roles and permissions
4. API endpoints
5. Database schema / MongoDB collections (`users`, `meetings`)
6. Steps to run the project locally (including `.env` setup)
7. Live frontend and backend deployment links
