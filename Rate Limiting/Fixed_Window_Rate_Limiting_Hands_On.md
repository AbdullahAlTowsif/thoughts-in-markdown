# System Design 08: Fixed Window Rate Limiting হাতে-কলমে  
### Hands-on Implementation (Node.js)

**Channel:** Next Level Web Development (Programming Hero)  
**Video:** System Design 08 – Fixed Window Rate Limiting হাতে-কলমে  
**GitHub Code:** [https://github.com/fahimahammed/system-design-yt/tree/main/rate-limiting/fixed-window](https://github.com/fahimahammed/system-design-yt/tree/main/rate-limiting/fixed-window)

---

## 1. Video Overview

এই ভিডিওতে Fixed Window Rate Limiting অ্যালগরিদমকে **হাতে-কলমে** (practically) Node.js দিয়ে ইমপ্লিমেন্ট করা হয়েছে।

আগের ভিডিওতে থিওরি শেখানো হয়েছিল। এখন আমরা দেখব:
- কীভাবে একজন ইউজারকে uniquely identify করা যায়
- কীভাবে request count track করা হয়
- কীভাবে window expire হলে reset করা হয়
- কীভাবে limit cross করলে request reject করা হয়

---

## 2. Configuration Values

ভিডিওতে দুইটা গুরুত্বপূর্ণ value নেওয়া হয়েছে:

```js
const maxRequests = 5;                  // সর্বোচ্চ ৫টা request
const rateLimitWindow = 60 * 1000;      // ১ মিনিট (milliseconds এ)
```

> Note: Window size milliseconds এ দিতে হয়।  
> ১ মিনিট = `60 * 1000 = 60000` ms

---

## 3. Client Identification

লগইন সিস্টেম না থাকায় **IP Address** দিয়ে ইউজারকে identify করা হয়েছে।

```js
const ip = req.socket.remoteAddress;
```

প্রতিটা ডিভাইসের unique IP থাকে। এই IP দিয়েই আমরা track করব কে কতবার request করেছে।

---

## 4. Data Storage (In-Memory)

Database ব্যবহার না করে একটি সাধারণ **JavaScript Object** দিয়ে data store করা হয়েছে (simulation এর জন্য):

```js
const ipRequests = {};   // key = IP, value = { count, startTime }
```

প্রতিটা IP এর জন্য আমরা দুইটা জিনিস রাখব:
- `count` → এই window এ কতগুলো request হয়েছে
- `startTime` → এই window কখন শুরু হয়েছে

---

## 5. Core Logic (Rate Limit Middleware)

নিচে ভিডিওর মূল logic step-by-step দেওয়া হলো:

### Step 1: IP বের করা
```js
const ip = req.socket.remoteAddress;
const currentTime = Date.now();
```

### Step 2: নতুন ইউজার কিনা চেক করা
```js
if (!ipRequests[ip]) {
    // নতুন ইউজার
    ipRequests[ip] = {
        count: 1,
        startTime: currentTime
    };
}
```

### Step 3: Window expire হয়েছে কিনা চেক করা
```js
else {
    const timePassed = currentTime - ipRequests[ip].startTime;

    if (timePassed > rateLimitWindow) {
        // Window expire হয়ে গেছে → Reset
        ipRequests[ip] = {
            count: 1,
            startTime: currentTime
        };
    } else {
        // Window এখনো valid → Count বাড়াও
        ipRequests[ip].count += 1;
    }
}
```

### Step 4: Limit চেক করা
```js
if (ipRequests[ip].count > maxRequests) {
    // Limit cross করেছে → Reject
    return false;   // বা res.status(429).json({ message: "Too Many Requests" })
} else {
    // Allow
    return true;
}
```

---

## 6. Full Middleware Example (Clean Version)

```js
const maxRequests = 5;
const rateLimitWindow = 60 * 1000; // 1 minute

const ipRequests = {};

function rateLimitMiddleware(req, res) {
    const ip = req.socket.remoteAddress;
    const currentTime = Date.now();

    // নতুন ইউজার
    if (!ipRequests[ip]) {
        ipRequests[ip] = {
            count: 1,
            startTime: currentTime
        };
        return true; // Allow
    }

    // Window expire চেক
    const timePassed = currentTime - ipRequests[ip].startTime;

    if (timePassed > rateLimitWindow) {
        // Reset window
        ipRequests[ip] = {
            count: 1,
            startTime: currentTime
        };
        return true;
    } else {
        // Count increase
        ipRequests[ip].count += 1;
    }

    // Limit চেক
    if (ipRequests[ip].count > maxRequests) {
        return false; // Reject
    }

    return true; // Allow
}
```

### Server এ ব্যবহার:

```js
const http = require('http');

const server = http.createServer((req, res) => {
    const allowed = rateLimitMiddleware(req, res);

    if (!allowed) {
        res.writeHead(429, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ 
            message: "Too Many Requests. Please try again later." 
        }));
        return;
    }

    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end("Request Allowed - Rate Limiter Working!");
});

server.listen(3000, () => {
    console.log("Server running on http://localhost:3000");
});
```

---

## 7. How the Algorithm Works (Summary)

| Situation                        | Action                                      |
|----------------------------------|---------------------------------------------|
| নতুন IP                          | count = 1, startTime = now                  |
| Window এখনো valid                | count++                                     |
| Window expire হয়ে গেছে           | count = 1, startTime = now (Reset)          |
| count > maxRequests              | Request Reject (429)                        |
| count ≤ maxRequests              | Request Allow                               |

---

## 8. Important Points from the Video

- Window size **milliseconds** এ রাখতে হয়।
- In-memory object শুধু demonstration এর জন্য। Production এ **Redis** ব্যবহার করা উচিত।
- IP address দিয়ে identify করা হয়েছে। Real project এ User ID / API Key ভালো।
- প্রতিবার request এ আমরা:
  1. IP বের করি
  2. Window valid কিনা দেখি
  3. Count বাড়াই বা reset করি
  4. Limit চেক করে Allow / Reject করি

---

## 9. Limitations of This Implementation

| Limitation                      | Explanation                                      |
|--------------------------------|--------------------------------------------------|
| In-memory storage              | Server restart করলে সব data হারিয়ে যায়           |
| Single server only             | Multiple server থাকলে count sync হয় না           |
| IP based                       | Same network এর অনেক ইউজার একই IP শেয়ার করতে পারে |
| No Redis / Distributed support | Production ready না                              |

---

## 10. Key Takeaways

1. Fixed Window Rate Limiting খুব সহজে implement করা যায়।
2. মূল কাজ হলো:
   - Client identify করা
   - Window start time রাখা
   - Count track করা
   - Window expire হলে reset করা
3. এই implementation শুধু learning এর জন্য। Real system এ Redis + Atomic operations ব্যবহার করতে হয়।
4. Boundary burst problem এখনো আছে (আগের ভিডিওতে আলোচনা করা হয়েছে)।

---

**End of Notes**