As a developer building a payment system, the timing and lifecycle of the **idempotency key** on the frontend are critical to ensuring "exactly-once" delivery. You generate the key at the moment the **intent to pay** is established, not just when a button is clicked, to ensure that multiple legitimate payments can still occur while accidental duplicates are blocked.

Here is the professional workflow for generating and managing these keys in the frontend:

### 1. When to Generate the Key
The key should be generated **as soon as the payment form or "checkout session" is initialized**. 
*   **The Logic:** You do not want to generate a new key every time the "Pay" button is clicked. If the user clicks the button, the network lags, and they click it again, generating a new key on the second click would result in two different keys for the same intended transaction, causing a double charge.
*   **Unique Identifier:** Use a **Version 4 UUID** or a similar random string with enough entropy to avoid collisions. This ensures that even if millions of users are paying at the same time, their keys won't overlap.

### 2. Handling Multiple Payments to the Same Recipient
The key represents a **specific transaction instance**, not a relationship between a user and a recipient.
*   **New Transaction = New Key:** If a user pays a recipient $10, completes it, and then decides to pay them another $10, this is a **separate scalar transaction**. The frontend must start a new "payment flow," which involves generating a brand-new idempotency key.
*   **Retry Logic:** If the *first* $10 payment fails due to a network error (an "ambiguous failure"), the frontend should retry the request using the **same original key**. This tells the server: "I am still trying to finish that specific first $10 payment; please don't start a second one".

### 3. Frontend Implementation Steps
*   **Step A: Store the Key:** Keep the generated key in your application state (e.g., React state, Vuex, or a hidden form field).
*   **Step B: The "Pay" Action:** When the user clicks "Pay," disable the button immediately to prevent "button mashing". Send the request with the key in the headers (e.g., `Idempotency-Key: <UUID>`).
*   **Step C: Handle Errors:** If you receive a **transient fault** (like a 503 error or a timeout), your frontend code should automatically retry the request with the **same key** using exponential backoff and jitter.
*   **Step D: Success/Cleanup:** Once you receive a successful response (200 OK), clear the key from your state. If the user wants to pay again, navigate them to a fresh screen that triggers the generation of a *new* key for the next transaction.

### 4. Why You Don't Use "Deterministic" Hashes
It is a common mistake (an "antipattern") to generate a key by hashing the payload (e.g., `hash(user_id + recipient_id + amount)`). If the user legitimately wants to send the same recipient the same amount twice in one day, the hash would be identical, and the server would mistakenly block the second payment as a duplicate. By using a random **UUID generated at the start of the session**, you uniquely identify the *intent* rather than the *data*.

***

**Analogy for Understanding:**
Think of the idempotency key like a **Ticket Number** at a deli. When you walk in and decide you want a sandwich, you take a ticket (Generate Key). If you lose your place in line and ask the clerk "Did you make my sandwich yet?" you show them your ticket number. They check their counter; if they already made it, they give it to you. If they haven't, they make it now. Once you finish your sandwich and decide you want a *second* different sandwich, you must **take a new ticket** (New Key). Without a new ticket, the clerk would just look at your old one and say, "I already gave you that sandwich!"

**[Next Topic](idempotency-http-headers-vs-body.md)**