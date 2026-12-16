# Day 3 — From In-Memory Data to SQLite

**Backend 101 · 2026 · IEEE Computer Society Pulchowk Student Branch Chapter**

**Presenter:** Aakrisht Sharma Paudel  
4th Year Computer Engineering, IOE Pulchowk Campus  
Webmaster, IEEE CS Pulchowk STB Chapter (2026)

---

## Learning outcomes

By the end of Day 3, you should be able to:

- Explain why in-memory arrays are not durable, and what SQLite adds: persistence, constraints, relations, and migrations.
- Read and write basic SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) with `?` placeholders.
- Move each Express route from array operations to `node:sqlite` without changing the API.
- Inspect `app.db` with SQLite Viewer, add a migration, and avoid SQL injection.

---

## One-slide recap: what Day 2 left us with

- An Express server on `http://localhost:3000` using `express.json()` to parse JSON request bodies.
- One resource only — **notes** (there were no users yet):
  - `GET /notes`, `GET /notes/:id`
  - `POST /notes`, `PATCH /notes/:id`, `DELETE /notes/:id`
- Data lived in an in-memory `notes` array; ids came from `Date.now()`.
- Everything disappeared when the server restarted, and there was no relation or validation between resources.

Today the API stays the same. Only **how we store data** changes.

---

## What changed on `main` since Day 2

`main` adds a second resource, **users**, and links notes to users.

### New routes added after Day 2

These are all **new paths** that did not exist in Day 2:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/users` | List all users |
| `GET` | `/users/:id` | Get one user (`404` if missing) |
| `GET` | `/users/:id/notes` | Get all notes belonging to one user |
| `POST` | `/users` | Create a user (`400` missing fields, `409` duplicate email) |
| `PATCH` | `/users/:id` | Partially update a user's `name` / `email` |
| `DELETE` | `/users/:id` | Delete a user and all of their notes |

Existing Day 2 note routes were also updated:

| Method | Path | What changed |
| --- | --- | --- |
| `GET` | `/notes` | Now supports optional `?userId=<id>` filtering |
| `POST` | `/notes` | Requires `userId`; rejects with `400` if the user does not exist |
| `PATCH` | `/notes/:id` | Can now change `userId`; validates that the new user exists |
| `GET` / `DELETE` | `/notes/:id` | Unchanged paths; note objects now include `userId` |

### Data model: users 1-to-many notes

```text
users                                      notes
+----+------+---------------------+       +----+--------+-------------------+----------------------------+
| id | name | email (UNIQUE)      |       | id | userId | title             | content                    |
+----+------+---------------------+       +----+--------+-------------------+----------------------------+
| 1  | Ari  | ari@example.com     |<------| 1  | 1      | Learn Node.js     | Understand the basics...   |
+----+------+---------------------+       | 2  | 1      | Learn Express     | Build APIs using Express   |
  PRIMARY KEY                               +----+--------+-------------------+----------------------------+
                                                    FOREIGN KEY -> users(id)
                                                    ON DELETE CASCADE

One user can have many notes. Each note belongs to exactly one user.
```

- **PRIMARY KEY** — uniquely identifies each row (`users.id`, `notes.id`).
- **UNIQUE** — `users.email` cannot appear twice.
- **FOREIGN KEY** — `notes.userId` must point to an existing `users.id`.
- **ON DELETE CASCADE** — deleting a user automatically deletes that user's notes.

### Example data representation (JSON)

```json
{
  "users": [
    {
      "id": 1,
      "name": "Ari",
      "email": "ari@example.com"
    }
  ],
  "notes": [
    {
      "id": 1,
      "userId": 1,
      "title": "Learn Node.js",
      "content": "Understand the basics of Node.js"
    },
    {
      "id": 2,
      "userId": 1,
      "title": "Learn Express",
      "content": "Build APIs using Express"
    }
  ]
}
```

**Request body rules on `main`:**

- `POST /users` requires non-empty `name` and `email`; `email` must be unique.
- `PATCH /users/:id` accepts `name` and/or `email`; email uniqueness is checked against other users.
- `POST /notes` requires an existing `userId`; `title` and `content` are stored from the body.
- `PATCH /notes/:id` accepts any combination of `userId`, `title`, and `content`.
- Records created on `main` get `id: Date.now()`; after the SQLite migration they get small integer ids from `INTEGER PRIMARY KEY`.

The routes and JSON responses stay the same for the rest of Day 3. We are only changing the storage layer.

---

## Setup

### 1. Checkout and install

```bash
git fetch --all
git checkout main
npm install
node --version
npm start
```

Stop the server with `Ctrl + C` when you are ready to edit.

### 2. Install these 2 VS Code extensions

Please install both extensions before we start:

1. **Markdown All in One** — `yzhang.markdown-all-in-one`
   - Helps you read and preview this `day3-note.md` guide.
2. **SQLite Viewer** — `qwtel.sqlite-viewer`
   - Lets you open and inspect `app.db` inside VS Code.

Install from the VS Code Extensions panel by searching the extension IDs, or run:

```bash
code --install-extension yzhang.markdown-all-in-one
code --install-extension qwtel.sqlite-viewer
```

### 3. Node.js version

SQLite comes built into modern Node.js through `node:sqlite`. Use **Node.js 22.13 or newer** (**Node 24 recommended**). `node:sqlite` was added in 22.5 behind `--experimental-sqlite`; it is only available without that flag starting in **22.13** (and 23.4). On older versions you will get `No such built-in module: node:sqlite`. You may still see an `ExperimentalWarning` — that is fine. No extra database package is needed.

### 4. If port 3000 is already in use (`EADDRINUSE`)

Stop the old server first (`Ctrl + C` in its terminal). If it is still running in the background:

**Linux / macOS:**

```bash
lsof -i :3000
kill -9 <PID>

# Linux-only alternative:
# fuser -k 3000/tcp
```

**Windows (Command Prompt):**

```cmd
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

**Windows (PowerShell):**

```powershell
Get-NetTCPConnection -LocalPort 3000
Stop-Process -Id <OwningProcess> -Force
```

If another app must keep port `3000`, change `const PORT = 3000;` in `server.js` to another port (for example `3001`) and update your `curl` URLs.

### 5. A note on `curl` commands (Windows users)

The `curl` examples in this guide use bash line continuation (`\`). On Windows:

- In **PowerShell**, `curl` is an alias for `Invoke-WebRequest`, not real curl. Use `curl.exe` (included in Windows 10/11), Git Bash, or a GUI client such as **Postman** or the VS Code **Thunder Client** extension.
- `\` line continuation does not work in `cmd.exe` or PowerShell. Put those commands on one line, or copy ready-made single-line commands from the repo's shell-specific sheets: `commands.posix.md` (bash/zsh), `commands.win.md` (Command Prompt / `curl.exe`), and `commands.win.ps.md` (PowerShell).

### 6. How to follow along + checkpoint branches

In the live session we will code **Steps 1–4, one read route (`GET /users`), one write route (`POST /users`), and the delete route (`DELETE /users/:id`)** together. Copy the remaining routes from the checkpoint branches — focus on understanding the pattern rather than typing every line.

If you fall behind, switch to a checkpoint branch (stop the server before switching):

```bash
git fetch --all
git checkout day3/step-4    # after Step 4: database open, migration, helpers
git checkout day3/step-7    # after Step 7: POST /users done
git checkout day3/step-10   # after Step 10: all routes migrated
```

Or view the finished result with `git checkout day3/simple-db`.

> `day3/csv` and `day3/json` are optional **self-study** branches — see Appendix A. They are not covered extensively in the workshop.

---

## SQL in 10 minutes

Think of a SQL database like a spreadsheet:

- A **table** is a sheet (like `users` or `notes`).
- A **row** is one record — the same thing as one JavaScript object in our arrays.
- A **column** is a field with a name and type (`id`, `name`, `email`).

Every array operation we used on `main` has a SQL equivalent:

| JavaScript array operation | SQL |
| --- | --- |
| `users` | `SELECT * FROM users` |
| `users.find(u => u.id === id)` | `SELECT * FROM users WHERE id = ?` |
| `users.push(newUser)` | `INSERT INTO users (name, email) VALUES (?, ?)` |
| `user.name = req.body.name` | `UPDATE users SET name = ? WHERE id = ?` |
| `users.splice(index, 1)` | `DELETE FROM users WHERE id = ?` |

In Node, we run SQL with `db.prepare(sql)` and then:

- `.all(...)` → array of rows (like `filter`)
- `.get(...)` → one row or `undefined` (like `find`)
- `.run(...)` → executes `INSERT` / `UPDATE` / `DELETE`, returns `{ changes, lastInsertRowid }`

**Three SQLite ideas to remember:**

- **`PRAGMA`** is a SQLite-specific command used to read or change database settings/state (for example `PRAGMA foreign_keys = ON` and `PRAGMA user_version`).
- **A transaction** is all-or-nothing: either every statement inside `BEGIN` … `COMMIT` succeeds, or the whole change is rolled back; that is why migrations are wrapped in a transaction.
- **The queries here are synchronous** because `DatabaseSync` is synchronous and simple for a workshop server; real databases like PostgreSQL are asynchronous, so `await` is coming in later days.

**Run the companion demo:**

```bash
npm run demo
```

`demo.js` is interactive: it prints each SQL statement and pauses after every section — press **Enter** to move to the next one. It creates a fresh `test.db`, shows what happens when you query it before running migrations (and why the migration runner tracks `PRAGMA user_version`), then runs `SELECT`, `INSERT`, `UPDATE`, and `DELETE` with `?` placeholders, `UNIQUE`, and `ON DELETE CASCADE`. Open `test.db` in SQLite Viewer afterwards to see the result.

> `?` is a placeholder. We pass values separately to `.run()`, `.get()`, and `.all()`, which protects us from SQL injection. Never build SQL by concatenating user input — we will demo why in the SQL injection section below.

---

## Step-by-step migration: `main` → `day3/simple-db`

Open `server.js` and follow along. The routes we have not replaced yet still use the old arrays, so the server keeps working after every single step. Replace one route, test it, then move to the next. While some routes read SQLite and others still read arrays, the two stores can briefly disagree — that is expected until every route is migrated in Step 10.

### Step 1 — Add SQLite imports (keep the arrays for now)

**Before (`main`):**

```js
const express = require("express");

const app = express();

app.use(express.json());

const PORT = 3000;

let users = [
  { id: 1, name: "Ari", email: "ari@example.com" }
];

let notes = [
  {
    id: 1,
    userId: 1,
    title: "Learn Node.js",
    content: "Understand the basics of Node.js"
  },
  {
    id: 2,
    userId: 1,
    title: "Learn Express",
    content: "Build APIs using Express"
  }
];
```

**After:**

```js
const express = require("express");
const path = require("path");
const sqlite = require("node:sqlite");

const app = express();

app.use(express.json());

const PORT = 3000;

let users = [
  { id: 1, name: "Ari", email: "ari@example.com" }
];

let notes = [
  {
    id: 1,
    userId: 1,
    title: "Learn Node.js",
    content: "Understand the basics of Node.js"
  },
  {
    id: 2,
    userId: 1,
    title: "Learn Express",
    content: "Build APIs using Express"
  }
];
```

**Why:**

- `path` lets us build a reliable path to the database file.
- `node:sqlite` is Node's built-in SQLite module.
- `express` and `express.json()` stay the same — the JSON body middleware keeps parsing request bodies into `req.body`.
- We **keep both arrays for now** so every route keeps working while we migrate one route at a time. We delete them in Step 11 after all routes use SQLite.

---

### Step 2 — Open the database and turn on foreign keys

Add this right after `PORT`:

```js
const db = new sqlite.DatabaseSync(path.join(__dirname, "app.db"));

// SQLite ignores foreign keys unless you turn them on (for every connection).
db.exec("PRAGMA foreign_keys = ON");
```

**Why:**

- `new sqlite.DatabaseSync(...)` opens `app.db` if it exists, or creates it if it does not.
- All queries are **synchronous** (`prepare`, `run`, `get`, `all`), which is easy to follow for a small server.
- `PRAGMA foreign_keys = ON` is **required per connection**. Without it, SQLite will not enforce `REFERENCES` and will not cascade deletes.

Also add `app.db` to `.gitignore` — the database is local runtime data and should not be committed.

```gitignore
app.db
```

---

### Step 3 — Create the schema with a migration

Still near the top of the file, add the schema and migration runner:

```js
// Each entry runs once, in order. Only add to the end, never edit an old one.
// SQLite remembers how many have run in PRAGMA user_version.
const MIGRATIONS = [
  `CREATE TABLE users (
     id INTEGER PRIMARY KEY,
     name TEXT NOT NULL,
     email TEXT NOT NULL UNIQUE
   );
   CREATE TABLE notes (
     id INTEGER PRIMARY KEY,
     userId INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
     title TEXT,
     content TEXT
   );
   INSERT INTO users (name, email) VALUES ('Ari', 'ari@example.com');
   INSERT INTO notes (userId, title, content) VALUES
     (1, 'Learn Node.js', 'Understand the basics of Node.js'),
     (1, 'Learn Express', 'Build APIs using Express');`,
  // Later migration example:
  // "ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0;",
];

const version = db.prepare("PRAGMA user_version").get().user_version;
for (let i = version; i < MIGRATIONS.length; i++) {
  db.exec("BEGIN");
  db.exec(MIGRATIONS[i]);
  db.exec("PRAGMA user_version = " + (i + 1));
  db.exec("COMMIT");
}
```

**What each part means:**

| Schema piece | What it replaces in `main` |
| --- | --- |
| `id INTEGER PRIMARY KEY` | `id: Date.now()` — SQLite generates the id automatically |
| `name TEXT NOT NULL` | The `if (!name || !email)` validation in JS |
| `email TEXT NOT NULL UNIQUE` | The manual `users.some(user => user.email === email)` check |
| `userId INTEGER NOT NULL REFERENCES users(id)` | The manual `users.some(user => user.id === userId)` check for notes |
| `ON DELETE CASCADE` | The manual `notes = notes.filter(note => note.userId !== id)` on user delete |
| Seed `INSERT` statements | The hard-coded `users` and `notes` arrays |

**Why migrations?**

- The first time the server starts, `PRAGMA user_version` is `0`, so migration `0` runs and the version becomes `1`.
- On the next restart, the version is already `1`, so the schema is not recreated and seed data is not inserted twice.
- The transaction (`BEGIN` … `COMMIT`) makes sure a failed migration is rolled back.
- **Never edit an already-run migration.** To change the schema later, append a new string to `MIGRATIONS` (see the exercise below).

---

### Step 4 — Add small helpers

Add these helper functions before the routes:

```js
// SQLite can't store undefined, so turn it into null.
function orNull(value) {
  if (value === undefined) {
    return null;
  }
  return value;
}

// True if the error came from breaking a UNIQUE rule (a duplicate email).
function isDuplicate(err) {
  return err.message.includes("UNIQUE");
}

function userExists(id) {
  const user = db.prepare("SELECT id FROM users WHERE id = ?").get(id);
  return user !== undefined;
}
```

**Why:**

- `orNull` handles missing fields in `PATCH` bodies. `node:sqlite` does not accept `undefined` as a bound value.
- `isDuplicate` turns SQLite's UNIQUE constraint error into our familiar `409 Email already in use` response.
- `userExists` replaces every `users.some(...)` check.

> `?` is a placeholder. We pass values separately to `.run()`, `.get()`, and `.all()`, which protects us from SQL injection. Never build SQL by concatenating user input.

---

### Step 5 — Read users: `GET /users` and `GET /users/:id`

**Replace:**

```js
app.get("/users", (_, res) => {
  res.json(users);
});

app.get("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const user = users.find(user => user.id === id);
  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }
  res.json(user);
});
```

**With:**

```js
app.get("/users", (req, res) => {
  const users = db.prepare("SELECT * FROM users").all();
  res.json(users);
});

app.get("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const user = db.prepare("SELECT * FROM users WHERE id = ?").get(id);
  if (!user) {
    return res.status(404).json({ message: "User not found" });
  }
  res.json(user);
});
```

**Why:**

- `.all()` returns an array of all matching rows.
- `.get()` returns one row, or `undefined` if nothing matched. Our existing `if (!user)` 404 check still works.
- `req.params.id` is a string, so we keep `Number(...)`.

---

### Live demo — SQL injection (5 min)

Before moving on, let's see why `?` matters. Temporarily add this route **above** `app.get("/users/:id", ...)`:

```js
// VULNERABLE ON PURPOSE — DO NOT KEEP THIS CODE
app.get("/users/search", (req, res) => {
  const q = req.query.q;
  const sql = `SELECT * FROM users WHERE email = '${q}'`;
  res.json(db.prepare(sql).all());
});
```

Try a normal request:

```bash
curl "http://localhost:3000/users/search?q=ari@example.com"
```

Now send the classic payload `' OR 1=1 --` (URL-encoded):

```bash
curl "http://localhost:3000/users/search?q=%27%20OR%201%3D1%20--"
```

The query becomes:

```sql
SELECT * FROM users WHERE email = '' OR 1=1 --'
```

`1=1` is always true, and `--` comments out the trailing quote — so SQLite returns **every user**. That is SQL injection.

Fix it by using a placeholder so the input is treated as data, not SQL:

```js
// FIXED VERSION
app.get("/users/search", (req, res) => {
  const q = req.query.q;
  const sql = "SELECT * FROM users WHERE email = ?";
  res.json(db.prepare(sql).all(q));
});
```

Now the same payload simply searches for a literal email string and returns `[]`. Delete the temporary `/users/search` route after the demo.

---

### Step 6 — Notes for one user: `GET /users/:id/notes`

**Replace:**

```js
app.get("/users/:id/notes", (req, res) => {
  const id = Number(req.params.id);
  const user = users.find(user => user.id === id);
  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }
  res.json(notes.filter(note => note.userId === id));
});
```

**With:**

```js
app.get("/users/:id/notes", (req, res) => {
  const id = Number(req.params.id);
  if (!userExists(id)) {
    return res.status(404).json({ message: "User not found" });
  }
  const notes = db.prepare("SELECT * FROM notes WHERE userId = ?").all(id);
  res.json(notes);
});
```

**Why:** We still return `404` when the user does not exist, then filter notes using a SQL `WHERE` clause instead of `Array.filter`.

---

### Step 7 — Create a user: `POST /users`

**Replace:**

```js
app.post("/users", (req, res) => {
  const { name, email } = req.body;
  if (!name || !email) {
    return res.status(400).json({
      message: "name and email are required"
    });
  }

  // Email should be unique, so our code has to check it
  if (users.some(user => user.email === email)) {
    return res.status(409).json({
      message: "Email already in use"
    });
  }

  const newUser = {
    id: Date.now(),
    name,
    email
  };
  users.push(newUser);
  res.status(201).json(newUser);
});
```

**With:**

```js
app.post("/users", (req, res) => {
  const name = req.body.name;
  const email = req.body.email;
  if (!name || !email) {
    return res.status(400).json({ message: "name and email are required" });
  }

  try {
    const result = db
      .prepare("INSERT INTO users (name, email) VALUES (?, ?)")
      .run(name, email);
    res.status(201).json({ id: result.lastInsertRowid, name: name, email: email });
  } catch (err) {
    if (isDuplicate(err)) {
      return res.status(409).json({ message: "Email already in use" });
    }
    throw err;
  }
});
```

**Why:**

- We still validate missing fields ourselves (`400`).
- We **delete the manual duplicate-email check**. The `UNIQUE` constraint in the table is the real guard — even two simultaneous requests cannot both insert the same email.
- `.run()` returns `{ changes, lastInsertRowid }`; `lastInsertRowid` is the id SQLite generated.
- Unknown errors are re-thrown instead of being silently swallowed.

---

### Step 8 — Update a user: `PATCH /users/:id`

**Replace:**

```js
app.patch("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const user = users.find(user => user.id === id);
  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  if (req.body.email !== undefined) {
    const taken = users.some(
      other => other.id !== id && other.email === req.body.email
    );
    if (taken) {
      return res.status(409).json({
        message: "Email already in use"
      });
    }
    user.email = req.body.email;
  }
  if (req.body.name !== undefined) {
    user.name = req.body.name;
  }

  res.json(user);
});
```

**With:**

```js
app.patch("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const name = orNull(req.body.name);
  const email = orNull(req.body.email);

  try {
    // COALESCE(a, b) means "use a, unless it is null, then use b".
    // So a field that wasn't sent keeps its current value.
    const result = db
      .prepare("UPDATE users SET name = COALESCE(?, name), email = COALESCE(?, email) WHERE id = ?")
      .run(name, email, id);
    if (result.changes === 0) {
      return res.status(404).json({ message: "User not found" });
    }
  } catch (err) {
    if (isDuplicate(err)) {
      return res.status(409).json({ message: "Email already in use" });
    }
    throw err;
  }

  const user = db.prepare("SELECT * FROM users WHERE id = ?").get(id);
  res.json(user);
});
```

**Why:**

- `orNull(req.body.name)` gives `null` when the field was not sent.
- `COALESCE(?, name)` keeps the old value when the new value is `null`, giving us partial updates in one query.
- `result.changes === 0` means no row had that id → `404`.
- The `UNIQUE` constraint again replaces the manual duplicate-email check, returning `409`.
- Finally we read the updated row and send it back, just like before.

---

### Step 9 — Delete a user and their notes: `DELETE /users/:id`

**Replace:**

```js
app.delete("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const index = users.findIndex(user => user.id === id);
  if (index === -1) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  users.splice(index, 1);

  // Nothing links notes to users automatically, so we remove them ourselves
  notes = notes.filter(note => note.userId !== id);

  res.json({
    message: "User and their notes deleted successfully"
  });
});
```

**With:**

```js
// ON DELETE CASCADE (see the migration) deletes the user's notes too.
app.delete("/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const result = db.prepare("DELETE FROM users WHERE id = ?").run(id);
  if (result.changes === 0) {
    return res.status(404).json({ message: "User not found" });
  }
  res.json({ message: "User and their notes deleted successfully" });
});
```

**Why:** One `DELETE` statement is enough. Because `notes.userId` has `REFERENCES users(id) ON DELETE CASCADE` and we enabled `PRAGMA foreign_keys = ON`, SQLite deletes the user's notes automatically. This also fixes the CSV problem where two separate file writes could leave orphaned notes if the server crashed in between.

---

### Step 10 — Notes CRUD

#### `GET /notes` (with optional `?userId=`)

**Replace:**

```js
app.get("/notes", (req, res) => {
  if (req.query.userId !== undefined) {
    const userId = Number(req.query.userId);
    return res.json(notes.filter(note => note.userId === userId));
  }
  res.json(notes);
});
```

**With:**

```js
app.get("/notes", (req, res) => {
  if (req.query.userId !== undefined) {
    const userId = Number(req.query.userId);
    const notes = db.prepare("SELECT * FROM notes WHERE userId = ?").all(userId);
    return res.json(notes);
  }
  const allNotes = db.prepare("SELECT * FROM notes").all();
  res.json(allNotes);
});
```

#### `GET /notes/:id`

**Replace:**

```js
app.get("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const note = notes.find(note => note.id === id);
  if (!note) {
    return res.status(404).json({
      message: "Note not found"
    });
  }
  res.json(note);
});
```

**With:**

```js
app.get("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const note = db.prepare("SELECT * FROM notes WHERE id = ?").get(id);
  if (!note) {
    return res.status(404).json({ message: "Note not found" });
  }
  res.json(note);
});
```

#### `POST /notes`

**Replace:**

```js
app.post("/notes", (req, res) => {
  const userId = Number(req.body.userId);

  // The note must belong to a user that exists
  if (!users.some(user => user.id === userId)) {
    return res.status(400).json({
      message: "userId does not match any user"
    });
  }

  const newNote = {
    id: Date.now(),
    userId,
    title: req.body.title,
    content: req.body.content
  };
  notes.push(newNote);
  res.status(201).json(newNote);
});
```

**With:**

```js
app.post("/notes", (req, res) => {
  const userId = Number(req.body.userId);
  const title = orNull(req.body.title);
  const content = orNull(req.body.content);

  if (!userExists(userId)) {
    return res.status(400).json({ message: "userId does not match any user" });
  }

  const result = db
    .prepare("INSERT INTO notes (userId, title, content) VALUES (?, ?, ?)")
    .run(userId, title, content);
  res.status(201).json({
    id: result.lastInsertRowid,
    userId: userId,
    title: title,
    content: content
  });
});
```

**Why:** We still return `400` when `userId` does not match a user. The insert uses placeholders and returns the newly created row with its generated id.

#### `PATCH /notes/:id`

**Replace:**

```js
app.patch("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const note = notes.find(note => note.id === id);
  if (!note) {
    return res.status(404).json({
      message: "Note not found"
    });
  }

  if (req.body.userId !== undefined) {
    const userId = Number(req.body.userId);
    if (!users.some(user => user.id === userId)) {
      return res.status(400).json({
        message: "userId does not match any user"
      });
    }
    note.userId = userId;
  }
  if (req.body.title !== undefined) {
    note.title = req.body.title;
  }
  if (req.body.content !== undefined) {
    note.content = req.body.content;
  }

  res.json(note);
});
```

**With:**

```js
app.patch("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const title = orNull(req.body.title);
  const content = orNull(req.body.content);

  let userId = null;
  if (req.body.userId !== undefined) {
    userId = Number(req.body.userId);
    if (!userExists(userId)) {
      return res.status(400).json({ message: "userId does not match any user" });
    }
  }

  const result = db
    .prepare("UPDATE notes SET userId = COALESCE(?, userId), title = COALESCE(?, title), content = COALESCE(?, content) WHERE id = ?")
    .run(userId, title, content, id);
  if (result.changes === 0) {
    return res.status(404).json({ message: "Note not found" });
  }

  const note = db.prepare("SELECT * FROM notes WHERE id = ?").get(id);
  res.json(note);
});
```

**Why:**

- If `userId` was sent, we validate it before updating; if not, we pass `null` so `COALESCE` keeps the current `userId`.
- One `UPDATE` handles every partial combination of `userId`, `title`, and `content`.
- No matching row → `changes === 0` → `404`.

#### `DELETE /notes/:id`

**Replace:**

```js
app.delete("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const index = notes.findIndex(note => note.id === id);

  if (index === -1) {
    return res.status(404).json({
      message: "Note not found"
    });
  }
  notes.splice(index, 1);
  res.json({
    message: "Note deleted successfully"
  });
});
```

**With:**

```js
app.delete("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const result = db.prepare("DELETE FROM notes WHERE id = ?").run(id);
  if (result.changes === 0) {
    return res.status(404).json({ message: "Note not found" });
  }
  res.json({ message: "Note deleted successfully" });
});
```

Also update the final `app.listen` log to match the branch (optional):

```js
app.listen(PORT, () => {
  console.log("Server running on port " + PORT);
});
```

---

### Step 11 — Delete the old arrays

Every route now talks to SQLite. Delete the initial `let users = [...]` and `let notes = [...]` blocks from the top of `server.js`. The migration seed inserts that same starter data into `app.db`.

If you try to restart with the arrays still around, nothing breaks — they are simply unused. Removing them keeps the final code clean and makes it obvious that SQLite is the only source of truth.

---

## Run and verify

```bash
npm start
```

The first start creates `app.db` and runs the initial migration. Test with the commands in `commands.posix.md` (or the Windows equivalent):

```bash
# Seed users
curl -i "http://localhost:3000/users"

# Notes for Ari
curl -i "http://localhost:3000/users/1/notes"

# Duplicate email -> 409 from the UNIQUE constraint
curl -i -X POST "http://localhost:3000/users" -H "Content-Type: application/json" \
  -d "{\"name\":\"Ari Clone\",\"email\":\"ari@example.com\"}"

# Create a user -> note the small integer id
curl -i -X POST "http://localhost:3000/users" -H "Content-Type: application/json" \
  -d "{\"name\":\"Ben\",\"email\":\"ben@example.com\"}"

# Note for a missing user -> 400
curl -i -X POST "http://localhost:3000/notes" -H "Content-Type: application/json" \
  -d "{\"userId\":999,\"title\":\"Orphan\",\"content\":\"No user\"}"

# Delete a user -> their notes disappear automatically (cascade)
curl -i -X DELETE "http://localhost:3000/users/<USER_ID>"
curl -i "http://localhost:3000/notes"
```

### Checklist

- [ ] `GET /users` returns Ari from the seed migration.
- [ ] Creating a duplicate email returns `409`.
- [ ] Creating a note with a non-existent `userId` returns `400`.
- [ ] Missing user / note returns `404`.
- [ ] Deleting a user also removes their notes.
- [ ] Restarting the server keeps newly created users and notes (this is the big difference from `main`).
- [ ] `PRAGMA user_version` is `1` for a fresh database. SQLite Viewer may not show this PRAGMA clearly, so run:

```bash
node -e "const s=require('node:sqlite');console.log(new s.DatabaseSync('app.db').prepare('PRAGMA user_version').get())"
```

Expected result: `user_version` is `1` (console formatting may differ slightly, for example `{ user_version: 1 }` or `[Object: null prototype] { user_version: 1 }`).

To reset the demo database, stop the server and delete `app.db` (and `app.db-*` files if any). It will be recreated on the next start.

---

## See persistence in SQLite Viewer

This is the fastest way to see that the database is real:

1. Start the server once so `app.db` exists in the project folder.
2. In VS Code's file explorer, click `app.db`. The **SQLite Viewer** extension opens it and shows the `users` and `notes` tables. Click a table to see the seed rows (`Ari`, `Learn Node.js`, `Learn Express`).
3. Create a new note through the API:

```bash
curl -i -X POST "http://localhost:3000/notes" -H "Content-Type: application/json" \
  -d "{\"userId\":1,\"title\":\"Viewer test\",\"content\":\"I am inside app.db\"}"
```

4. Refresh/reopen the `notes` table in SQLite Viewer — the new `Viewer test` row is there.
5. Stop the server, start it again with `npm start`, and refresh the viewer — the row is still there. On `main`, it would have vanished on restart.

> SQLite Viewer is great for tables and rows. For SQLite metadata like `PRAGMA user_version`, use the `node -e` command in the checklist above.

---

## Known limitations

> **This is a teaching server, not production-ready.**
>
> - **No email format validation:** `"not-an-email"` is accepted as long as it is non-empty and unique.
> - **No `title` / `content` validation:** notes can be created with missing or empty fields.
> - **`PATCH` cannot set a field to `null`:** `COALESCE(?, column)` keeps the old value when the request sends `undefined` or `null`.
>
> These are intentional gaps to keep the migration focused — and they are good things to fix in later days.

---

## Hands-on exercise

Try these yourself before looking at the solution.

### Task 1 — Add a `pinned` column with a migration

Add a `pinned` column to `notes`:

- SQLite type `INTEGER`, `NOT NULL`, default `0`
- Append a **new** migration; do not edit the first one
- Restart the server and verify `PRAGMA user_version` becomes `2` and existing notes have `pinned = 0` in SQLite Viewer

### Task 2 — Add `GET /notes?search=...` using `LIKE`

Update `GET /notes` so it supports a `search` query parameter:

- `GET /notes?search=node` returns notes whose `title` or `content` contains `node` (case-insensitive for ASCII)
- It must still work together with `GET /notes?userId=1`
- Use `?` placeholders — never put `search` directly into the SQL string

Test:

```bash
curl "http://localhost:3000/notes?search=node"
curl "http://localhost:3000/notes?userId=1&search=express"
```

<details>
<summary>Show one possible solution (try it first!)</summary>

Append the migration:

```js
const MIGRATIONS = [
  // ...first migration unchanged...
  `ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0;`,
];
```

Update the notes list route:

```js
app.get("/notes", (req, res) => {
  const conditions = [];
  const params = [];

  if (req.query.userId !== undefined) {
    conditions.push("userId = ?");
    params.push(Number(req.query.userId));
  }

  if (req.query.search !== undefined) {
    conditions.push("(title LIKE ? OR content LIKE ?)");
    const pattern = `%${req.query.search}%`;
    params.push(pattern, pattern);
  }

  const where = conditions.length ? " WHERE " + conditions.join(" AND ") : "";
  const notes = db.prepare("SELECT * FROM notes" + where).all(...params);
  res.json(notes);
});
```

</details>

---

## Common pitfalls

- **`node:sqlite` not found:** Node is too old. Upgrade to **Node 22.13+** (24+ recommended).
- **`req.body` is `undefined`:** forgot `app.use(express.json())`.
- **Cascade delete does nothing:** forgot `PRAGMA foreign_keys = ON`, or forgot `ON DELETE CASCADE` in the schema.
- **`undefined` binding error:** forgot `orNull(...)` on optional body fields.
- **Old schema still showing up:** `app.db` already exists with the old migration state. Delete `app.db` to restart from scratch (or write a new migration).
- **Two servers on port 3000:** stop the previous process / previous branch server with `Ctrl + C` (see Setup for `EADDRINUSE`).
- **IDs in responses are now small integers** instead of `Date.now()` timestamps. Routes are otherwise unchanged.

---

## Key takeaways

- The HTTP API did not change. Storage is an implementation detail behind the routes.
- SQLite moves uniqueness, relations, and cascades into the database, where they are enforced consistently.
- Migrations let us change the schema safely without losing existing data.
- Always use `?` placeholders — never concatenate user input into SQL.

---

## Further reading & resources

**Today's core tools**

- [Node.js `node:sqlite` documentation](https://nodejs.org/api/sqlite.html) — `DatabaseSync`, `prepare`, `get`, `all`, `run`, binding parameters
- [SQLite official documentation](https://www.sqlite.org/docs.html) — official reference for SQL syntax and features
- [SQLBolt](https://sqlbolt.com/) — short interactive SQL lessons
- [SQLite Tutorial](https://www.sqlitetutorial.net/) — practical SQLite examples (tables, queries, constraints)
- [Express routing guide](https://expressjs.com/en/guide/routing.html) — route parameters, query strings, handlers
- [MDN HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) — `200`, `201`, `400`, `404`, `409`

**Going deeper on today's topics**

- [SQLite foreign keys](https://www.sqlite.org/foreignkeys.html) — `REFERENCES`, `ON DELETE CASCADE`, and why `PRAGMA foreign_keys = ON` matters
- [SQLite PRAGMA statements](https://www.sqlite.org/pragma.html) — `foreign_keys`, `user_version`, and other settings
- [SQLite transactions](https://www.sqlite.org/lang_transaction.html) — `BEGIN`, `COMMIT`, `ROLLBACK`
- [SQLite `ALTER TABLE`](https://www.sqlite.org/lang_altertable.html) — changing schema safely with migrations
- [SQLite `LIKE` operator](https://www.sqlite.org/lang_expr.html#the_like_glob_regexp_match_and_extract_operators) — pattern matching for the search exercise
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — why parameterized queries matter
- [Node.js downloads](https://nodejs.org/en/download) — get Node 24 LTS if you need to upgrade

**Workshop tools and extensions**

- [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)
- [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer)
- [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client) / [Postman](https://www.postman.com/downloads/) — GUI alternatives to `curl`

---

## Appendix A — Self-study branches

These two branches are provided for **optional self-study only**. They are separate approaches and are not covered extensively in the workshop:

- **`day3/csv`** — stores data in CSV files. See how much manual work it needs: custom `parseCsv` / `escapeCsv`, quotes/commas/newlines, converting text back to numbers, manual uniqueness and foreign-key checks, and multiple file writes.
- **`day3/json`** — saves the data objects into a JSON file and loads them back into memory when the server starts. This is separate from the in-memory version (`main`); compare what is still manual: uniqueness, relations, cascading deletes, and file writes.

```bash
# Only after the workshop, for self-study:
git checkout day3/csv
git checkout day3/json

# Starting point and finished result of today's session:
git checkout main
git checkout day3/simple-db
```

---

## Appendix B — Quick comparison

| Concern | In-memory (`main`) | JSON file (`day3/json`, self-study) | CSV (`day3/csv`, self-study) | SQLite (`day3/simple-db`) |
| --- | --- | --- | --- | --- |
| Persistence across restarts | No | Yes — objects saved to a JSON file and loaded on server start | Yes | Yes |
| Parsing / escaping | None | `JSON.parse` / `JSON.stringify` | Custom CSV parser and writer | Handled by SQLite |
| Unique email | Manual `users.some(...)` | Manual check + race condition | Manual check + race condition | `UNIQUE` constraint |
| User → notes relation | Manual checks | Manual checks | Manual checks | `FOREIGN KEY` |
| Delete user's notes | Manual filter | Manual update + rewrite JSON file | Second file write, not atomic | `ON DELETE CASCADE` |
| IDs | `Date.now()` | `Date.now()` | `Date.now()` | `INTEGER PRIMARY KEY` via `lastInsertRowid` |
| Schema changes | Edit JS objects | Edit object shape and JSON data | Edit helpers/columns by hand | Versioned migrations |
| Setup | None | `fs` | `fs` | `node:sqlite` (built in, Node 22.13+) |
