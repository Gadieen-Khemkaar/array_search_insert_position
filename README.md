
# Search Insert Position (LeetCode 35)

## Problem Statement
Given a sorted array of distinct integers and a target value, return the index if the target is found.  
If not, return the index where it would be inserted in order.  

You must write an algorithm with **O(log n)** runtime complexity (though this implementation uses O(n)).

---

## Example
### Input
```

nums = \[1,3,5,6], target = 5

```

### Output
```

2

```

### Explanation
- The target `5` exists in the array at index `2`.

---

### Input
```

nums = \[1,3,5,6], target = 2

```

### Output
```

1

````

### Explanation
- The target `2` is not present.  
- It would be inserted before `3`, at index `1`.

---

## Approach
1. Iterate through the array from the beginning.  
2. For each element:
   - If the element is **less than target**, continue checking.  
   - If the element is **equal to or greater than target**, return its index.  
3. If no such element is found, return `nums.size()` to indicate the target would be inserted at the end.

---

## Complexity
- **Time Complexity:** O(n) – because we scan the array linearly.  
- **Space Complexity:** O(1) – constant extra space.  

---

## Code
```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        for(int i=0; i<nums.size(); i++) {
            if(nums[i] < target) {
                continue;
            }
            else if(nums[i] > target || nums[i] == target) {
                return i;
            }
        }
        return nums.size();
    }
};
````

---

## Notes

* This is a simple **linear scan approach**.
* A more optimal solution can be achieved using **binary search (O(log n))**.
