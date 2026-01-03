As a DSA expert, I have compiled these notes on **HashMaps** and **Dictionaries** (often referred to as **associative arrays**) based on the sources provided.

### 1. Conceptual Overview
A **HashMap** or **Dictionary** is a data structure that allows for the storage of **key-value pairs**. It acts as an **associative array** where arbitrary keys (like strings) are converted into array indices using a **hash function**.

*   **Hash Function:** This function maps the domain of keys ($U$) to a specific range of array indices.
*   **Buckets and Collisions:** A **collision** occurs when two distinct keys map to the same index. The simplest way to handle this is by storing a **linked list** (or "bucket") of all values at that index.

### 2. Time Complexities
The primary advantage of HashMaps is their efficiency, as items in an array are **statically addressed**.

| Operation | Average Case | Worst Case |
| :--- | :--- | :--- |
| **Insertion** | **$O(1)$** | **$O(n)$** (if table doubling is required) |
| **Deletion** | **$O(1)$** | **$O(n)$** (if many collisions occur at one index) |
| **Lookup** | **$O(1)$** | **$O(n)$** |

*   **Amortized Analysis:** While an insertion might take $O(n)$ if the table needs to double in size to accommodate more elements, the **amortized cost** (average cost over a sequence of operations) remains **$O(1)$**.
*   **Load Factor:** If the number of keys ($|S|$) is proportional to the table size ($n$), the expected running time for operations is **$O(1)$**, provided a universal hash family is used.

### 3. Key Differences: HashMap vs. Dictionary
The sources treat these terms largely as implementation versus abstraction:
*   **Dictionary:** Generally used as an **abstracted concept** in languages like Python to represent an associative array. 
*   **HashMap:** A specific implementation of a **Map interface** that uses hashing.
*   **Internal Storing:** A HashMap uses a hashing technique to store objects as key-value pairs. In contrast, related structures like a **HashSet** actually use a HashMap internally, associating each added object with a **dummy value**.

### 4. Practical DSA Examples
*   **Frequency Counting:** In the **Valid Anagram** problem, a HashMap can store character frequencies (`char → count`). You increment counts for one string and decrement for the other; if any count becomes negative or non-zero, they are not anagrams.
*   **Existence Checks:** The **Contains Duplicate** problem uses a map to track the frequency of numbers. If any number's count exceeds one, a duplicate is found.
*   **Mapping Positions:** In **Contains Duplicate II**, a HashMap stores the **value → index** to calculate the distance between current and previous occurrences.
*   **LRU Cache:** A common high-level design pattern that combines a **HashMap and a Doubly Linked List** to achieve $O(1)$ for both `get` and `put` operations.

### 5. Real-World Application: Idempotency
In payment systems like **Visanet** or **Stripe**, the HashMap mental model is used for **Idempotency**. A unique **Idempotency-Key** (often a UUID) is sent with a request. The server checks this key against a database (acting like a massive HashMap) to ensure a transaction is **processed exactly once**, even if the request is retried due to network errors.

***

**Analogy:** A HashMap is like a **library with a perfect index**. Instead of walking through every shelf to find a book (which would be $O(n)$), you look at the index (the hash function), which tells you exactly which aisle and shelf to go to (the array index), allowing you to find any book almost instantly ($O(1)$).

**Note On Amortized Analysis:** [Refer](amortized_analysis.md)