# Max Consecutive Ones

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given a binary array `nums`, return  *the maximum number of consecutive* `1` *'s in the array*.

 

Original
Python3
 **Example 1:** 

```
Input: nums = [1,1,0,1,1,1]
Output: 3
Explanation: The first two digits or the last three digits are consecutive 1s. The maximum number of consecutive 1s is 3.

```

 **Example 2:** 

```
Input: nums = [1,0,1,1,0,1]
Output: 2

```

 

 **Constraints:** 

- 1 <= nums.length <= 105
- nums[i] is either 0 or 1.

## Solution

**Language:** Python  
**Runtime:** 13 ms (beats 73.90%)  
**Memory:** 21.7 MB (beats 87.80%)  
**Submitted:** 2026-12-10T04:21:35.814Z  

```py
class Solution:
    def findMaxConsecutiveOnes(self, nums):
        count = 0
        max_count = 0
        for i in nums:
            if i == 1:
                count += 1
            else:
                count = 0
            if count > max_count:
                max_count = count
        return max_count
```

---

[View on LeetCode](https://leetcode.com/problems/max-consecutive-ones/)