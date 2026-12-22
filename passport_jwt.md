# Passport.js: serializeUser, deserializeUser & Comparison with JWT

This document contains the full explanation from our conversation about Passport.js session management and its comparison with JWT.

---

## 1. passport.serializeUser() and passport.deserializeUser()

### Why do we need them?

When a user logs in successfully:
- You don’t want to store the **entire user object** in the session (it can be large and sensitive).
- You also don’t want the user to send username/password on every request.

Passport solves this by:
1. Storing only a small piece of data (usually the user ID) in the session → **Serialize**
2. Using that ID on every subsequent request to fetch the full user from the database → **Deserialize**

---

### passport.serializeUser()

**What it does:**  
Determines **what data** of the user object should be stored in the session.

- Called **once** after successful authentication (login).
- You decide what to store (almost always just the user ID).
- The value you pass to `done()` is saved in `req.session.passport.user`.

#### Example:

```js
passport.serializeUser((user, done) => {
  // user = full user object coming from your strategy
  done(null, user.id);   // Only store the ID in the session
});
```

**What happens internally:**
```js
req.session.passport.user = user.id;   // e.g. "64f8a2b3c1d4e5f6a7b8c9d0"
```

---

### passport.deserializeUser()

**What it does:**  
Takes the data stored in the session (usually the user ID) and turns it back into a full user object.

- Called on **every request** after the user is logged in (by `passport.session()` middleware).
- You use the ID to query your database.
- The user object you pass to `done()` is attached to `req.user`.

#### Example:

```js
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);   // Fetch full user from DB
    done(null, user);                       // Attach to req.user
  } catch (err) {
    done(err);
  }
});
```

**What happens:**
```js
// On every authenticated request:
req.user = fullUserObjectFromDatabase
```

---

### Complete Working Example (Local Strategy + MongoDB/Mongoose)

```js
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;
const User = require('./models/User'); // Your Mongoose model

// 1. Local Strategy (login logic)
passport.use(new LocalStrategy(async (username, password, done) => {
  try {
    const user = await User.findOne({ username });
    if (!user) return done(null, false, { message: 'Incorrect username' });
    
    const isMatch = await user.comparePassword(password); // your password check
    if (!isMatch) return done(null, false, { message: 'Incorrect password' });
    
    return done(null, user); // Success → goes to serializeUser
  } catch (err) {
    return done(err);
  }
}));

// 2. Serialize User
passport.serializeUser((user, done) => {
  done(null, user.id); // Store only ID
});

// 3. Deserialize User
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user); // Full user → req.user
  } catch (err) {
    done(err);
  }
});
```

---

### Flow Summary

| Step | What Happens                              | Function Called       |
|------|-------------------------------------------|-----------------------|
| 1    | User logs in                              | Strategy (`done(null, user)`) |
| 2    | Login successful                          | `serializeUser`       |
| 3    | Browser stores session cookie             | —                     |
| 4    | User makes another request                | —                     |
| 5    | Session restored                          | `deserializeUser`     |
| 6    | Request continues                         | You can use `req.user`|

---

### Important Notes

- Always store the **smallest possible data** (usually just `id` or `_id`).
- `deserializeUser` runs on **every request**, so keep the database query efficient (or use caching if needed).
- If the user is deleted from the database, call `done(null, false)` or `done(null, null)` so Passport knows the session is invalid.

---

## 2. Comparison with JWT (Is it like storing data in JWT payload?)

**Yes, you’re thinking in the right direction** — there *is* a conceptual similarity, but they’re not exactly the same.

### Quick Comparison

| Aspect                        | Passport (`serializeUser` / `deserializeUser`) | JWT (JSON Web Token)                          |
|-------------------------------|------------------------------------------------|-----------------------------------------------|
| **What is stored**            | Usually only the **user ID**                  | Whatever you put in the **payload** (id, role, email, etc.) |
| **Where is it stored**        | In the **server-side session** (memory, Redis, MongoDB, etc.) | Inside the **token itself** (sent to the client) |
| **How data is retrieved**     | Server looks up the full user using the ID     | Server just **decodes** the token (no DB call needed if you trust the payload) |
| **Stateful vs Stateless**     | **Stateful** (server keeps session data)       | **Stateless** (server doesn’t need to store anything) |
| **Security model**            | Session ID in cookie + data on server          | Token is signed → client holds the data       |

---

### Analogy

- **Passport (session-based)**:
  - `serializeUser` → “I’ll just keep your ID card number”
  - `deserializeUser` → “Let me look up your full details using that ID card number every time you come”

- **JWT**:
  - You put the important info (ID, name, role…) **inside the token** itself.
  - Every time the user sends the token, the server just reads what’s written on it (after verifying the signature). No need to go to the database just to know who the user is.

---

### Key Difference

In Passport sessions:
```js
// You store only this
done(null, user.id);
```

Then on every request you **must** fetch the full user again:
```js
const user = await User.findById(id);  // Database hit
```

In JWT you usually do:
```js
// You put more data in the payload
const token = jwt.sign({ 
  id: user.id, 
  role: user.role,
  email: user.email 
}, secret);
```

Then on every request you just decode it — **no database call** is required just to get basic user info (unless you want the latest data).

---

### Summary Table

| Question                                      | Answer                                                                 |
|-----------------------------------------------|------------------------------------------------------------------------|
| Is it similar to putting data in JWT payload? | **Conceptually yes** (both decide what identifying info to keep)      |
| Is it the same thing?                         | **No** — one is session-based (server-side), the other is token-based (client-side) |
| Can you store more than just ID in serializeUser? | Yes, but not recommended (sessions become heavy)                   |

---

*Document generated from conversation on December 23, 2026*
