This markdown document summarizes the key concepts covered in our exploration of APIs and distributed systems, designed for your GitHub repository.

# API Architecture & Distributed Systems: Core Concepts

## 1. What is an API?
An **Application Programming Interface (API)** is a set of constructs that allow developers to create complex functionality by **abstracting away underlying complexity**. They provide a recognizable entry point (usually an object) to access logic without needing to understand low-level implementation.

### The Mental Model
*   **Request = Input:** Data sent via HTTP verbs (GET, POST, etc.).
*   **API = Function:** The logic layer that processes inputs using objects and methods.
*   **Response = Output:** The resulting status code and data body.
*   **Network = Failure Zone:** The unreliable space where requests or responses can be lost.

---

## 2. HTTP Methods (The Verbs)
Web APIs use standard HTTP methods to indicate the purpose of a request. These are categorized by **Safety** (no state change) and **Idempotency** (multiple calls result in the same state).

| Method | Purpose | Safe? | Idempotent? |
| :--- | :--- | :--- | :--- |
| **GET** | Retrieve data | Yes | Yes |
| **POST** | Create resource / Side effects | No | No |
| **PUT** | Replace a resource | No | Yes |
| **PATCH** | Partial modification | No | No |
| **DELETE** | Remove a resource | No | Yes |

---

## 3. The Reality of Distributed Systems
Distributed systems consist of independent components communicating over a network. Designing for them requires abandoning **The 8 Fallacies of Distributed Computing**:
1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology doesn't change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

### Transient Faults
Most network failures are **transient**—momentary losses of connectivity, service timeouts, or cloud-based **throttling** to protect shared resources. These are self-correcting if retried after a delay.

---

## 4. Delivery Semantics
How a system handles message delivery defines its reliability and complexity.

*   **At-Most-Once:** Messages may be lost but never redelivered (suitable for monitoring metrics).
*   **At-Least-Once:** No messages are lost, but duplicates may occur (requires deduplication on the consumer side).
*   **Exactly-Once:** The most difficult and expensive to implement; ensures side effects happen precisely once (critical for financial use cases).

---

## 5. Building Robust APIs: Idempotency
To achieve **Exactly-Once** results in a failure zone, APIs must be **Idempotent**. This means calling the same operation multiple times leaves the system in the same state.

### Idempotency Keys
For non-idempotent methods (like `POST`), clients send a unique **Idempotency Key** (typically a **V4 UUID**).
1. **Server receives key:** If it's new, the server processes the request and caches the result.
2. **Server sees key again:** If the client retries due to a network break, the server returns the **cached response** without re-executing side effects.

---

## 6. Responsible Retry Strategies
When a request fails in the "Failure Zone," the client should retry, but it must be done as a "good distributed citizen".

*   **Exponential Backoff:** Clients increase the wait time between retries (e.g., $2^n$ seconds) to avoid hammering a struggling server.
*   **Jitter (Randomness):** Adding random variation to the backoff time prevents a **"Thundering Herd"**—where many clients retry at the exact same moment, causing a spike that crashes the server.
*   **Circuit Breaker:** If a service fails repeatedly, the system "trips" the circuit and stops all retry attempts for a period to let the service recover.

***

**Analogy for Revision:**
Building an API in a distributed system is like **mailing a check in a storm**. The check is your **Request**, the mail service is the **Network (Failure Zone)**, and the bank is the **API (Function)**. Because the mail might get lost, you keep a record of the check number (**Idempotency Key**). If the bank receives two checks with the same number, they only process the first one and send you a receipt for both (**Deterministic Response**), ensuring you don't pay twice (**Exactly-Once Delivery**).