# Q1. Rotate Function

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | January 2, 2027 |
| **Link** | [View Problem](https://leetcode.com/problems/rotate-function/) |
| **Runtime** | 4 ms |
| **Memory** | 93.5 MB |

## Approach

Approach:

Instead of calculating every rotation separately (which takes O(n^2), we use a mathematical formula to calculate the next rotation in constant time.
1. Calculate the sum of all array elements.
2. Calculate the initial rotation value F(0).
3. Calculate every next rotation using:

F(k)=F(k-1)+sum-n\times nums[n-k]

4. Keep updating the maximum value.

## Problem Description

<p>You are given an integer array <code>nums</code> of length <code>n</code>.</p>

<p>Assume <code>arr<sub>k</sub></code> to be an array obtained by rotating <code>nums</code> by <code>k</code> positions clock-wise. We define the <strong>rotation function</strong> <code>F</code> on <code>nums</code> as follow:</p>

<ul>
	<li><code>F(k) = 0 * arr<sub>k</sub>[0] + 1 * arr<sub>k</sub>[1] + ... + (n - 1) * arr<sub>k</sub>[n - 1].</code></li>
</ul>

<p>Return <em>the maximum value of</em> <code>F(0), F(1), ..., F(n-1)</code>.</p>

<p>The test cases are generated so that the answer fits in a <strong>32-bit</strong> integer.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">Java</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> nums = [4,3,2,6]
<strong>Output:</strong> 26
<strong>Explanation:</strong>
F(0) = (0 * 4) + (1 * 3) + (2 * 2) + (3 * 6) = 0 + 3 + 4 + 18 = 25
F(1) = (0 * 6) + (1 * 4) + (2 * 3) + (3 * 2) = 0 + 4 + 6 + 6 = 16
F(2) = (0 * 2) + (1 * 6) + (2 * 4) + (3 * 3) = 0 + 6 + 8 + 9 = 23
F(3) = (0 * 3) + (1 * 2) + (2 * 6) + (3 * 4) = 0 + 2 + 12 + 12 = 26
So the maximum value of F(0), F(1), F(2), F(3) is F(3) = 26.
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> nums = [100]
<strong>Output:</strong> 0
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>n == nums.length</code></li>
	<li><code>1 &lt;= n &lt;= 10<sup>5</sup></code></li>
	<li><code>-100 &lt;= nums[i] &lt;= 100</code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: DP Code Explained in Detail | O (N) time | O (N) space
**Author**: [@aayush912](https://leetcode.com/aayush912/)
**Upvotes**: 225 👍
**Link**: [View Original Post](https://leetcode.com/problems/rotate-function/solutions/1243652/)

---

**EXPLANATION**

Let us do some pre-processing using basic Maths.

Let the array elements be: [*a b c d e*].

**Length of array *represented by N*** = 5  
**Sum of elements of array *represented by SUM*** = a + b + c + d + e

Now, as per the question :

F(0) = (0 * a) + (1 * b) + (2 * c) + (3 * d) + (4 * e) = 0 + b + 2c + 3d + 4e
F(1) = (1 * a) + (2 * b) + (3 * c) + (4 * d) + (0 * e) = a + 2b + 3c + 4d + 0
F(2) = (2 * a) + (3 * b) + (4 * c) + (0 * d) + (1 * e) = 2a + 3b + 4c + 0 + e

Now subtracting 2 equations, 

**F(1) - F(0)** = a + b + c + d - 4e = a + b + c + d + e - 5e
Therefore, **F(1)** = **F(0)** + a + b + c + d + e - 5e = **F(0) + SUM - N***e

**F(2) - F(1)** = a + b + c + e - 4d = a + b + c + d + e - 5d
Therefore, **F(2)** = **F(1)** + a + b + c + d + e - 5d = **F(1) + SUM - N***d

Generalizing it, we get the following relation:

**F(K) = F(K-1) + SUM - N * (( K-1)th element from end of array)**
i.e. **F(K) = F(K-1) + SUM - N * (array [N - 1 - (K-1)])** = **F(K-1) + SUM - N * (array [N - K])**

Now, I think it is pretty much clear that we can use a 1D DP array to solve this question as depicted in the code below.

*------Please upvote if you liked the solution.  Please put your thoughts/doubts/queries in the comment section below.  I will try my best to answer them.------*
```
class Solution {
    public int maxRotateFunction (int[] A) {
        if (A == null || A.length == 0)
            return 0;
        int sum = 0, F0 = 0, max = Integer.MIN_VALUE;
        for (int i = 0; i < A.length; i++) {
            sum += A [i];
            F0 += i * A [i];
        }
        int dp [] = new int [A.length];
        dp [0] = F0;
        max = dp [0];
        for (int i = 1; i < A.length; i++) {
            dp [i] = dp [i-1] + sum - A.length * A [A.length - i];
            max = Math.max (max, dp [i]);
        }
        return max;
    }
}
```

Please **upvote!** if you like the solution.

</details>
