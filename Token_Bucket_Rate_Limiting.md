# System Design 10: Token Bucket Rate Limiting  
### From the Very Beginning

---

## 1. Introduction

Token Bucket হলো Rate Limiting-এর **সবচেয়ে জনপ্রিয়** এবং industry-standard algorithm।

এটি ব্যবহার করে:
- AWS API Gateway
- Stripe
- Cloudflare
- Google Cloud
- অনেক বড় tech company

Fixed Window এবং Sliding Window-এর limitation গুলো Token Bucket অনেক ভালোভাবে handle করে।

---

## 2. Token Bucket কীভাবে কাজ করে?

কল্পনা করুন একটি **বালতি (Bucket)** আছে।

### মূল উপাদান:

| Parameter          | অর্থ                                      | উদাহরণ                  |
|--------------------|-------------------------------------------|-------------------------|
| **Capacity**       | Bucket-এ সর্বোচ্চ কতগুলো token রাখা যাবে   | 100 tokens             |
| **Refill Rate**    | প্রতি সেকেন্ডে কতগুলো token যোগ হবে       | 10 tokens/second       |
| **Tokens**         | বর্তমানে bucket-এ কতগুলো token আছে        | শুরুতে = Capacity      |

### কাজের নিয়ম:

1. প্রতিটি request **১টি token** খরচ করে।
2. যদি bucket-এ যথেষ্ট token থাকে → Request **Allow** + token কমে যায়।
3. যদি token না থাকে → Request **Reject** (HTTP 429)।
4. সময়ের সাথে সাথে bucket-এ নতুন token **refill** হয় (steady rate-এ)।
5. Bucket কখনোই Capacity-এর বেশি token রাখতে পারে না (overflow হয়)।

---

## 3. Visual Example

ধরুন:
- Capacity = 10 tokens
- Refill Rate = 2 tokens/second

```
Time     Tokens in Bucket     Request          Decision
-------------------------------------------------------
0.0s     10                   Req 1            Allowed (9 left)
0.1s     9                    Req 2-9          Allowed (1 left)
0.2s     1                    Req 10           Allowed (0 left)
0.3s     0                    Req 11           Rejected
1.0s     2 (refilled)         Req 12           Allowed (1 left)
1.5s     2 + 1 = 3            -                -
```

→ শুরুতে **burst** করা যায় (১০টা request একসাথে)।  
→ এরপর শুধু refill rate অনুযায়ী request করা যায়।

---

## 4. Token Bucket-এর সুবিধা

| সুবিধা                        | ব্যাখ্যা                                              |
|-------------------------------|-------------------------------------------------------|
| **Controlled Burst**          | Capacity পর্যন্ত একসাথে request করা যায়              |
| **Smooth Rate**               | দীর্ঘমেয়াদে refill rate অনুযায়ী limit থাকে           |
| **Memory Efficient**          | শুধু ২টা value store করতে হয় (tokens + lastRefillTime)|
| **Flexible**                  | Capacity ও Refill Rate আলাদাভাবে টিউন করা যায়        |
| **Industry Standard**         | AWS, Stripe, Cloudflare ইত্যাদি ব্যবহার করে          |

---

## 5. Pseudocode (Simple Implementation)

```js
class TokenBucket {
  constructor(capacity, refillRate) {
    this.capacity = capacity;           // Max tokens
    this.tokens = capacity;             // Current tokens
    this.refillRate = refillRate;       // Tokens per second
    this.lastRefillTime = Date.now();
  }

  allowRequest() {
    this.refill();                      // First refill tokens

    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;                      // Allowed
    }
    return false;                       // Rejected
  }

  refill() {
    const now = Date.now();
    const elapsed = (now - this.lastRefillTime) / 1000; // seconds
    const newTokens = elapsed * this.refillRate;

    this.tokens = Math.min(this.capacity, this.tokens + newTokens);
    this.lastRefillTime = now;
  }
}
```

### ব্যবহার:

```js
const bucket = new TokenBucket(10, 2); // 10 capacity, 2 tokens/sec

if (bucket.allowRequest()) {
  // Process the request
} else {
  // Return 429 Too Many Requests
}
```

---

## 6. Redis দিয়ে Production Implementation

Production-এ সাধারণত Redis + Lua Script ব্যবহার করা হয় (atomic operation-এর জন্য)।

প্রতিটি user/IP-এর জন্য store করা হয়:
- `tokens` (current tokens)
- `lastRefillTime`

Lua script দিয়ে refill + consume একসাথে করা হয় যাতে race condition না হয়।

---

## 7. Token Bucket vs অন্যান্য Algorithm

| Algorithm              | Burst Support     | Accuracy     | Memory     | Popularity      |
|------------------------|-------------------|--------------|------------|-----------------|
| Fixed Window           | Uncontrolled (2x) | Low          | Very Low   | Low             |
| Sliding Window Log     | No                | Perfect      | High       | Medium          |
| Sliding Window Counter | Almost No         | Very High    | Low        | High            |
| **Token Bucket**       | Controlled        | High         | Very Low   | **Highest**     |
| Leaky Bucket           | No                | High         | Low        | Medium          |

---

## 8. Parameter কীভাবে Choose করবেন?

| Goal                          | Capacity          | Refill Rate              |
|-------------------------------|-------------------|--------------------------|
| Strict limit, almost no burst | ছোট (যেমন 5-10)  | Limit অনুযায়ী            |
| Allow short bursts            | বড় (যেমন 50-100) | Sustained rate           |
| High traffic API              | Medium            | Higher refill rate       |

**Example:**
- 100 requests per minute with burst of 20  
  → Capacity = 20, Refill Rate = 100/60 ≈ 1.67 tokens/sec

---

## 9. Key Takeaways

1. Token Bucket = **Bucket + Tokens + Refill Rate**
2. Burst allow করে কিন্তু দীর্ঘমেয়াদে rate limit maintain করে।
3. Memory খুব কম লাগে (শুধু ২টা value)।
4. Industry-তে সবচেয়ে বেশি ব্যবহৃত algorithm।
5. Fixed Window-এর boundary problem এবং Sliding Window Log-এর high memory problem দুটোই সমাধান করে।

---

## 10. What’s Next?

পরের ভিডিওতে সাধারণত দেখা যায়:
- Token Bucket-এর hands-on implementation
- Leaky Bucket Algorithm
- Distributed Rate Limiting challenges
- Complete Rate Limiter System Design

---

**End of Notes – System Design 10: Token Bucket Rate Limiting**
```
