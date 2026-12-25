# System Design 11: Leaky Bucket Rate Limiting  
### From the Very Beginning

---

## 1. Introduction

**Leaky Bucket** হলো Rate Limiting-এর আরেকটি ক্লাসিক algorithm।

Token Bucket-এর সাথে এটি খুবই related, কিন্তু কাজের ধরন একটু আলাদা।

মূল পার্থক্য:
- **Token Bucket** → Request আসলে token খরচ হয় (burst allow করে)
- **Leaky Bucket** → Request গুলোকে একটি queue-তে রাখে এবং **fixed rate**-এ process করে (smooth output)

Leaky Bucket মূলত **traffic shaping** এর জন্য ব্যবহার হয়। এটি output-কে অনেক বেশি smooth ও predictable করে।

---

## 2. Leaky Bucket কীভাবে কাজ করে?

কল্পনা করুন একটি বালতি (Bucket) যার নিচে একটি ছোট ছিদ্র (hole) আছে।

### মূল উপাদান:

| Parameter          | অর্থ                                      | উদাহরণ                  |
|--------------------|-------------------------------------------|-------------------------|
| **Bucket Capacity**| Queue-তে সর্বোচ্চ কতগুলো request রাখা যাবে | 10 requests            |
| **Leak Rate**      | প্রতি সেকেন্ডে কতগুলো request process হবে | 2 requests/second      |

### কাজের নিয়ম:

1. নতুন request এলে → Bucket (queue)-এ ঢোকানোর চেষ্টা করা হয়।
2. যদি Bucket পূর্ণ থাকে → Request **Reject** (overflow)।
3. Bucket-এর নিচ থেকে **fixed rate**-এ request বেরিয়ে যায় (process হয়)।
4. Output সবসময় **constant rate**-এ থাকে (smooth traffic)।

> Token Bucket-এ token জমা হয়, Leaky Bucket-এ request জমা হয়।

---

## 3. Visual Example (Detailed Version)

**Settings:**
- Bucket Capacity = 5 requests
- Leak Rate = 1 request per second

| Time   | Requests in Bucket | Incoming Request | Action / Explanation                                      |
|--------|--------------------|------------------|-----------------------------------------------------------|
| 0.0s   | 0                  | Req 1           | Allowed → Added to bucket (Bucket: 1)                     |
| 0.0s   | 1                  | Req 2           | Allowed → Added to bucket (Bucket: 2)                     |
| 0.0s   | 2                  | Req 3           | Allowed → Added to bucket (Bucket: 3)                     |
| 0.0s   | 3                  | Req 4           | Allowed → Added to bucket (Bucket: 4)                     |
| 0.0s   | 4                  | Req 5           | Allowed → Added to bucket (Bucket: 5) → **Full**          |
| 0.1s   | 5                  | Req 6           | **Rejected** (Bucket is full - Overflow)                  |
| 1.0s   | 4                  | -                | 1 request leaked (processed) → Bucket now has 4           |
| 1.0s   | 4                  | Req 7           | Allowed → Added to bucket (Bucket: 5)                     |
| 2.0s   | 4                  | -                | 1 request leaked → Bucket: 4                              |
| 2.0s   | 4                  | Req 8           | Allowed → Bucket: 5                                       |
| 2.1s   | 5                  | Req 9           | **Rejected** (Bucket full)                                |
| 3.0s   | 4                  | -                | 1 request leaked → Bucket: 4                              |
| 4.0s   | 3                  | -                | 1 request leaked → Bucket: 3                              |
| 5.0s   | 2                  | -                | Continuously leaking at 1 req/sec                         |
| 6.0s   | 1                  | -                |                                                           |
| 7.0s   | 0                  | -                | Bucket becomes empty                                      |

### Key Observations:

- Bucket পূর্ণ হলে নতুন request **Reject** হয় (overflow)।
- Request গুলো **fixed rate**-এ process হয় (Leak Rate)।
- Output traffic অনেক **smooth** ও predictable হয়।
- Burst request এলেও output rate কখনোই Leak Rate-এর বেশি হয় না।

---

## 4. Leaky Bucket vs Token Bucket

| Feature                    | Token Bucket                          | Leaky Bucket                          |
|---------------------------|---------------------------------------|---------------------------------------|
| **What is stored?**       | Tokens                                | Actual Requests (Queue)               |
| **Burst Support**         | Yes (up to Capacity)                  | No (or very limited)                  |
| **Output Traffic**        | Can be bursty                         | Always smooth & constant rate         |
| **When request is rejected?** | When no tokens left                | When bucket (queue) is full           |
| **Best for**              | Allowing short bursts                 | Traffic shaping / smooth output       |
| **Memory**                | Very low (2 values)                   | Higher (stores actual requests)       |
| **Use Case**              | API Rate Limiting                     | Network traffic shaping, video streaming |

---

## 5. Pros & Cons of Leaky Bucket

### Pros:
- Output traffic খুব **smooth** ও predictable
- System-কে sudden spike থেকে ভালোভাবে protect করে
- Network congestion control-এ খুব কার্যকর

### Cons:
- Burst request support করে না (বা খুব কম করে)
- Queue-তে request জমা রাখতে হয় → Memory বেশি লাগতে পারে
- Request-এর latency বাড়তে পারে (queue-তে অপেক্ষা করতে হয়)

---

## 6. Simple Pseudocode

```js
class LeakyBucket {
  constructor(capacity, leakRate) {
    this.capacity = capacity;       // Max queue size
    this.leakRate = leakRate;       // Requests processed per second
    this.queue = [];                // Store requests
    this.lastLeakTime = Date.now();
  }

  allowRequest(request) {
    this.leak();                    // First process old requests

    if (this.queue.length < this.capacity) {
      this.queue.push(request);     // Add to bucket
      return true;                  // Allowed
    }
    return false;                   // Rejected (Overflow)
  }

  leak() {
    const now = Date.now();
    const elapsed = (now - this.lastLeakTime) / 1000; // seconds
    const requestsToLeak = Math.floor(elapsed * this.leakRate);

    // Remove processed requests from the front of the queue
    for (let i = 0; i < requestsToLeak && this.queue.length > 0; i++) {
      this.queue.shift();
    }

    this.lastLeakTime = now;
  }
}
```

---

## 7. When Should You Use Leaky Bucket?

**ভালো হয় যখন:**
- আপনি output traffic-কে completely smooth করতে চান
- Network bandwidth limited
- Video streaming / real-time systems
- Sudden spike system-কে নষ্ট করতে পারে

**এড়িয়ে চলুন যখন:**
- User-দের short burst allow করতে চান (Token Bucket ভালো)
- Low latency খুব জরুরি

---

## 8. Real World Usage

- Network routers & switches (traffic shaping)
- Video streaming platforms
- Some older telecom systems
- Systems where smooth & predictable output is more important than allowing bursts

---

## 9. Key Takeaways

1. Leaky Bucket = **Queue + Fixed Leak Rate**
2. Request গুলো queue-তে জমা হয় এবং fixed rate-এ process হয়।
3. Output সবসময় smooth থাকে।
4. Burst support করে না (Token Bucket-এর বিপরীত)।
5. Traffic shaping-এর জন্য খুব ভালো, কিন্তু modern API rate limiting-এ Token Bucket বেশি জনপ্রিয়।

---

## 10. Final Comparison Summary

| Algorithm              | Allows Burst? | Smooth Output? | Memory Usage | Most Popular For     |
|------------------------|---------------|----------------|--------------|----------------------|
| Fixed Window           | Yes (bad)     | No             | Very Low     | Simple cases         |
| Sliding Window         | Almost No     | Medium         | Low-Medium   | Accurate limiting    |
| **Token Bucket**       | Yes (good)    | Medium         | Very Low     | **API Rate Limiting**|
| **Leaky Bucket**       | No            | **Excellent**  | Medium       | Traffic Shaping      |

---

**End of Notes – System Design 11: Leaky Bucket Rate Limiting**
```
