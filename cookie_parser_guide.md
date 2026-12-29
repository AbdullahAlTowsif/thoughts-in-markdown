# cookie-parser in Express.js — Complete Guide

This guide consolidates the explanation, examples, authentication flow, signed-cookie notes, interview questions, and quick revision points from our chat. It also includes a diagram illustrating the JWT + HTTP-only cookie flow.

![JWT-based authentication using cookies and cookie-parser](cookie_parser_jwt_flow.png)

## 1. What is cookie-parser?

`cookie-parser` is a middleware in Express.js that helps us **read cookies sent by the client's browser and access them through `req.cookies`.**

In simple words, when a browser sends cookies to the backend with an HTTP request, `cookie-parser` parses those cookies and converts them into a JavaScript object.

## 2. First, understand the problem

Suppose a user logs into your application.

Your backend generates a JWT token and sends it to the browser inside an HTTP-only cookie.

For example, the backend sends:

```http
Set-Cookie: accessToken=abc123xyz; HttpOnly; Path=/
```

The browser automatically stores this cookie.

Later, whenever the browser makes a request to your backend, it automatically sends the cookie (provided the cookie's domain, path, security, and SameSite rules allow it).

The request might look like this:

```http
GET /api/users/profile

Cookie: accessToken=abc123xyz
```

Now, how can Express.js read this cookie?

That's where `cookie-parser` comes in.

## 3. What does cookie-parser actually do?

Without `cookie-parser`, Express doesn't automatically parse incoming cookies into `req.cookies`.

With `cookie-parser`, we can access cookies like this:

```javascript
req.cookies.accessToken
```

### Without cookie-parser

Incoming request:

```http
Cookie: accessToken=abc123xyz
```

Express receives the request, but `req.cookies` is not automatically populated.

### With cookie-parser

Incoming request:

```http
Cookie: accessToken=abc123xyz
```

The middleware parses the Cookie header and makes the result available as:

```javascript
{
  accessToken: "abc123xyz"
}
```

## 4. Installation and implementation

### Step 1: Install cookie-parser

```bash
npm install cookie-parser
```

### Step 2: Import and register the middleware

```javascript
import express from "express";
import cookieParser from "cookie-parser";

const app = express();

// Register middleware
app.use(cookieParser());

app.get("/profile", (req, res) => {
    console.log(req.cookies);

    res.send("Profile route");
});

app.listen(5000);
```

Notice this line:

```javascript
app.use(cookieParser());
```

It registers cookie-parser as application-level middleware.

Whenever a request comes in, this middleware parses the incoming cookies before the request reaches your route handlers.

### Step 3: Access cookies

Suppose the browser sends:

```http
Cookie: accessToken=abc123; refreshToken=xyz789
```

You can access them:

```javascript
app.get("/profile", (req, res) => {

    const accessToken = req.cookies.accessToken;
    const refreshToken = req.cookies.refreshToken;

    console.log(accessToken);
    // abc123

    console.log(refreshToken);
    // xyz789

    res.send("Profile route");
});
```

## 5. cookie-parser vs res.cookie()

This is a very important distinction for interviews.

Both are related to cookies, but they serve different purposes.

| Feature | cookie-parser | res.cookie() |
|---|---|---|
| Purpose | Read incoming cookies | Send cookies |
| Direction | Client → Server | Server → Client |
| Access | `req.cookies` | `res.cookie()` |
| Middleware? | Yes | No |

### Sending a cookie from the backend

```javascript
app.post("/login", (req, res) => {

    const token = "abc123xyz";

    res.cookie("accessToken", token, {
        httpOnly: true,
        secure: true,
        sameSite: "none"
    });

    res.json({
        message: "Login successful"
    });
});
```

### Reading the cookie in another request

```javascript
app.get("/profile", (req, res) => {

    const token = req.cookies.accessToken;

    res.json({
        token
    });
});
```

Remember:

- `res.cookie()` sends a cookie to the browser.
- `cookie-parser` reads cookies coming from the browser.

## 6. Real-world example: JWT Authentication

Let's connect everything with an authentication system similar to the ones you build using Express.js.

Imagine the following authentication process:

### Step 1: User logs in

The frontend sends credentials:

```javascript
axios.post("/api/auth/login", {
    email: "user@gmail.com",
    password: "123456"
});
```

### Step 2: Backend verifies credentials and generates JWT

```javascript
const accessToken = jwt.sign(
    { userId: user.id },
    process.env.JWT_SECRET,
    { expiresIn: "15m" }
);
```

### Step 3: Backend sends JWT through an HTTP-only cookie

```javascript
res.cookie("accessToken", accessToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax"
});

res.json({
    message: "Login successful"
});
```

### Step 4: Browser stores the cookie

The browser stores the cookie automatically.

JavaScript running on the frontend cannot directly read an HTTP-only cookie.

### Step 5: User requests a protected resource

The browser automatically sends the cookie with the request when cookie policies allow it.

### Step 6: cookie-parser reads the cookie

```javascript
const token = req.cookies.accessToken;
```

### Step 7: Backend verifies the JWT

```javascript
const decoded = jwt.verify(
    token,
    process.env.JWT_SECRET
);
```

If valid, the backend allows the user to access the protected resource.

**Important:** For cross-origin frontend/backend setups, cookie delivery may also require appropriate CORS credentials configuration on the server and `withCredentials: true` on the browser request. Cookie `SameSite` and `Secure` settings must also match the deployment setup.

## 7. What is signed cookie parsing?

There is another feature of cookie-parser that you should know about.

You can also use signed cookies.

For example:

```javascript
app.use(cookieParser("my-secret-key"));
```

Now you can create a signed cookie:

```javascript
res.cookie("userId", "12345", {
    signed: true
});
```

And read it using:

```javascript
const userId = req.signedCookies.userId;
```

### What's the difference?

| Normal cookie | Signed cookie |
|---|---|
| `req.cookies` | `req.signedCookies` |
| No signature verification | Signature is verified |
| Can be modified by the client without detection by the server | Modification can be detected |
| No integrity protection | Provides integrity protection |

**Important:** A signed cookie does not encrypt its contents. It protects against undetected modification, not reading. Do not put secrets in a signed cookie on the assumption that signing hides the value.

## 8. Common interview questions

### Q1. What is cookie-parser in Express.js?

Cookie-parser is Express middleware that parses cookies from incoming HTTP requests and makes them accessible through `req.cookies`.

### Q2. Why do we need cookie-parser?

Express does not automatically parse the Cookie header into a JavaScript object. Cookie-parser makes it easier to access individual cookies.

### Q3. What is the difference between req.cookies and req.signedCookies?

- `req.cookies` contains normal parsed cookies.
- `req.signedCookies` contains signed cookies whose signatures have been verified.

### Q4. Does cookie-parser create cookies?

No. It only parses incoming cookies. We generally use `res.cookie()` to send cookies to the browser.

### Q5. Can cookie-parser read HTTP-only cookies?

Yes. HTTP-only prevents client-side JavaScript from accessing cookies. It does not prevent the browser from sending them to the server.

### Q6. Is cookie-parser responsible for JWT verification?

No. Cookie-parser only extracts the cookie value. We use `jwt.verify()` to verify the JWT.

## 9. Quick revision

Remember these four things:

1. `cookie-parser()` → Parses incoming cookies.
2. `req.cookies` → Reads normal cookies.
3. `res.cookie()` → Sends cookies to the browser.
4. `jwt.verify()` → Verifies JWT tokens.

**One important thing to remember:** Cookie-parser is not an authentication middleware. It is simply a cookie-reading middleware that makes cookie-based authentication easier to implement.

## 10. Test your understanding

Try answering these three interview-practice questions before checking the answers.

### Question 1: What is the main purpose of cookie-parser?

A. Generate JWT tokens  
B. Parse incoming cookies  
C. Encrypt cookies  
D. Store cookies in the database  

**Correct answer: B — Parse incoming cookies.**

Explanation: cookie-parser parses the Cookie header and exposes cookies through `req.cookies`.

### Question 2: Which property contains normal parsed cookies?

A. `req.body`  
B. `req.headers`  
C. `req.cookies`  
D. `res.cookies`  

**Correct answer: C — `req.cookies`.**

Explanation: Normal parsed cookies are available through `req.cookies`.

### Question 3: Who verifies the JWT token?

A. cookie-parser  
B. `jwt.verify()`  
C. `res.cookie()`  
D. `express.json()`  

**Correct answer: B — `jwt.verify()`.**

Explanation: cookie-parser extracts the token; `jwt.verify()` validates its signature and expiration.

---

## Final takeaway

Think of the authentication flow as three separate responsibilities:

- **`res.cookie()`**: sends a cookie from the backend to the browser.
- **`cookie-parser`**: reads and parses the cookie when the browser sends it back.
- **`jwt.verify()`**: checks whether the JWT token is valid.

These tools work together, but they do different jobs.
