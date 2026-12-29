# Session, Cookie, and Token Authentication

A complete study note covering the concepts discussed in this chat, with
Express.js examples, request flows, comparisons, Django equivalents,
access/refresh tokens, and a knowledge-check quiz.

## 1. What is Authentication?

**Authentication** means verifying **who you are**.

For example, in a web application:

1.  You enter your email and password.
2.  The backend checks whether the credentials are valid.
3.  If they are valid, the backend authenticates you.
4.  You can then access protected routes such as `/dashboard` and
    `/profile`.

### The HTTP problem: statelessness

HTTP is a **stateless protocol**. This means the server does not
automatically remember that two separate requests came from the same
authenticated user.

For example:

``` http
GET /profile
GET /dashboard
```

Each HTTP request is independent. The server needs a way to recognize
the user across requests.

This is where **sessions, cookies, and tokens** are used.

------------------------------------------------------------------------

## 2. What is a Session?

A **session** is a way to maintain a user's authentication state across
multiple HTTP requests.

Think of a university library:

-   You register at the reception.
-   The library creates a record for you.
-   You receive an ID card.
-   Whenever you enter, you show the card.
-   The receptionist checks the library's records to verify you.

This is similar to session-based authentication.

**The server stores the user's session information.** The browser
usually stores only a session identifier.

### 2.1 Step 1: The user logs in

The frontend sends credentials:

``` http
POST /login
Content-Type: application/json
```

``` json
{
  "email": "user@gmail.com",
  "password": "123456"
}
```

The backend verifies the credentials. If they are valid, it creates a
session record, conceptually like:

``` js
{
  sessionId: "abc123",
  userId: 101,
  email: "user@gmail.com",
  isAuthenticated: true
}
```

The session data is stored on the server, commonly in:

-   Redis
-   A database
-   In-memory storage (usually only for development/testing)

### 2.2 Step 2: The server sends a Session ID

The server does not need to send the entire session object to the
browser. It sends a session ID, commonly in a cookie:

``` http
Set-Cookie: sessionId=abc123
```

The browser stores the cookie.

### 2.3 Step 3: The user makes another request

The browser requests a protected resource:

``` http
GET /dashboard
Cookie: sessionId=abc123
```

The server reads the session ID and looks it up in its session store.

Conceptual Express-style code:

``` js
const session = await sessionStore.get("abc123");

if (session && session.isAuthenticated) {
  return res.json({
    message: "Welcome to dashboard"
  });
}

return res.status(401).json({
  message: "Unauthorized"
});
```

The server can now identify the authenticated user because the session
ID points to the server-side session record.

### 2.4 Session authentication flow

1.  React sends the user's email and password to `POST /login`.
2.  Express validates the credentials.
3.  Express creates a session.
4.  The session is stored on the server, for example in Redis.
5.  The server sends the session ID to the browser, usually through a
    cookie.
6.  The browser automatically sends the matching cookie with later
    requests.
7.  Express reads the session ID and looks up the session.
8.  If the session is valid, the request is allowed.

``` text
React Frontend
      |
      | POST /login (credentials)
      v
Express Backend
      |
      | Creates session
      v
Session Store (Redis / Database)
      |
      | Session ID returned in cookie
      v
Browser stores cookie: sessionId=abc123
      |
      | Later request automatically includes cookie
      v
Express Backend
      |
      | Looks up session ID
      v
Authenticated user / protected route
```

------------------------------------------------------------------------

## 3. What is a Cookie?

A **cookie** is a small piece of data stored in the user's browser. The
browser can send it back to the server with later requests that match
the cookie's scope.

A cookie can store a session ID, a JWT, or other information. It is not
itself the same thing as a session.

### 3.1 How a cookie works

There are two important HTTP headers.

**1. `Set-Cookie`**

The server sends this response header to create or update a cookie in
the browser:

``` http
HTTP/1.1 200 OK
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

**2. `Cookie`**

The browser sends the cookie back on a matching request:

``` http
GET /dashboard
Cookie: sessionId=abc123
```

### 3.2 Important cookie attributes

  -----------------------------------------------------------------------
  Attribute                           Purpose
  ----------------------------------- -----------------------------------
  `HttpOnly`                          Prevents page JavaScript from
                                      reading the cookie. This helps
                                      protect it from being stolen
                                      through JavaScript in an XSS
                                      attack.

  `Secure`                            Restricts the cookie to HTTPS
                                      connections.

  `SameSite`                          Controls whether the browser sends
                                      the cookie in cross-site contexts.
                                      It helps mitigate CSRF risks.

  `Max-Age`                           Specifies how long the cookie
                                      should live, in seconds.

  `Path`                              Specifies the URL paths for which
                                      the cookie is sent.

  `Domain`                            Specifies the domain scope for
                                      which the cookie is sent.
  -----------------------------------------------------------------------

Cookie security requires choosing appropriate attributes for the
application. `HttpOnly` does not prevent CSRF by itself, and `SameSite`
settings need to match the application's deployment and cross-site
requirements.

### 3.3 Session vs Cookie

They are not the same:

-   **Session:** Authentication state/data maintained by the server.
-   **Cookie:** A browser storage and transport mechanism that can carry
    a session ID or other data.

A typical session-based system stores the session on the server and
stores only its identifier in the browser cookie.

------------------------------------------------------------------------

## 4. What is a Token?

A **token** is a piece of data representing authentication-related
information or authority.

A commonly used token format in web applications is the **JSON Web Token
(JWT)**.

With JWT-based authentication, the server can often verify the token's
signature and claims without looking up a session record on every API
request. This is commonly called stateless access-token verification. It
does not mean that every token-based system is entirely stateless:
refresh-token storage, revocation lists, or other server-side controls
may still be used.

### 4.1 Step 1: The user logs in

React sends credentials:

``` http
POST /login
Content-Type: application/json
```

``` json
{
  "email": "user@gmail.com",
  "password": "123456"
}
```

Express checks the credentials.

### 4.2 Step 2: The server generates a JWT

Example using the `jsonwebtoken` package:

``` js
import jwt from "jsonwebtoken";

const token = jwt.sign(
  {
    userId: 101,
    email: "user@gmail.com"
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "15m"
  }
);
```

The token has three parts separated by dots:

``` text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJ1c2VySWQiOjEwMSwiZW1haWwiOiJ1c2VyQGdtYWlsLmNvbSJ9
.
signature
```

### 4.3 The three parts of a JWT

``` text
HEADER.PAYLOAD.SIGNATURE
```

**1. Header**

Contains metadata such as the token type and signing algorithm.

**2. Payload**

Contains claims, such as a user ID, email, role, and expiration time.

**3. Signature**

Allows the server to verify that the token has not been altered and was
signed with the expected key.

> Important: A typical signed JWT is encoded, not encrypted. Anyone who
> obtains it can usually decode and read its payload. Do not put
> passwords, secrets, or sensitive private information in the payload.

### 4.4 Step 3: The server sends the token to the frontend

One possible response is:

``` json
{
  "message": "Login successful",
  "accessToken": "eyJhbGciOiJIUzI1Ni..."
}
```

The frontend receives the access token and stores it according to the
application's security strategy.

### 4.5 Step 4: The frontend sends the token with another request

For example:

``` http
GET /dashboard
Authorization: Bearer eyJhbGciOiJIUzI1Ni...
```

The token is sent in the `Authorization` header using the `Bearer`
scheme.

### 4.6 Step 5: The backend verifies the token

Example Express middleware:

``` js
import jwt from "jsonwebtoken";

const authMiddleware = (req, res, next) => {
  const authHeader = req.headers.authorization;

  const token = authHeader?.split(" ")[1];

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

Protect a route with the middleware:

``` js
app.get(
  "/dashboard",
  authMiddleware,
  (req, res) => {
    res.json({
      message: "Welcome to dashboard",
      user: req.user
    });
  }
);
```

The middleware verifies the signature and relevant claims such as
expiration. If valid, it attaches the decoded claims to `req.user` and
calls `next()`.

### 4.7 Token authentication flow

1.  React sends credentials to `POST /login`.
2.  Express validates the credentials.
3.  Express generates a JWT.
4.  The server returns the token.
5.  React stores the token according to the security strategy.
6.  React sends it in the `Authorization: Bearer ...` header for
    protected API requests.
7.  Express verifies the token.
8.  If it is valid, the request proceeds.

``` text
React Frontend
      |
      | POST /login (credentials)
      v
Express Backend
      |
      | Validates credentials and signs JWT
      v
React Frontend receives access token
      |
      | Authorization: Bearer <token>
      v
Express Backend
      |
      | Verifies signature and expiration
      v
Protected route / authenticated request
```

------------------------------------------------------------------------

## 5. Session vs Cookie vs Token

  -------------------------------------------------------------------------
  Feature           Session           Cookie              Token (e.g. JWT)
  ----------------- ----------------- ------------------- -----------------
  What is it?       Server-side       Browser             Authentication
                    authentication    storage/transport   credential or
                    state             mechanism           claims-bearing
                                                          value

  Stored where?     Usually on the    In the browser      Depends on the
                    server                                design; may be
                                                          held in memory or
                                                          a cookie

  Contains user     Can contain       Depends on the      JWT payload can
  information?      user/session      cookie's value      contain claims
                    information                           

  Automatically     Not by itself;    Yes, on matching    Not automatically
  sent?             its ID is         requests according  when kept in
                    commonly sent in  to cookie rules     memory; the
                    a cookie                              client typically
                                                          attaches it to a
                                                          request

  Server lookup     Usually a         Depends on what the A JWT can often
  needed?           session-store     cookie contains     be verified
                    lookup                                without a session
                                                          lookup

  Can expire?       Yes               Yes                 Yes
  -------------------------------------------------------------------------

Remember:

-   **Session** remembers the authenticated user on the server.
-   **Cookie** helps the browser store and carry information between
    requests.
-   **Token** carries authentication-related information or authority
    that the server can validate.

A cookie and a token are not mutually exclusive. A JWT can be stored in
a cookie, and a session ID is commonly stored in a cookie.

------------------------------------------------------------------------

## 6. Session-based vs Token-based Authentication

### 6.1 Session-based authentication

The browser stores a session ID, usually in a cookie. The server uses
that ID to look up the session record.

``` text
Browser
  |
  | sessionId=abc123 (cookie)
  v
Express Server
  |
  | Looks up session ID
  v
Redis / Database
  |
  | Session data, e.g. { userId: 101 }
  v
Authenticated request
```

### 6.2 Token-based authentication

The client sends a token. The server verifies the token's signature and
claims.

``` text
Browser / React
  |
  | Authorization: Bearer JWT
  v
Express Server
  |
  | Verifies JWT signature and expiration
  v
Authenticated request (if valid)
```

### 6.3 Which one is better?

Neither is universally better.

-   **Session-based authentication** is straightforward and offers
    centralized session control. The server can invalidate a session by
    deleting it from the session store.
-   **JWT authentication** is useful for APIs, distributed systems, and
    stateless access-token verification.
-   **JWT revocation** can be more complicated if the server does not
    keep any state. Short-lived access tokens, refresh-token rotation,
    and server-side refresh-token controls are common ways to manage
    this.

The choice depends on the application's architecture, security
requirements, deployment, and operational needs.

------------------------------------------------------------------------

## 7. Access Token and Refresh Token

A common question is: if an access token expires after 15 minutes, does
the user need to log in again every 15 minutes?

Not necessarily. Applications often use two tokens with different
purposes.

### 7.1 Access Token

-   Short-lived.
-   Used to access protected APIs.
-   Example lifetime: 15 minutes.
-   Sent with API requests, often through the `Authorization` header.

### 7.2 Refresh Token

-   Longer-lived than the access token.
-   Used to obtain a new access token.
-   Example lifetime: 7 days.
-   Should be securely stored and managed.
-   Commonly validated and tracked server-side so it can be rotated or
    revoked.

Example conceptually:

``` json
{
  "accessToken": "short-lived-token",
  "refreshToken": "long-lived-token"
}
```

### 7.3 Typical access/refresh flow

1.  The user logs in.
2.  The server generates an access token and a refresh token.
3.  The access token is used to access protected APIs.
4.  The access token expires.
5.  An API request may receive a `401 Unauthorized` response because the
    access token is expired.
6.  The frontend sends the refresh token to an endpoint such as
    `/refresh-token`.
7.  The backend validates the refresh token.
8.  If it is valid, the backend issues a new access token. Depending on
    the design, it may also rotate the refresh token.
9.  The user can continue without entering credentials again.

``` text
Login
  |
  v
Server issues access token + refresh token
  |
  v
Access token used for protected APIs
  |
  v
Access token expires
  |
  v
Client sends refresh token to /refresh-token
  |
  v
Backend validates refresh token
  |
  v
New access token issued
  |
  v
Client continues using the application
```

### 7.4 A common browser storage strategy

For a production browser application, one common approach is:

-   Keep the access token in memory.
-   Store the refresh token in an `HttpOnly`, `Secure` cookie, with an
    appropriate `SameSite` policy.
-   Validate refresh tokens server-side.
-   Rotate refresh tokens and support revocation.
-   Protect cookie-based refresh endpoints against CSRF according to the
    application's deployment and cookie settings.

This is a common strategy, not the only possible design. Avoid storing
long-lived sensitive tokens in browser `localStorage` when a safer
design is available, because JavaScript-accessible storage can be
exposed if an XSS vulnerability occurs.

------------------------------------------------------------------------

## 8. How does this relate to Django?

The concepts are similar across Express.js and Django.

  -----------------------------------------------------------------------
  Express.js                          Django equivalent
  ----------------------------------- -----------------------------------
  `express-session`                   Django Session Framework

  `req.session`                       `request.session`

  `cookie-parser` / cookie handling   Django exposes cookies through
                                      `request.COOKIES` and provides
                                      cookie response methods

  `jsonwebtoken`                      A JWT library such as Simple JWT

  Authentication middleware           Django Authentication Middleware /
                                      Django REST Framework
                                      authentication classes
  -----------------------------------------------------------------------

### 8.1 Django session example

Django has built-in session support. A simplified login example is:

``` python
from django.contrib.auth import login

def login_view(request):
    login(request, user)
```

Django creates/manages the session and its session cookie through its
authentication and session framework.

### 8.2 Django REST Framework JWT

With Django REST Framework and a library such as Simple JWT, an API can
use JWT-based authentication instead of the traditional
session-authentication approach.

------------------------------------------------------------------------

## 9. Knowledge-check Quiz

Try answering these questions before checking the explanations.

### Question 1

Where is session data generally stored in session-based authentication?

-   A. Browser `localStorage`
-   B. Server-side session store
-   C. Inside the URL

**Correct answer: B --- Server-side session store.**

The server stores the session data, while the browser typically holds
its session ID.

### Question 2

What is the primary purpose of a cookie?

-   A. Store data in the browser and send it with matching requests
-   B. Encrypt the entire database
-   C. Generate a JWT

**Correct answer: A --- Store data in the browser and send it with
matching requests.**

A cookie is a browser-managed storage and HTTP transport mechanism.

### Question 3

Does a JWT payload automatically remain secret?

-   A. Yes, JWT is always encrypted
-   B. No, it is generally encoded and readable
-   C. Only the email is hidden

**Correct answer: B --- No, it is generally encoded and readable.**

A signed JWT is not necessarily encrypted. Never put secrets in its
payload.

### Question 4

What is the main purpose of a refresh token?

-   A. Replace the password
-   B. Obtain a new access token
-   C. Store database records

**Correct answer: B --- Obtain a new access token.**

A refresh token allows the client to obtain fresh, short-lived access
tokens.

------------------------------------------------------------------------

## 10. Practical recommendation

If you have already implemented JWT authentication with access and
refresh tokens in a MERN application, try building a small Express
application using `express-session` and Redis.

Implement login, a protected route, and logout. Then compare it side by
side with your JWT implementation.

This will help you understand the main difference:

-   With a session, the browser presents a session ID and the server
    looks up the session.
-   With a JWT, the client presents a token and the server verifies its
    signature and claims.

## 11. Final quick revision

  -----------------------------------------------------------------------
  Term                                Remember it as
  ----------------------------------- -----------------------------------
  Authentication                      Verifying who the user is

  HTTP statelessness                  Each request is independent; the
                                      server does not automatically
                                      remember previous requests

  Session                             Server-side record of an
                                      authenticated user's state

  Session ID                          Identifier used to find the
                                      server-side session

  Cookie                              Small browser-stored data that can
                                      be sent with matching requests

  JWT                                 A token format containing claims
                                      and a signature

  Header                              JWT metadata, including signing
                                      algorithm

  Payload                             JWT claims, such as user ID and
                                      expiration

  Signature                           Used to verify token integrity and
                                      authenticity

  Access token                        Short-lived credential for
                                      protected API requests

  Refresh token                       Longer-lived credential used to
                                      obtain a new access token

  `HttpOnly`                          Prevents JavaScript from reading a
                                      cookie

  `Secure`                            Restricts cookie transmission to
                                      HTTPS

  `SameSite`                          Controls cross-site cookie sending
  -----------------------------------------------------------------------

**The most important distinction:** Session, Cookie, and Token are
related but different concepts. A session is server-side state, a cookie
is a browser storage/transport mechanism, and a token is a credential
that can carry claims and be validated by the server.
