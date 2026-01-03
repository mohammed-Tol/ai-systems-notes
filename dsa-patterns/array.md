# Arrays — Quick Revision Notes (Interview Ready)

## What is an Array?
- Contiguous memory
- Same data type
- 0-based indexing
- Random access

---

## Time & Space Basics

| Operation | Time |
|---------|------|
| Access | O(1) |
| Update | O(1) |
| Traverse | O(n) |
| Insert/Delete (middle) | O(n) |

Space: **O(n)**

---

## Core Thinking Rules (Memorize)

- ❌ Nested loops → usually too slow
- ✅ One pass if possible
- ✅ Use pointers instead of extra arrays
- Ask: **Do I need order?**

---

## Common Array Patterns

### 1️⃣ One-Pass Tracking
Use when:
- Finding max/min/profit
- Comparing past vs current

**LeetCode Problems**
*Best Time to Buy and Sell Stock*: [LeetCodeLink](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/?envType=study-plan-v2&envId=top-interview-150)

**[Next Topic](HashMap_Dictionary.md)**
