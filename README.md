# Maximum Subarray

**LeetCode Problem #53** • **Difficulty: Medium**

## 📋 Problem Statement
Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

## 🧠 Solution Approach: Kadane's Algorithm

### Key Insight
At each position, decide whether to:
- **Extend** the previous subarray, or
- **Start fresh** from the current element

### Algorithm Steps
1. **Initialize** two variables:
   - `currentSum` - maximum sum ending at current position
   - `maxSum` - global maximum sum found so far

2. **Iterate** through the array:
   - Update `currentSum = max(nums[i], currentSum + nums[i])`
   - Update `maxSum = max(maxSum, currentSum)`

3. **Return** `maxSum`

- **Space Complexity:** O(1) - Only uses constant extra space

## 📊 Walkthrough Example
