# 🔢 Sorting Algorithms in Python

This repository contains implementations of basic sorting algorithms in Python:

- Bubble Sort
- Selection Sort

These algorithms help in understanding fundamental concepts of sorting and algorithm design.

---

## 📌 Algorithms Included

### 🔁 Bubble Sort
Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.

#### ✅ Features:
- Simple and easy to understand
- Optimized with early stopping using a `swapped` flag

#### ⏱️ Time Complexity:
| Case     | Complexity |
|----------|-----------|
| Best     | O(n)      |
| Average  | O(n²)     |
| Worst    | O(n²)     |

---

### 🔍 Selection Sort
Selection Sort selects the smallest element from the unsorted portion and places it at the correct position.

#### ✅ Features:
- Fewer swaps compared to Bubble Sort
- Simple logic

#### ⏱️ Time Complexity:
| Case     | Complexity |
|----------|-----------|
| Best     | O(n²)     |
| Average  | O(n²)     |
| Worst    | O(n²)     |

---

## 🧪 Example

```python
arr = [2, 5, 1, 4, 6, 8, 10]

bubbleSort(arr)
print(arr)  # Output: [1, 2, 4, 5, 6, 8, 10]

selectionSort(arr)
print(arr)  # Output: [1, 2, 4, 5, 6, 8, 10]