# MongoDB Specification — FSD-19: Meeting Scheduling Management System

**Assignment:** FSD-19 | **Roles:** `ORGANIZER`, `PARTICIPANT`  
**Core Rule:** A participant must never be scheduled for overlapping meetings. All meeting, user, and participant assignment state must persist in MongoDB (no in-memory or hardcoded data).

---

## 1. Database Scope & Environment Configuration

You will build and integrate a MongoDB database (`meeting_scheduler`) supporting:
1. **Persistent User Accounts (`users`)** with role differentiation (`ORGANIZER` vs `PARTICIPANT`).
2. **Persistent Meetings & Assignments (`meetings`)** storing UTC time ranges and participant references.
3. **Database-Backed Conflict Detection** rejecting any overlapping schedule for a participant before writes occur.
4. **Role-Filtered Queries** returning all meetings to `ORGANIZER` and only invited meetings to `PARTICIPANT`.

### Environment Variables
Store connection settings in `.env` (local) and hosting environment settings (production):
```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/meeting_scheduler?retryWrites=true&w=majority
```

### MongoDB Atlas Setup (Live Deployment)
1. Create an **M0 Free Cluster** in MongoDB Atlas and create database `meeting_scheduler`.
2. **Database Access:** Create a database user with Read/Write permissions on `meeting_scheduler`.
3. **Network Access:** Add `0.0.0.0/0` so the deployed backend can connect.
4. **Verification:** Connect MongoDB Compass with `MONGODB_URI` to inspect documents and indexes.

---

## 2. Collections, Schemas & Indexes

Use a **two-collection design** (`users` and `meetings`) where `meetings` stores `organizerId` and a `participants` array of `ObjectId` references to `users`.

### Collection 1: `users`

| Field | BSON Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary key (auto) | Unique user ID |
| `name` | `String` | Required, trimmed | Display name |
| `email` | `String` | Required, **unique**, lowercase | Login identifier |
| `passwordHash` | `String` | Required, bcrypt hash | Never return in API responses |
| `role` | `String` | Required, enum: `ORGANIZER` \| `PARTICIPANT` | Access control role |
| `createdAt` | `Date` | Auto timestamp | Creation time (UTC) |
| `updatedAt` | `Date` | Auto timestamp | Last update time (UTC) |

**Indexes on `users`:**
- `{ email: 1 }` (`unique: true`) — enforces unique emails and fast login lookup.
- `{ role: 1 }` — fast retrieval of assignable `PARTICIPANT` accounts.

**Sample Document:**
```json
{
  "_id": ObjectId("674f10a1b2c3d4e5f6000001"),
  "name": "Alice",
  "email": "alice@example.com",
  "passwordHash": "$2a$10$...",
  "role": "PARTICIPANT",
  "createdAt": ISODate("2026-12-03T09:00:00.000Z"),
  "updatedAt": ISODate("2026-12-03T09:00:00.000Z")
}
```

---

### Collection 2: `meetings`

| Field | BSON Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Primary key (auto) | Unique meeting ID |
| `title` | `String` | Required, trimmed | Meeting title |
| `description` | `String` | Optional, default `""` | Agenda or notes |
| `startTime` | `Date` | Required (UTC `ISODate`) | Meeting start timestamp |
| `endTime` | `Date` | Required, strictly `> startTime` | Meeting end timestamp |
| `organizerId` | `ObjectId` | Required, ref `users._id` | Creating `ORGANIZER` |
| `participants` | `Array<ObjectId>` | Default `[]`, ref `users._id` | Assigned `PARTICIPANT` IDs |
| `createdAt` | `Date` | Auto timestamp | Creation time (UTC) |
| `updatedAt` | `Date` | Auto timestamp | Last update time (UTC) |

> **Timestamp Rule:** Store `startTime` and `endTime` as BSON `Date` (`ISODate` in UTC), not separate date/time strings, so `$lt`/`$gt` range queries and indexes evaluate accurately across midnight and timezones.

**Indexes on `meetings`:**
- `{ participants: 1, startTime: 1, endTime: 1 }` — multikey compound index for conflict checks and participant meeting lists.
- `{ organizerId: 1, startTime: 1 }` — organizer-created meetings sorted by start time.
- `{ startTime: 1 }` — chronological listing of all scheduled meetings.

**Sample Document:**
```json
{
  "_id": ObjectId("674f20b1b2c3d4e5f6000010"),
  "title": "Sprint Planning",
  "description": "Q4 deliverables",
  "startTime": ISODate("2026-12-05T10:00:00.000Z"),
  "endTime": ISODate("2026-12-05T11:00:00.000Z"),
  "organizerId": ObjectId("674f10a1b2c3d4e5f6000000"),
  "participants": [
    ObjectId("674f10a1b2c3d4e5f6000001"),
    ObjectId("674f10a1b2c3d4e5f6000002")
  ],
  "createdAt": ISODate("2026-12-03T09:15:00.000Z"),
  "updatedAt": ISODate("2026-12-03T09:15:00.000Z")
}
```

---

## 3. Critical Business Rule: Conflict Detection Logic

### Overlap Condition
For an existing meeting $[S_{\text{existing}}, E_{\text{existing}})$ and a proposed slot $[S_{\text{new}}, E_{\text{new}})$, a time conflict exists if and only if:

$$S_{\text{existing}} < E_{\text{new}} \quad \text{AND} \quad E_{\text{existing}} > S_{\text{new}}$$

### Boundary & Edge Cases (Assuming Existing Meeting `10:00–11:00`)

| Proposed Slot | Overlap Result | Reason |
| :--- | :--- | :--- |
| `09:00–10:00` | **Allowed** | `10:00 < 10:00` is false (back-to-back before) |
| `11:00–12:00` | **Allowed** | `11:00 > 11:00` is false (back-to-back after) |
| `09:30–10:30` | **Rejected (`409`)** | Partial overlap at start |
| `10:30–11:30` | **Rejected (`409`)** | Partial overlap at end |
| `10:15–10:45` | **Rejected (`409`)** | Contained inside existing meeting |
| `09:00–12:00` | **Rejected (`409`)** | Wraps entire existing meeting |
| `10:00–11:00` | **Rejected (`409`)** | Exact same time range |

### Conflict Check Query
Execute before inserting a new meeting with participants **or** before adding participants to an existing meeting:

```javascript
db.meetings.find(
  {
    _id: { $ne: currentMeetingId }, // Omit when creating a brand-new meeting
    participants: { $in: targetParticipantObjectIds },
    startTime: { $lt: newEndTime },
    endTime: { $gt: newStartTime }
  },
  {
    title: 1,
    startTime: 1,
    endTime: 1,
    participants: 1
  }
)
```

### Mandatory Pre-Write Validations
1. **Valid Time Range:** Reject with `400` if `endTime <= startTime` or dates are invalid.
2. **Valid Participant Role:** Query `db.users.find({ _id: { $in: ids }, role: "PARTICIPANT" })` and ensure all supplied IDs exist and have role `PARTICIPANT` (`400` otherwise).
3. **Deduplication:** Deduplicate incoming participant IDs; use `$addToSet` on update so a participant is never stored twice in `participants`.
4. **Atomic All-or-Nothing Rejection:** If any single participant in the request has a conflict, abort the entire insert/update and return `409 Conflict` with the conflicting participant and meeting details.

---

## 4. MongoDB Operations by Feature & Role

| Operation | Allowed Role | MongoDB Query / Write | Expected Outcome |
| :--- | :--- | :--- | :--- |
| Register user | Public | `users.findOne({ email })` -> `users.insertOne(...)` | `201` on new email, `409` if duplicate |
| Login user | Public | `users.findOne({ email })` + verify `passwordHash` | `200` + JWT (`userId`, `role`), `401` on mismatch |
| List assignable participants | `ORGANIZER` | `users.find({ role: "PARTICIPANT" }).sort({ name: 1 })` | `200` list of participants (`403` for `PARTICIPANT`) |
| Create meeting | `ORGANIZER` | Run conflict check -> `meetings.insertOne(...)` | `201` if no conflicts, `409` if any participant conflicts |
| Assign participants | `ORGANIZER` | Load meeting -> conflict check (`_id: { $ne }`) -> `meetings.updateOne({ _id }, { $addToSet: { participants: { $each: ids } } })` | `200` updated meeting, `404` if missing, `409` on overlap |
| View all meetings | `ORGANIZER` | `meetings.find({}).sort({ startTime: 1 })` + `$lookup`/populate `organizerId`, `participants` | `200` all scheduled meetings |
| View invited meetings | `PARTICIPANT` | `meetings.find({ participants: currentUserId }).sort({ startTime: 1 })` + populate | `200` **only** meetings containing `currentUserId` |
| Remove participant | `ORGANIZER` | `meetings.updateOne({ _id }, { $pull: { participants: participantId } })` | `200` updated meeting |

---

## 5. Evaluation Verification Checklist

- [ ] **Conflict Detection:** Exact, partial, contained, and wrapping overlaps all return `409 Conflict` and leave `meetings` unchanged in MongoDB; back-to-back slots succeed.
- [ ] **Multi-Participant Rejection:** Scheduling `[Bob, Alice]` when only Alice is busy rejects the entire operation and does not add Bob.
- [ ] **Role Enforcement:** Requests without JWT return `401`; `PARTICIPANT` calling organizer routes (`POST /meetings`, `POST /meetings/:id/participants`, `GET /users/participants`) returns `403`.
- [ ] **Data Isolation:** `PARTICIPANT` listing returns only meetings where `req.user.id` is in `meetings.participants`.
- [ ] **Persistence:** Restarting the backend server preserves all users, meetings, and participant assignments in MongoDB Atlas.
