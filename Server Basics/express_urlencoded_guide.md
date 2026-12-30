# Express.js `express.urlencoded({ extended: true })` — Complete Guide

## 1. What is `express.urlencoded()`?

`express.urlencoded()` is built-in Express middleware. It parses incoming request bodies encoded as `application/x-www-form-urlencoded` and makes the parsed values available through `req.body`.

It is commonly used when a browser submits a traditional HTML form.

```js
app.use(express.urlencoded({ extended: true }));
```

In simple terms: the browser sends form data, the middleware parses it, and your route handler can access the result through `req.body`.

## 2. What is URL-encoded form data?

A traditional HTML form might look like this:

```html
<form action="/login" method="POST">
  <input type="email" name="email" />
  <input type="password" name="password" />
  <button type="submit">Login</button>
</form>
```

When submitted, the browser commonly sends the request with this content type:

```http
Content-Type: application/x-www-form-urlencoded
```

If the user enters `user@gmail.com` and `123456`, the body is similar to:

```text
email=user%40gmail.com&password=123456
```

The `@` is encoded as `%40`. After parsing, Express exposes:

```js
{
  email: "user@gmail.com",
  password: "123456"
}
```

## 3. Complete Express example

Install Express:

```bash
npm install express
```

Server:

```js
const express = require("express");

const app = express();

// Register before routes that need the parsed body
app.use(express.urlencoded({ extended: true }));

app.post("/login", (req, res) => {
  const { email, password } = req.body;

  console.log("Email:", email);
  console.log("Password:", password);

  res.status(200).json({
    message: "Form data received successfully",
    email,
  });
});

app.listen(5000, () => {
  console.log("Server is running on port 5000");
});
```

### Request flow

1. The browser submits the form using POST.
2. The request body contains URL-encoded data.
3. The request reaches Express.
4. `express.urlencoded()` parses the body.
5. Parsed values are placed in `req.body`.
6. The route reads `req.body.email` and `req.body.password`.
7. The server sends a response.

Middleware order matters: register it before the routes that depend on it.

## 4. What does `extended: true` mean?

The `extended` option controls which parser Express uses for URL-encoded data.

### `extended: false`

Uses Node.js's simpler query-string parser. It is suitable for straightforward key-value pairs.

```js
app.use(express.urlencoded({ extended: false }));
```

Input:

```text
name=Abdullah&age=25
```

Parsed result:

```js
{
  name: "Abdullah",
  age: "25"
}
```

### `extended: true`

Uses the `qs` parser, which supports richer structures such as nested objects and arrays.

```js
app.use(express.urlencoded({ extended: true }));
```

**Example A — nested object**

Input:

```text
user[name]=Abdullah&user[email]=user%40gmail.com
```

Parsed result:

```js
{
  user: {
    name: "Abdullah",
    email: "user@gmail.com"
  }
}
```

Access the values:

```js
req.body.user.name;
req.body.user.email;
```

**Example B — array**

Input:

```text
skills[]=JavaScript&skills[]=Node.js&skills[]=Express.js
```

Parsed result:

```js
{
  skills: ["JavaScript", "Node.js", "Express.js"]
}
```

Access it using `req.body.skills`.

### Comparison

| Feature | `extended: false` | `extended: true` |
|---|---|---|
| Parser | Node.js query-string parser | `qs` parser |
| Simple key-value pairs | Yes | Yes |
| Nested objects | No rich nested parsing | Yes |
| Arrays | No rich array parsing | Yes |
| Typical use | Simple form fields | Nested or more complex form data |

Choose the setting based on the structure of the submitted data.

## 5. `express.json()` vs `express.urlencoded()`

Both are built-in Express middleware, but they parse different request-body formats.

### `express.json()`

Parses JSON request bodies, commonly sent with:

```http
Content-Type: application/json
```

Example body:

```json
{
  "name": "Abdullah",
  "age": 25
}
```

Middleware:

```js
app.use(express.json());
```

A route can read the parsed values from `req.body`:

```js
app.post("/users", (req, res) => {
  console.log(req.body.name);
  console.log(req.body.age);
  res.send("JSON data received");
});
```

### `express.urlencoded()`

Parses URL-encoded form bodies, commonly sent with:

```http
Content-Type: application/x-www-form-urlencoded
```

Example body:

```text
name=Abdullah&age=25
```

Middleware:

```js
app.use(express.urlencoded({ extended: true }));
```

### Quick comparison

| Middleware | Parses | Typical content type |
|---|---|---|
| `express.json()` | JSON request bodies | `application/json` |
| `express.urlencoded()` | URL-encoded form bodies | `application/x-www-form-urlencoded` |

They are not interchangeable. Use the middleware matching the format sent by the client.

## 6. Using common middleware together

An Express application may register these middleware functions:

```js
const express = require("express");
const cookieParser = require("cookie-parser");

const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(cookieParser());
```

| Middleware | What it parses | Where the result is available |
|---|---|---|
| `express.json()` | JSON request body | `req.body` |
| `express.urlencoded({ extended: true })` | URL-encoded request body | `req.body` |
| `cookieParser()` | Cookies from the request's `Cookie` header | `req.cookies` (signed cookies: `req.signedCookies`) |

Examples:
- JSON API request → `express.json()`.
- Traditional HTML form → `express.urlencoded()`.
- Browser cookies → `cookie-parser`.

Register middleware before routes that need it.

## 7. Does it parse every kind of form upload?

No. `express.urlencoded()` does not parse `multipart/form-data`.

A file-upload form commonly looks like this:

```html
<form method="POST" enctype="multipart/form-data">
  <input type="file" name="avatar" />
  <button type="submit">Upload</button>
</form>
```

Use a multipart parser such as **Multer** to handle file uploads.

Remember:

- `application/json` → `express.json()`
- `application/x-www-form-urlencoded` → `express.urlencoded()`
- `multipart/form-data` → a multipart parser such as Multer

## 8. What happens if you do not use it?

If a client sends URL-encoded data and your application has not registered middleware to parse that format, `req.body` will not contain the parsed form fields. Depending on the Express version and request, it may be `undefined`.

Example without the middleware:

```js
const express = require("express");
const app = express();

// URL-encoded middleware is missing

app.post("/login", (req, res) => {
  console.log(req.body); // Not parsed by express.urlencoded()
  res.send("Received");
});
```

Add the middleware before the route:

```js
app.use(express.urlencoded({ extended: true }));
```

## 9. Interview questions and answers

**Q1. What is `express.urlencoded()`?**

It is built-in Express middleware that parses incoming URL-encoded request bodies and makes the parsed values available through `req.body`.

**Q2. Why do we use `extended: true`?**

It enables the `qs` parser, which supports richer structures such as nested objects and arrays in URL-encoded form submissions.

**Q3. What happens if we do not use `express.urlencoded()`?**

Express will not parse URL-encoded form data into `req.body` through this middleware. Your route will not have the expected parsed form fields.

**Q4. What is the difference between `express.json()` and `express.urlencoded()`?**

`express.json()` parses JSON request bodies. `express.urlencoded()` parses URL-encoded form request bodies. Both expose parsed data through `req.body`.

**Q5. Is `express.urlencoded()` a third-party package?**

No. It is built into Express. You do not need to install a separate body-parser package just to use this middleware in a modern Express application.

**Q6. Can `express.urlencoded()` handle file uploads?**

No. It does not parse `multipart/form-data`. Use a multipart parser such as Multer.

**Q7. What is the default value of `extended`?**

In Express 4 and Express 5, the default is `false`. Specify it explicitly when you want a particular behavior:

```js
app.use(express.urlencoded({ extended: true }));
```

## 10. Quick revision

- `express.urlencoded()` is built-in Express middleware.
- It parses `application/x-www-form-urlencoded` request bodies.
- Parsed values are available through `req.body`.
- `extended: false` uses Node.js's simpler query-string parser.
- `extended: true` uses `qs` and supports nested objects and arrays.
- Register it before routes that need it.
- Use `express.json()` for JSON request bodies.
- Use Multer or another multipart parser for `multipart/form-data` and file uploads.

## 11. Mini quiz

Try answering before checking the answers.

1. Which middleware parses `application/x-www-form-urlencoded` data?
2. What additional structures can `extended: true` parse?
3. Which kind of middleware is suitable for `multipart/form-data` file uploads?

### Answers

1. `express.urlencoded()`.
2. Nested objects and arrays, using the `qs` parser.
3. A multipart parser such as Multer.

## Final takeaway

Think of `express.urlencoded({ extended: true })` as the middleware that translates traditional HTML form data into a JavaScript object your Express routes can work with.

```text
Browser form
    |
    | application/x-www-form-urlencoded
    v
Express server
    |
    v
express.urlencoded({ extended: true })
    |
    | parses the request body
    v
req.body
    |
    v
Route handler uses the submitted values
```
