# Authentication Technologies: JWT, OAuth 2.0, Passport.js & Better Auth

A practical study guide covering the four technologies, their differences, implementation examples, authentication flows, related concepts, interview questions, and further reading.

---

## Table of contents

1. [The big picture](#1-the-big-picture)
2. [JWT (JSON Web Token)](#2-jwt-json-web-token)
   - [JWT structure](#21-jwt-structure)
   - [JWT authentication flow](#22-how-jwt-authentication-works)
   - [Express implementation](#23-practical-expressjs-implementation)
   - [Access token vs refresh token](#24-access-token-vs-refresh-token)
   - [Advantages and disadvantages](#25-jwt-advantages-and-disadvantages)
3. [OAuth 2.0](#3-oauth-20)
   - [Terminology](#31-oauth-terminology)
   - [Authorization Code flow](#32-how-oauth-20-works)
   - [Grant types](#33-oauth-20-grant-types)
   - [OAuth 2.0 vs JWT](#34-oauth-20-vs-jwt)
   - [OpenID Connect](#35-what-is-openid-connect-oidc)
4. [Passport.js](#4-passportjs)
   - [How it works](#41-how-passportjs-works)
   - [Middleware, strategies, and sessions](#42-three-important-passport-concepts)
   - [Google authentication implementation](#43-practical-passportjs-google-authentication-example)
   - [Advantages and disadvantages](#44-passportjs-advantages-and-disadvantages)
5. [Better Auth](#5-better-auth)
   - [Why use it?](#51-why-would-developers-use-better-auth)
   - [How it works](#52-how-better-auth-works)
   - [Implementation](#53-practical-better-auth-example)
   - [Google login](#54-better-auth-with-google-login)
   - [Advantages and disadvantages](#55-better-auth-advantages-and-disadvantages)
6. [Comparison and choosing a technology](#6-comparing-all-four-technologies)
7. [Related authentication concepts](#7-important-authentication-concepts-for-interviews)
8. [Interview questions](#8-authentication-interview-questions)
9. [Quick revision sheet](#9-quick-revision-sheet)
10. [Official documentation](#10-official-documentation-and-further-reading)

---

# 1. The big picture

JWT, OAuth 2.0, Passport.js, and Better Auth are **not four competing authentication methods**. They solve different problems, although their responsibilities sometimes overlap.

| Technology | What is it? | Main responsibility |
|---|---|---|
| JWT | Token format | Represents authenticated claims |
| OAuth 2.0 | Authorization framework | Allows access to protected resources |
| Passport.js | Node.js authentication middleware | Implements authentication strategies |
| Better Auth | Authentication framework/library | Provides a complete authentication system |

A useful mental model:

- **JWT:** A digital identity card that can be verified.
- **OAuth 2.0:** A system that allows one application to access another application's resources with permission.
- **Passport.js:** A toolbox that helps Express authenticate users using different strategies.
- **Better Auth:** A ready-made authentication system that handles much of the authentication infrastructure for you.

One application can use several of these together. For example:

- Better Auth can manage an application's authentication.
- JWT can represent access tokens.
- OAuth 2.0 can enable Google login.
- Passport.js can implement Google OAuth authentication in an Express application.

---

# 2. JWT (JSON Web Token)

## 2.1 What is JWT?

JWT stands for **JSON Web Token**.

It is a compact, URL-safe format for transferring claims between two parties. In web development, JWTs are commonly used to authenticate users and authorize their requests.

Imagine an application with:

- React frontend
- Node.js + Express backend
- PostgreSQL database

A user logs in using an email and password. The backend verifies the credentials and generates a JWT. The frontend then sends that token with subsequent requests to access protected resources.

## 2.2 JWT structure

A JWT consists of three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

A simplified JWT looks like:

```text
xxxxx.yyyyy.zzzzz
```

### A. Header

The header contains the token type and signing algorithm.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

- `alg`: Algorithm used for signing.
- `typ`: Token type.

### B. Payload

The payload contains claims such as user ID, role, and expiration.

```json
{
  "userId": "12345",
  "email": "user@example.com",
  "role": "admin",
  "iat": 1798000000,
  "exp": 1798003600
}
```

- `userId`: Identifies the user.
- `email`: User's email.
- `role`: User's role.
- `iat`: Issued-at timestamp.
- `exp`: Expiration timestamp.

### C. Signature

The signature is generated using the encoded header, encoded payload, and a secret or private key.

For example, with HS256:

```text
HMACSHA256(
  base64Url(header) + "." +
  base64Url(payload),
  SECRET_KEY
)
```

The signature helps ensure integrity. If somebody modifies the payload, signature verification should fail.

**Important:** JWT payloads are encoded, not encrypted. Anyone possessing a JWT can generally decode its header and payload. Never put passwords, secrets, or sensitive personal information inside it.

## 2.3 How JWT authentication works

Example flow:

```text
1. User / React frontend
   |
   | Enters email and password
   v
2. Express backend
   |
   | Receives credentials
   v
3. Database
   |
   | Finds user and retrieves password hash
   v
4. Express backend
   |
   | Compares password using bcrypt
   | If valid, generates a signed JWT
   v
5. Frontend
   |
   | Receives authentication credential
   v
6. Subsequent API request
   |
   | Sends token
   v
7. Authentication middleware
   |
   | Verifies signature and expiration
   v
8. Protected API
   |
   | Returns authorized resources
```

In more detail:

1. The user submits their email and password.
2. The backend finds the user in the database.
3. The backend compares the submitted password with the stored password hash.
4. If the credentials are valid, the backend generates a JWT.
5. The client stores or receives the authentication credential using an appropriate secure approach.
6. The client sends the credential with a later request.
7. Middleware verifies the token's signature and expiration.
8. If valid, the request can continue to the protected route.

## 2.4 Practical Express.js implementation

### Step 1: Install dependencies

```bash
npm install express jsonwebtoken bcryptjs
```

### Step 2: Login controller

```javascript
import jwt from "jsonwebtoken";
import bcrypt from "bcryptjs";

const login = async (req, res) => {
  const { email, password } = req.body;

  // Find user from database
  const user = await User.findOne({ email });

  if (!user) {
    return res.status(401).json({
      message: "Invalid credentials"
    });
  }

  // Compare password
  const isMatch = await bcrypt.compare(
    password,
    user.password
  );

  if (!isMatch) {
    return res.status(401).json({
      message: "Invalid credentials"
    });
  }

  // Generate JWT
  const token = jwt.sign(
    {
      userId: user._id,
      role: user.role
    },
    process.env.JWT_SECRET,
    {
      expiresIn: "1h"
    }
  );

  res.json({ token });
};
```

What happens here?

- The user submits an email and password.
- The backend searches for the user.
- `bcrypt.compare()` checks the submitted password against the stored hash.
- `jwt.sign()` creates a signed JWT.
- The backend returns the token.

### Step 3: Authentication middleware

This middleware verifies the JWT before allowing access to protected routes.

```javascript
import jwt from "jsonwebtoken";

const authenticate = (req, res, next) => {
  const authHeader = req.headers.authorization;

  const token = authHeader?.startsWith("Bearer ")
    ? authHeader.split(" ")[1]
    : null;

  if (!token) {
    return res.status(401).json({
      message: "Unauthorized"
    });
  }

  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = decoded;

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token"
    });
  }
};
```

The middleware:

1. Reads the `Authorization` header.
2. Extracts the token after `Bearer`.
3. Verifies the token using the signing secret.
4. Places the decoded claims on `req.user`.
5. Calls `next()` if verification succeeds.
6. Returns `401 Unauthorized` if the token is missing or invalid.

### Step 4: Protected route

```javascript
app.get(
  "/api/profile",
  authenticate,
  (req, res) => {
    res.json({
      message: "Welcome to your profile",
      user: req.user
    });
  }
);
```

Only requests with a valid JWT can access this route.

## 2.5 Access token vs refresh token

An access token and a refresh token have different responsibilities.

| Access token | Refresh token |
|---|---|
| Short-lived | Longer-lived |
| Used to access protected APIs | Used to obtain a new access token |
| Expires relatively quickly | Usually has a longer expiration |
| Sent with API requests | Sent to a refresh endpoint |

Typical example:

```text
User logs in
    |
    v
Backend generates:
    |
    +---- Access token (e.g. 15 minutes)
    |
    +---- Refresh token (e.g. 7 days)
                  |
                  v
          Access token expires
                  |
                  v
          Client sends refresh token
                  |
          Backend validates it
                  |
                  v
          New access token issued
                  |
                  v
          Continue using API
```

These lifetimes are illustrative, not mandatory standards.

**Security recommendation:** Keep refresh tokens in appropriately secured HTTP-only cookies, rotate them when used, and maintain server-side revocation where necessary.

## 2.6 JWT advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Stateless verification is possible | Revocation is not automatic |
| Works well with REST APIs | Token theft is dangerous |
| Easy to use across services | Requires careful expiration management |
| Supports signed claims | Payload is not encrypted |
| No session lookup required for basic verification | Logout and revocation can be more complicated |

---

# 3. OAuth 2.0

## 3.1 What is OAuth 2.0?

OAuth 2.0 is an **authorization framework**, not simply a login mechanism.

It allows an application to access resources belonging to a user on another service without receiving the user's password.

Example: You develop an application and want users to connect their Google accounts.

Instead of asking users for their Google email and password, your application redirects them to Google. Google asks the user to grant permission. If the user approves, Google provides an authorization code that your backend can exchange for tokens.

Your application can then access the resources permitted by the granted scope.

Examples of possible permissions:

- Read basic profile information.
- Read an email address.
- Access Google Calendar, if the user grants that permission.

## 3.2 OAuth terminology

| Term | Meaning | Example |
|---|---|---|
| Resource Owner | Person who owns the data | Google user |
| Client | Application requesting permission | Your React application |
| Authorization Server | Server issuing authorization tokens | Google authorization server |
| Resource Server | Server hosting protected resources | Google APIs |
| Access Token | Credential used to access resources | Google API access token |

## 3.3 How OAuth 2.0 works: Authorization Code Flow with PKCE

```text
1. User
   |
   | Clicks "Continue with Google"
   v
2. Your application
   |
   | Redirects browser to Google's authorization endpoint
   v
3. Google Authorization Server
   |
   | User signs in and grants permission
   v
4. Google redirects to your callback URL
   |
   | Returns a temporary authorization code
   v
5. Your backend / OAuth client
   |
   | Exchanges code + PKCE verifier
   v
6. Google Authorization Server
   |
   | Validates request and issues tokens
   v
7. Your backend
   |
   | Uses access token to request permitted resources
   v
8. Google Resource Server
   |
   | Returns authorized information
   v
9. Your application
   |
   | Verifies identity and establishes its own session
   v
   User is logged in to your application
```

Detailed explanation:

**Step 1: User clicks Google login**

Your application redirects the browser to Google's authorization endpoint.

**Step 2: Google authenticates the user**

The user signs in with Google and approves the requested permissions.

**Step 3: Authorization code is returned**

Google redirects the browser to your registered callback URL with a temporary authorization code.

Example:

```text
https://yourapp.com/auth/callback?code=abc123
```

**Step 4: Exchange authorization code**

Your backend exchanges the authorization code for an access token. With PKCE, the client also supplies the original code verifier.

**Step 5: Access protected resources**

Your backend uses the access token to request information from Google APIs.

**Step 6: Create your application's session**

For a normal login experience, your application can use the verified Google identity to find or create a local user and establish its own session.

Important distinction:

**Google authenticates the user, while your application establishes its own authentication session.**

## 3.4 OAuth 2.0 grant types

| Grant type | Purpose |
|---|---|
| Authorization Code | User-authorized access through a browser-based redirect |
| Authorization Code + PKCE | Secure authorization code flow, particularly important for public clients |
| Client Credentials | Server-to-server access without a user |
| Refresh Token | Obtain new access tokens when supported |
| Implicit | Legacy browser-based flow; generally avoid in modern applications |
| Resource Owner Password Credentials | Deprecated; should not be used in new applications |

## 3.5 OAuth 2.0 vs JWT

| JWT | OAuth 2.0 |
|---|---|
| Token format | Authorization framework |
| Defines how claims can be represented | Defines how authorization is delegated |
| Can be signed and verified | Can use JWT or opaque access tokens |
| Can be used without OAuth | Can use JWT tokens as part of its implementation |

**Remember:** OAuth 2.0 does not require JWT. An OAuth access token can be an opaque string.

## 3.6 What is OpenID Connect (OIDC)?

OpenID Connect is an identity layer built on top of OAuth 2.0.

OAuth 2.0 primarily handles delegated authorization. OIDC adds standardized user authentication.

For example, when you use Google Sign-In, OpenID Connect can provide an ID token containing identity claims about the authenticated user.

| Token | Purpose |
|---|---|
| Access Token | Access protected resources |
| ID Token | Communicate the authenticated user's identity |
| Refresh Token | Obtain new access tokens |

An ID token is generally a JWT. An access token is not necessarily a JWT.

---

# 4. Passport.js

## 4.1 What is Passport.js?

Passport.js is authentication middleware for Node.js applications. It is commonly used with Express.js.

Its primary responsibility is to authenticate incoming requests using different authentication strategies.

Think of Passport.js as a **plug-and-play authentication system**.

Instead of implementing every authentication mechanism yourself, you can install a Passport strategy for the mechanism you want.

| Strategy | Purpose |
|---|---|
| `passport-local` | Email/username and password authentication |
| `passport-google-oauth20` | Google OAuth 2.0 integration |
| `passport-github2` | GitHub authentication |
| `passport-jwt` | Authenticate requests using JWT |
| `passport-facebook` | Facebook authentication |

Passport is modular: strategies are generally installed separately.

## 4.2 How Passport.js works

Example: Google login in an Express application.

```text
1. React frontend
   |
   | User clicks Continue with Google
   v
2. Express + Passport.js
   |
   | GET /auth/google
   | Passport starts Google authentication strategy
   v
3. Google
   |
   | User authenticates and grants permission
   v
4. Google redirects to callback URL
   |
   | Returns authorization code
   v
5. Passport Google Strategy
   |
   | Exchanges code and obtains provider profile
   v
6. Verify callback
   |
   | Finds or creates user in your database
   v
7. Passport session (if configured)
   |
   | Establishes login session
   v
8. User is authenticated
   |
   | Redirects to application dashboard
```

## 4.3 Three important Passport concepts

### A. Middleware

Passport works as middleware in Express.

Example:

```javascript
app.post(
  "/login",
  passport.authenticate("local"),
  (req, res) => {
    res.json({
      message: "Login successful",
      user: req.user
    });
  }
);
```

Here:

- `passport.authenticate()` is middleware.
- It checks the user's credentials.
- If authentication succeeds, it makes the authenticated user available through `req.user`.
- It then passes control to the next middleware.

### B. Strategies

A strategy defines how authentication happens.

**Local Strategy**

The user provides an email or username and password. Passport verifies those credentials using your database.

**Google Strategy**

Passport redirects the user to Google and handles the OAuth callback.

**JWT Strategy**

Passport extracts a JWT from an incoming request and verifies it.

The important point is that Passport itself does not decide which authentication mechanism to use. You choose the strategy.

### C. Sessions

Passport can manage login sessions.

Two important functions are:

```javascript
passport.serializeUser()
passport.deserializeUser()
```

**serializeUser()**

After successful login, Passport decides what user information should be stored in the session.

```javascript
passport.serializeUser((user, done) => {
  done(null, user.id);
});
```

Here, only the user ID is stored in the session.

**deserializeUser()**

When another request arrives with a valid session cookie, Passport retrieves the stored user ID and loads the user.

```javascript
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user);
  } catch (error) {
    done(error);
  }
});
```

The relationship:

- Serialization: User object → Session identifier/data.
- Deserialization: Session identifier/data → User object.

## 4.4 Practical Passport.js Google authentication example

### Step 1: Install packages

```bash
npm install passport passport-google-oauth20 express-session
```

### Step 2: Configure Passport

```javascript
import passport from "passport";
import { Strategy as GoogleStrategy } from
  "passport-google-oauth20";

passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: "/auth/google/callback"
    },

    async (accessToken, refreshToken, profile, done) => {
      try {
        let user = await User.findOne({
          googleId: profile.id
        });

        if (!user) {
          user = await User.create({
            googleId: profile.id,
            name: profile.displayName,
            email: profile.emails?.[0]?.value
          });
        }

        done(null, user);
      } catch (error) {
        done(error);
      }
    }
  )
);
```

The callback:

```javascript
async (accessToken, refreshToken, profile, done)
```

is called the **verify callback**.

Passport provides information from the Google authentication process to this callback. You use that information to find or create a user in your database.

### Step 3: Configure sessions

```javascript
import session from "express-session";

app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      sameSite: "lax"
    }
  })
);

app.use(passport.initialize());
app.use(passport.session());

passport.serializeUser((user, done) => {
  done(null, user.id);
});

passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user);
  } catch (error) {
    done(error);
  }
});
```

For production, use a proper persistent session store rather than Express's default in-memory store.

### Step 4: Create authentication routes

```javascript
app.get(
  "/auth/google",
  passport.authenticate("google", {
    scope: ["profile", "email"]
  })
);

app.get(
  "/auth/google/callback",
  passport.authenticate("google", {
    failureRedirect: "/login"
  }),
  (req, res) => {
    res.redirect("/dashboard");
  }
);
```

### Step 5: Protected route

```javascript
app.get("/profile", (req, res) => {
  if (!req.isAuthenticated()) {
    return res.status(401).json({
      message: "Please login"
    });
  }

  res.json({
    user: req.user
  });
});
```

Now your Express application can authenticate users through Google using Passport.js.

**Production note:** This is a learning example. Production applications should also configure OAuth state protection, secure deployment cookies, account-linking rules, and robust session storage.

## 4.5 Passport.js advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Highly flexible | Requires configuration |
| Supports many strategies | Additional packages required |
| Integrates naturally with Express | You manage much of the authentication logic |
| Supports sessions and token authentication | Database integration is your responsibility |
| Good for custom authentication workflows | More boilerplate than an integrated auth framework |

---

# 5. Better Auth

## 5.1 What is Better Auth?

Better Auth is a modern authentication framework for JavaScript and TypeScript applications.

Unlike Passport.js, which mainly provides authentication middleware and strategies, Better Auth offers a more complete authentication solution.

It can handle:

- User registration.
- Login and logout.
- Password hashing.
- Session management.
- Cookie management.
- Email verification.
- Password reset.
- Social login.
- Account linking.
- Two-factor authentication through extensions.
- Passkeys through extensions.

It also supports plugins to extend authentication functionality.

## 5.2 Why would developers use Better Auth?

Imagine you are building a MERN application.

Without an authentication framework, you may need to implement:

1. User registration.
2. Password hashing with bcrypt.
3. Login verification.
4. Access token generation.
5. Refresh token generation.
6. Cookie configuration.
7. Session handling.
8. Logout functionality.
9. Email verification.
10. Password reset.
11. Google authentication.

That's a considerable amount of code.

Better Auth provides built-in functionality for many of these responsibilities. Instead of manually implementing everything, you configure the framework and use its APIs.

**Think of Better Auth as an authentication solution that handles much of the repetitive infrastructure for you.**

## 5.3 How Better Auth works

Example: React + Express + PostgreSQL application.

```text
1. React frontend
   |
   | User submits registration or login form
   v
2. Better Auth server
   |
   | Validates request and performs authentication
   v
3. Database
   |
   | Stores or retrieves user and session information
   v
4. Better Auth
   |
   | Creates and manages authentication session
   v
5. Browser
   |
   | Receives and stores HTTP-only session cookie
   v
6. Subsequent request
   |
   | Browser sends cookie
   v
7. Better Auth
   |
   | Validates session and identifies user
   v
8. Protected application resources
   |
   | Returns permitted data
```

The most important concept:

**Better Auth primarily uses sessions for its standard authentication flow. It does not mean every authenticated request must use a JWT.**

Its JWT plugin is an additional feature for services that need JWT tokens.

## 5.4 Practical Better Auth example

### Step 1: Install Better Auth

```bash
npm install better-auth
```

### Step 2: Configure Better Auth

Create `lib/auth.ts`:

```typescript
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: {
    // Configure your supported database adapter
  },

  emailAndPassword: {
    enabled: true
  }
});
```

This enables email/password authentication. The actual database adapter must be configured for your database.

### Step 3: Configure the API handler

For an Express application, Better Auth can be mounted as a request handler.

```typescript
import express from "express";
import { toNodeHandler } from "better-auth/node";
import { auth } from "./lib/auth";

const app = express();

// Mount before express.json()
app.all(
  "/api/auth/*",
  toNodeHandler(auth)
);

app.use(express.json());
```

The exact integration and routing details should follow the current framework-specific documentation.

### Step 4: Create the frontend client

```typescript
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient({
  baseURL: "http://localhost:3000"
});
```

### Step 5: Register a user

```typescript
const { data, error } =
  await authClient.signUp.email({
    name: "Abdullah",
    email: "abdullah@example.com",
    password: "StrongPassword123"
  });

if (error) {
  console.log(error.message);
}
```

### Step 6: Login

```typescript
const { data, error } =
  await authClient.signIn.email({
    email: "abdullah@example.com",
    password: "StrongPassword123"
  });
```

### Step 7: Get the current session

```typescript
const { data, error } =
  await authClient.getSession();

console.log(data?.user);
console.log(data?.session);
```

### Step 8: Logout

```typescript
await authClient.signOut();
```

Notice what we did not manually write:

- `bcrypt.compare()`
- `jwt.sign()`
- `jwt.verify()`
- `serializeUser()`
- `deserializeUser()`
- Custom login and registration controllers.

Better Auth handles the relevant authentication operations internally.

These are learning examples; configure a real database adapter and follow the current documentation for the version and framework being used.

## 5.5 Better Auth with Google login

You can configure Google as a social authentication provider.

Server configuration:

```typescript
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: {
    // Your database configuration
  },

  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!
    }
  }
});
```

Frontend:

```typescript
await authClient.signIn.social({
  provider: "google"
});
```

What happens internally?

1. User clicks Google login.
2. Better Auth initiates the OAuth 2.0 / OIDC flow.
3. Google authenticates the user.
4. Google redirects back to Better Auth.
5. Better Auth verifies the provider response.
6. Better Auth finds or creates the local user.
7. Better Auth creates its own application session.
8. User is authenticated in your application.

This is an example of how two technologies work together:

**Better Auth + OAuth 2.0 + OpenID Connect.**

## 5.6 Better Auth advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Less authentication boilerplate | Less control over internal implementation |
| Built-in email/password authentication | Requires learning its APIs and configuration |
| Built-in social authentication support | Framework integration must be configured correctly |
| Session management included | Migration and customization require planning |
| Extensible plugin architecture | May be more than needed for a simple project |
| Works with modern TypeScript applications | Depends on supported adapters and integrations |

---

# 6. Comparing all four technologies

## 6.1 JWT vs OAuth 2.0 vs Passport.js vs Better Auth

| Feature | JWT | OAuth 2.0 | Passport.js | Better Auth |
|---|---|---|---|---|
| Type | Token format | Authorization framework | Middleware | Authentication framework |
| Primary purpose | Represent claims | Delegate access | Authenticate requests | Manage authentication |
| Google login | Not by itself | Enables delegated authorization | Through a strategy | Built-in provider integration |
| Password login | Can be used after login | Not its main purpose | Local strategy | Built-in |
| Session management | Not inherently | Not inherently | Optional integration | Built-in |
| Token verification | JWT libraries | Depends on token type | Strategies | Framework-managed |
| Flexibility | High | Standardized protocol | Very high | Configuration and plugins |
| Typical use | API authentication | Third-party authorization | Express applications | Modern JS/TS applications |

## 6.2 Can we use all four together?

Yes.

Imagine you're building a large event management application.

You could use:

- **Better Auth** for user registration, login, and session management.
- **OAuth 2.0 / OIDC** for Google login.
- **JWT** for communication with an external service.
- **Passport.js** for a separate Express service that needs to authenticate incoming JWTs.

However, you generally wouldn't need to install both Passport.js and Better Auth just to handle the same login system.

They can overlap, so choose the architecture based on your requirements.

## 6.3 Which one should you choose?

| Requirement | Suitable choice |
|---|---|
| Understand token-based authentication | JWT |
| Google/GitHub delegated access | OAuth 2.0 + OIDC |
| Flexible authentication in Express | Passport.js |
| Build authentication quickly | Better Auth |
| Custom authentication middleware | Passport.js |
| Built-in sessions, email login and social login | Better Auth |

Suggested learning order:

1. **JWT:** Build registration, login, access tokens, refresh tokens, and logout manually.
2. **OAuth 2.0 + OIDC:** Implement Google login and understand authorization codes, scopes, and ID tokens.
3. **Passport.js:** Build local authentication and Google authentication using strategies.
4. **Better Auth:** Rebuild the same authentication functionality with a framework and compare how much boilerplate disappears.

This approach helps you understand not just how to use authentication libraries, but also what happens internally.

---

# 7. Important authentication concepts for interviews

## 7.1 Authentication vs Authorization

These two terms are frequently confused.

**Authentication:** Who are you?

**Authorization:** What are you allowed to do?

Example: Imagine an event management application.

1. A user logs in using email and password.
2. The application verifies their identity.
3. The application checks whether they have the ADMIN role.
4. Only admins can delete events.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Happens first | Usually follows authentication |
| Login | Role/permission checking |
| Failed authentication commonly returns 401 | Authenticated but insufficient permission commonly returns 403 |

Example:

```javascript
const authorizeAdmin = (req, res, next) => {
  if (req.user.role !== "ADMIN") {
    return res.status(403).json({
      message: "Access forbidden"
    });
  }

  next();
};
```

Usage:

```javascript
app.delete(
  "/api/events/:id",
  authenticate,
  authorizeAdmin,
  deleteEvent
);
```

Authentication identifies the user. Authorization checks whether the user is allowed to perform the requested operation.

## 7.2 Session-based vs Token-based authentication

| Session-based | Token-based |
|---|---|
| Server maintains session state | Can be stateless |
| Session ID is sent through a cookie | Token is sent through a cookie or Authorization header |
| Server looks up session | Signed JWT can be verified locally |
| Logout can invalidate the server session | JWT remains valid until expiration unless additional revocation mechanisms exist |
| Common with Passport and Better Auth | Common with JWT-based API systems |

Important distinction: A cookie is a way to store and transport a credential. It is not itself an authentication protocol.

A session cookie might contain a random session identifier, while another cookie might contain a JWT.

## 7.3 What is an HTTP-only Cookie?

An HTTP-only cookie is a cookie that JavaScript running in the browser cannot read through `document.cookie`.

Example:

```javascript
res.cookie("refreshToken", token, {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  maxAge: 7 * 24 * 60 * 60 * 1000
});
```

Why use it?

Suppose an attacker injects malicious JavaScript through an XSS vulnerability. If the authentication credential is accessible through JavaScript, the attacker may steal it.

An HTTP-only cookie reduces this particular risk.

However, it does not eliminate XSS or CSRF risks. You still need appropriate CSRF protection, origin controls, secure cookie settings, and HTTPS.

## 7.4 What is CORS?

CORS stands for Cross-Origin Resource Sharing.

Suppose:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:3000
```

These are different origins.

If the frontend needs to communicate with the backend using cookies, you need appropriate CORS configuration.

Example:

```javascript
app.use(
  cors({
    origin: "http://localhost:5173",
    credentials: true
  })
);
```

Frontend:

```javascript
fetch("http://localhost:3000/api/profile", {
  credentials: "include"
});
```

The backend must also configure compatible cookie attributes, including `SameSite` and `Secure`, according to the deployment environment.

## 7.5 What is RBAC?

RBAC stands for Role-Based Access Control.

It means users receive permissions according to their roles.

Example:

| Role | Permissions |
|---|---|
| ADMIN | Manage all users and events |
| HOST | Create and manage own events |
| USER | Browse and participate in events |

Authentication identifies the user, while RBAC controls what that user can do.

---

# 8. Authentication interview questions

These 20 questions range from beginner to intermediate and advanced.

## 8.1 Beginner-level questions

### Q1. What is authentication?

Authentication is the process of verifying a user's identity using credentials such as passwords, tokens, or biometric information.

### Q2. What is authorization?

Authorization determines what resources or operations an authenticated user is allowed to access.

### Q3. What is JWT?

JWT is a compact, URL-safe token format used to represent claims between parties. It can be signed to protect integrity.

### Q4. What are the three parts of JWT?

Header, Payload, and Signature.

### Q5. Is JWT encrypted?

Not necessarily. A typical signed JWT is encoded and signed, not encrypted. Its payload can be decoded by anyone possessing it.

### Q6. What is OAuth 2.0?

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources with permission.

### Q7. What is Passport.js?

Passport.js is authentication middleware for Node.js that uses different strategies to authenticate incoming requests.

### Q8. What is Better Auth?

Better Auth is an authentication framework that provides built-in features such as email/password login, sessions, and social authentication.

## 8.2 Intermediate-level questions

### Q9. What is the difference between JWT and OAuth 2.0?

JWT is a token format, whereas OAuth 2.0 is an authorization framework. OAuth can use JWT or opaque tokens.

### Q10. What is the difference between access and refresh tokens?

An access token is used to access protected resources. A refresh token is used to obtain new access tokens.

### Q11. What is the difference between authentication and authorization?

Authentication verifies identity, whereas authorization determines permissions.

### Q12. What happens when a JWT expires?

The server rejects the expired JWT. If the application has a valid refresh token, it can request a new access token.

### Q13. What is the purpose of `serializeUser()` and `deserializeUser()` in Passport?

Serialization stores the necessary user identifier or data in the session. Deserialization retrieves the user from that information on subsequent requests.

### Q14. Can OAuth 2.0 work without JWT?

Yes. OAuth 2.0 does not mandate JWT. Access tokens can also be opaque strings.

### Q15. What is OpenID Connect?

OIDC is an identity layer on top of OAuth 2.0 that provides standardized authentication and identity information.

### Q16. What is the difference between session-based and token-based authentication?

Session-based authentication maintains server-side session state. Token-based authentication uses credentials such as JWTs, which can be verified without a session lookup.

## 8.3 Advanced-level questions

### Q17. How do you securely store JWTs in a web application?

A common approach is to store sensitive authentication credentials in appropriately configured HTTP-only, Secure cookies, with suitable CSRF protection. Avoid storing long-lived credentials in localStorage when possible.

### Q18. How do you invalidate a JWT before its expiration?

Possible approaches include:

- Maintain a token denylist.
- Use short-lived access tokens.
- Rotate refresh tokens.
- Revoke refresh-token sessions.
- Maintain a token version or user session state.

### Q19. What is the difference between OAuth 2.0 and OpenID Connect?

OAuth 2.0 handles delegated authorization. OIDC adds authentication and standardized identity claims.

### Q20. Why would you choose Better Auth over Passport.js?

Better Auth provides an integrated authentication framework with features such as session management, email/password authentication, and social login. Passport provides a flexible middleware and strategy-based approach, which is useful when building custom authentication workflows.

---

# 9. Quick revision sheet

## 9.1 Remember these differences

| Technology | Remember it as | Core idea |
|---|---|---|
| JWT | Token format | A format for representing claims in a token |
| OAuth 2.0 | Authorization framework | Delegated authorization to access protected resources |
| Passport.js | Authentication middleware | Middleware with configurable strategies |
| Better Auth | Authentication framework | Integrated authentication framework |

## 9.2 The most important relationship

```text
                 AUTHENTICATION SYSTEM
                          |
           +--------------+--------------+
           |              |              |
       Credentials    Social Login    Sessions
           |              |              |
       JWT / Session   OAuth 2.0       Session ID
                          |
                         OIDC
                          |
                 Identity information

   Passport.js = Authentication middleware
   Better Auth  = Integrated authentication framework
```

## 9.3 Final interview tip

If an interviewer asks:

**"Are JWT, OAuth, Passport.js, and Better Auth alternatives to each other?"**

A good answer:

"No. JWT is a token format, OAuth 2.0 is an authorization framework, Passport.js is authentication middleware, and Better Auth is an authentication framework. They can work together in the same application, depending on the architecture."

Understanding this distinction, demonstrating the four flows, and implementing a basic login system using JWT and Passport gives you a solid foundation for backend authentication interviews.

---

# 10. Official documentation and further reading

Bookmark these resources:

1. [RFC 7519 – JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — JWT specification.
2. [RFC 6749 – OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) — OAuth 2.0 specification.
3. [OpenID Connect – How it works](https://openid.net/developers/how-connect-works/) — Authentication on top of OAuth.
4. [Passport.js Documentation](https://www.passportjs.org/) — Authentication, middleware, strategies, and sessions.
5. [Passport.js Strategies](https://www.passportjs.org/concepts/authentication/strategies/) — Different authentication strategies.
6. [Better Auth Documentation](https://better-auth.com/docs) — Installation, configuration, and authentication.
7. [Better Auth OAuth Documentation](https://better-auth.com/docs/concepts/oauth) — Social login and OAuth concepts.
8. [Better Auth JWT Plugin](https://better-auth.com/docs/plugins/jwt) — JWT integration.

---

## Suggested practical learning path

To turn this theory into practical backend knowledge, build one small authentication project in stages:

- **Stage 1:** Implement email/password registration and login using bcrypt and JWT.
- **Stage 2:** Add access-token and refresh-token handling, logout, and protected routes.
- **Stage 3:** Add Google login using OAuth 2.0 and OpenID Connect.
- **Stage 4:** Reimplement local and Google authentication using Passport.js.
- **Stage 5:** Rebuild the authentication functionality using Better Auth.
- **Stage 6:** Compare the amount of code, session handling, security configuration, and customization each approach requires.

The goal is to understand both the underlying authentication concepts and the abstractions provided by authentication libraries and frameworks.
