Amortized analysis is a method used to find the average cost of an operation over a sequence of many operations. In the context of HashMaps, this explains why we can generally treat insertion as a **constant time $O(1)$ operation**, even though it occasionally becomes very expensive.

Drawing on the sources, here is an in-depth look at how this works:

### 1. The Dynamic Array Constraint
To implement a HashMap, the system must allocate an array of a specific size $n$ at creation time. If the number of elements (keys) we want to store turns out to be significantly larger than $n$, the table will experience excessive collisions, degrading performance regardless of how good the hash function is.

### 2. The Table Doubling Solution
Because array sizes are statically addressed and cannot be changed after they are allocated, systems use a strategy called **table doubling**. 
*   **Initialization:** The table starts with a very small size, $n = O(1)$.
*   **Trigger:** Once the table is filled, the system creates a **new table twice the size** ($2n$).
*   **Migration:** All existing elements from the old table are migrated to the new one. This migration step is the "costly" part of the process, requiring **$O(n)$ time** to move all elements.

### 3. The Math of Amortization
The reason the amortized cost remains $O(1)$ is that the expensive $O(n)$ doubling events occur **infrequently** as the sequence of operations progresses.
*   **Occurrence:** Doubling only happens after the 2nd, 4th, 8th, 16th, etc., insertions. 
*   **Total Work Calculation:** For a sequence of $k$ insertions, the total work consists of:
    1.  The **individual work** for each insertion: $k \cdot O(1)$.
    2.  The **migration work** for every time the table doubled: $O(\sum_{j=0}^{\lg k} 2^j)$. 
*   **Result:** This geometric series ($1 + 2 + 4 + ... + k$) sums to approximately $2k$, which is **$O(k)$**. 
*   **Average:** When you divide the total work ($O(k)$) by the number of operations ($k$), the result is an average, or **amortized cost**, of **$O(1)$ per operation**.

### 4. Comparison of Costs
The following table highlights the difference between the worst-case for a single event and the amortized cost for a sequence:

| Operation | Worst Case (Single Step) | Amortized Case (Sequence) |
| :--- | :--- | :--- |
| **Lookup** | **$O(1)$** | **$O(1)$** |
| **Insertion** | **$O(n)$** (if doubling occurs) | **$O(1)$** |

### Summary of Efficiency
This pattern allows HashMaps to remain efficient for large datasets without the programmer needing to know the exact size of the data in advance. While a specific insertion might be slow (the "worst case"), the **average performance** over thousands or millions of entries remains extremely fast ($O(1)$).

***

**Analogy:** Amortized analysis is like **buying a bulk membership** at a warehouse club (like Costco). Most days, your cost is $0, but once a year you pay a large renewal fee. If you look at that one day, your expenses are huge. However, if you spread that annual fee across every day of the year, the "amortized" cost is just a few cents per day—a manageable, constant expense.

**[two Pointers](two-pointer.md)**