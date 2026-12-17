
---

### 3. The Maximum Subarray Problem (Kadane's Algorithm)

```markdown
# Maximum Subarray Problem — Kadane's Algorithm (Java)

A clean, well-commented Java implementation of **Kadane's Algorithm** that finds the contiguous subarray with the largest sum in **linear time** while also tracking the exact start and end indices[cite: 43].

---

## Complexity Analysis
| Metric | Complexity | Description |
| :--- | :--- | :--- |
| **Time Complexity** | **$O(n)$** | Single pass through the input array[cite: 43] |
| **Space Complexity** | **$O(1)$** | Constant extra space using only scalar tracking variables[cite: 43] |

---

## How It Works
At each index `i`, the algorithm decides whether to:
1. **Start a new subarray** at `arr[i]` if the previous running sum is negative (`arr[i] > currentSum + arr[i]`), updating `tempStart = i`, **or**
2. **Extend the existing subarray** by adding `arr[i]` to `currentSum`[cite: 43].

Whenever `currentSum` beats `maxSum`, it locks in the global best sum along with its `start` and `end` indices[cite: 43].

---

## Example Output
Input array:
```text
[ -2, -3, 4, -1, -2, 1, 5, -3 ]
```[cite: 43]

Output:
```text
=== Maximum Subarray Result ===
Subarray: [ 4, -1, -2, 1, 5 ]
Maximum Sum: 7
From index 2 to index 6
