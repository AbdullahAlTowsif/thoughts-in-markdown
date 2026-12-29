# System Design 07: Rate Limiting & Fixed Window Rate Limiter  
### From the Very Beginning

---

## 1. What is Rate Limiting?

**Rate Limiting** is a technique used to control the number of requests a client (user, IP, API key, etc.) can make to a system or API within a specific time period.

### Why do we need Rate Limiting?

| Reason | Explanation |
|--------|-------------|
| **Protect the system** | Prevent a single user or bot from overwhelming the servers |
| **Fair usage** | Ensure all users get a fair share of resources |
| **Cost control** | Avoid unexpected spikes in cloud/infrastructure costs |
| **Security** | Mitigate brute-force attacks, DDoS, scraping, and abuse |
| **SLA & Quality** | Maintain consistent response times for legitimate users |

When a client exceeds the allowed limit, the system typically responds with:

- **HTTP Status Code**: `429 Too Many Requests`
- Helpful headers such as:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`
  - `Retry-After`

---

## 2. Fixed Window Rate Limiter (The Focus of This Video)

### Core Idea

Time is divided into **fixed, non-overlapping windows** (e.g., every 60 seconds, every 1 hour, every day).

Each window has its own counter for every client.

- At the **start** of a new window → counter resets to **0**
- Every request in the current window → counter increments by 1
- If counter > allowed limit → request is **rejected**

### Visual Example

```
Window: 1 minute | Limit: 5 requests

Time          | Requests | Counter | Decision
--------------|----------|---------|----------
10:00:00      | Req 1    | 1       | Allowed
10:00:15      | Req 2    | 2       | Allowed
10:00:30      | Req 3    | 3       | Allowed
10:00:45      | Req 4    | 4       | Allowed
10:00:55      | Req 5    | 5       | Allowed
10:00:58      | Req 6    | 6       | Rejected (429)
10:01:00      | ---      | 0       | Window resets
10:01:05      | Req 7    | 1       | Allowed
```

---

## 3. How Fixed Window Works (Step-by-Step)

1. **Identify the client**  
   Usually by: User ID, API Key, IP Address, or a combination.

2. **Determine the current window**  
   ```
   window_id = floor(current_timestamp / window_size)
   ```
   Example (window_size = 60 seconds):
   - Timestamp 1720000065 → window_id = 28666667

3. **Create / Look up the key**  
   ```
   key = "rate_limit:{client_id}:{window_id}"
   ```

4. **Increment the counter** (atomically if possible)

5. **Check against the limit**
   - If `count <= limit` → Allow the request
   - If `count > limit` → Reject with 429

6. **Set expiry** on the key so it automatically cleans up after the window ends.

---

## 4. Advantages of Fixed Window

| Advantage | Why it matters |
|-----------|----------------|
| **Extremely simple** | Easy to understand and implement |
| **Very low memory** | Only one integer (counter) per client per window |
| **Fast** | O(1) time complexity |
| **Easy to implement in Redis** | `INCR` + `EXPIRE` is enough |
| **Predictable reset times** | Clients know exactly when the next window starts |

---

## 5. The Major Problem: Boundary Burst (Window Edge Issue)

This is the most important weakness of the Fixed Window algorithm.

### The Problem Explained

Suppose the limit is **100 requests per minute**.

A clever (or unlucky) client can do this:

```
59th second of Window 1 → sends 100 requests  → Allowed
1st second of Window 2  → sends 100 requests  → Allowed
```

**Result**: 200 requests in just **2 seconds** — double the intended rate!

This happens at **every** window boundary.

### Real-world impact
- Sudden traffic spikes
- Can overload downstream services
- Unfair to users who spread requests evenly

---

## 6. Simple Implementation (Pseudocode)

```python
def is_allowed(client_id: str, limit: int, window_size: int) -> bool:
    current_time = get_current_timestamp()
    window_id = current_time // window_size
    
    key = f"rate:{client_id}:{window_id}"
    
    # Atomic increment (in Redis this is INCR)
    count = redis.incr(key)
    
    if count == 1:
        # First request in this window → set expiry
        redis.expire(key, window_size)
    
    if count > limit:
        return False   # Reject
    return True        # Allow
```

### Redis Commands (Production style)
```bash
INCR rate:user123:28666667
EXPIRE rate:user123:28666667 60
```

---

## 7. When Should You Use Fixed Window?

**Good fit when:**
- Simplicity is more important than perfect accuracy
- The limit is relatively loose
- Occasional 2× burst is acceptable
- You need the cheapest possible solution (memory + latency)

**Not ideal when:**
- Strict fairness is required
- You cannot tolerate boundary bursts
- High-precision rate control is needed

---

## 8. Quick Comparison with Other Algorithms (Preview)

| Algorithm              | Accuracy | Memory Usage     | Allows Burst | Complexity |
|------------------------|----------|------------------|--------------|------------|
| **Fixed Window**       | Low      | Very Low         | Yes (2×)     | Lowest     |
| Sliding Window Log     | Perfect  | High             | No           | High       |
| Sliding Window Counter | High     | Low              | Minimal      | Medium     |
| Token Bucket           | High     | Low              | Controlled   | Medium     |
| Leaky Bucket           | High     | Low              | No           | Medium     |

---

## 9. Key Takeaways

1. Rate Limiting protects your system from abuse and overload.
2. **Fixed Window** is the simplest algorithm — divide time into fixed intervals and count requests.
3. It uses almost no memory and is very fast.
4. Its biggest flaw is the **boundary burst problem** (up to 2× the limit near window edges).
5. Perfect starting point when learning rate limiting from the very beginning.
6. In production, many systems start with Fixed Window and later move to Token Bucket or Sliding Window Counter for better control.

---

## 10. What’s Next?

In the following videos of the series you will typically see:
- Sliding Window Log
- Sliding Window Counter
- Token Bucket
- Leaky Bucket
- Distributed Rate Limiting challenges (Redis, atomicity, race conditions)
- High-level design of a production-grade rate limiter

---

**End of Notes**