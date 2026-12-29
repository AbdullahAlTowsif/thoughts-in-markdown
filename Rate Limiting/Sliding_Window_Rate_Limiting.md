# System Design 09: Sliding Window Rate Limiting  
### From the Very Beginning

---

## 1. Why Sliding Window?

Fixed Window Rate Limiting-এর সবচেয়ে বড় সমস্যা ছিল **Boundary Burst Problem**।

উদাহরণ:
- Limit = 100 requests / minute
- Window-এর শেষ ১ সেকেন্ডে ১০০টা request
- পরের Window-এর প্রথম ১ সেকেন্ডে আরেক ১০০টা request

→ মাত্র **২ সেকেন্ডে ২০০টা request** হয়ে যায় (double the limit)।

**Sliding Window** এই সমস্যা সমাধান করে।

---

## 2. Sliding Window কী?

Sliding Window-এ window **fixed** নয়। এটি continuously slide করে।

যেকোনো সময় আমরা **গত ঠিক আগের N সেকেন্ড/মিনিট**-এর request গুলো count করি।

দুইটা জনপ্রিয় ভ্যারিয়েন্ট আছে:

1. **Sliding Window Log** (Exact / Accurate)
2. **Sliding Window Counter** (Approximate / Memory Efficient)

---

## 3. Sliding Window Log (Exact Method)

### ধারণা
প্রতিটি request-এর **timestamp** store করা হয়।

নতুন request এলে:
1. Window-এর বাইরের (পুরোনো) timestamp গুলো মুছে ফেলা হয়
2. বাকি timestamp গুলোর সংখ্যা count করা হয়
3. যদি limit-এর কম হয় → Allow + নতুন timestamp add করা
4. নাহলে → Reject

### Example

Limit = 5 requests per 60 seconds

```
Time        Action
10:00:10    Request → Allowed (timestamps: [10:00:10])
10:00:20    Request → Allowed (timestamps: [10:00:10, 10:00:20])
10:00:35    Request → Allowed
10:00:50    Request → Allowed
10:00:58    Request → Allowed (5টা হয়ে গেছে)
10:01:05    Request → Check last 60s (10:00:05 থেকে)
            → 10:00:10 এখনো আছে → Reject
10:01:15    Request → 10:00:10 মুছে যায় → Allowed
```

### Pros & Cons

| Pros                              | Cons                                      |
|-----------------------------------|-------------------------------------------|
| ১০০% Accurate                     | Memory বেশি লাগে (প্রতি request-এর timestamp) |
| Boundary burst সম্পূর্ণভাবে ঠিক করে | High traffic-এ memory expensive            |
| Implementation straightforward    | Redis-এ Sorted Set ব্যবহার করতে হয়          |

### Redis Implementation Idea
- Key: `rate:{userId}`
- Data Structure: **Sorted Set** (score = timestamp)
- Commands:
  - `ZREMRANGEBYSCORE` → পুরোনো timestamp মুছা
  - `ZCARD` → count
  - `ZADD` → নতুন timestamp add

---

## 4. Sliding Window Counter (Approximate Method)

### ধারণা
Memory বাঁচাতে আমরা শুধু **দুইটা fixed window**-এর count রাখি:
- Previous Window-এর count
- Current Window-এর count

তারপর **weighted average** দিয়ে estimate করি।

### Formula

```
estimated_count = current_count + previous_count * (1 - progress)
```

যেখানে `progress` = current window-এর কত অংশ পার হয়েছে (0 থেকে 1)।

### Example

Window size = 60 seconds  
Limit = 100

- Previous window (10:00–10:01) → 80 requests
- Current window (10:01–10:02) → এখন 30 requests হয়েছে
- Current time = 10:01:30 (অর্থাৎ 50% progress)

```
estimated = 30 + 80 * (1 - 0.5)
          = 30 + 40
          = 70
```

70 < 100 → **Allow**

### Pros & Cons

| Pros                              | Cons                                      |
|-----------------------------------|-------------------------------------------|
| Memory খুব কম (শুধু ২টা counter)  | ১০০% accurate নয় (approximation)          |
| Boundary burst প্রায় ঠিক করে      | কিছু edge case-এ small error থাকতে পারে   |
| Production-এ অনেক বেশি ব্যবহার হয় | Implementation একটু জটিল                  |

Cloudflare-এর মতো কোম্পানি এই approach ব্যবহার করে। তাদের টেস্টে error rate খুবই কম (~0.003%)।

---

## 5. Comparison Table

| Feature                    | Fixed Window       | Sliding Window Log     | Sliding Window Counter |
|---------------------------|--------------------|------------------------|------------------------|
| Accuracy                  | Low (Boundary issue) | Perfect               | Very High (Approx)    |
| Memory Usage              | Very Low           | High                   | Low                    |
| Boundary Burst            | Yes (up to 2x)     | No                     | Almost No              |
| Implementation Complexity | Very Easy          | Medium                 | Medium                 |
| Production Popularity     | Low                | Medium                 | High                   |

---

## 6. When to Use Which?

- **Sliding Window Log** → যখন limit ছোট এবং accuracy খুব জরুরি (যেমন: login attempt, OTP, payment)
- **Sliding Window Counter** → সাধারণ API rate limiting-এর জন্য (best balance)
- **Fixed Window** → শুধুমাত্র simple internal tool বা low traffic-এ

---

## 7. Key Takeaways

1. Fixed Window-এর boundary burst problem সমাধান করতে Sliding Window আসে।
2. **Sliding Window Log** → Exact কিন্তু memory heavy।
3. **Sliding Window Counter** → Approximate কিন্তু memory efficient ও practical।
4. Real-world-এ বেশিরভাগ system **Sliding Window Counter** বা **Token Bucket** ব্যবহার করে।
5. Redis-এ Sliding Window Log implement করতে **Sorted Set** সবচেয়ে ভালো।

---

## 8. What’s Next?

পরের ভিডিওগুলোতে সাধারণত দেখা যায়:
- Sliding Window-এর hands-on implementation
- Token Bucket Algorithm
- Leaky Bucket Algorithm
- Distributed Rate Limiting (Redis + multiple servers)

---

**End of Notes**