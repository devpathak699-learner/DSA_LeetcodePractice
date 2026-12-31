# Q2. Elimination Game

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | December 31, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/elimination-game/) |
| **Runtime** | 5 ms |
| **Memory** | 43.5 MB |

## Approach

Approach: Mathematical Simulation (Head, Step & Direction)
- Track the first remaining number using head.
- Use step to track the gap between remaining numbers.
- Update head based on elimination direction.
- Reduce remaining elements by half in each round.
- Continue until one number remains.

## Problem Description

<p>You have a list <code>arr</code> of all integers in the range <code>[1, n]</code> sorted in a strictly increasing order. Apply the following algorithm on <code>arr</code>:</p>

<ul>
	<li>Starting from left to right, remove the first number and every other number afterward until you reach the end of the list.</li>
	<li>Repeat the previous step again, but this time from right to left, remove the rightmost number and every other number from the remaining numbers.</li>
	<li>Keep repeating the steps again, alternating left to right and right to left, until a single number remains.</li>
</ul>

<p>Given the integer <code>n</code>, return <em>the last number that remains in</em> <code>arr</code>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">Java</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> n = 9
<strong>Output:</strong> 6
<strong>Explanation:</strong>
arr = [<u>1</u>, 2, <u>3</u>, 4, <u>5</u>, 6, <u>7</u>, 8, <u>9</u>]
arr = [2, <u>4</u>, 6, <u>8</u>]
arr = [<u>2</u>, 6]
arr = [6]
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> n = 1
<strong>Output:</strong> 1
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= n &lt;= 10<sup>9</sup></code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: One line code solution (with explanation), beats 93%, O(logn) time
**Author**: [@zturn](https://leetcode.com/zturn/)
**Upvotes**: 18 👍
**Link**: [View Original Post](https://leetcode.com/problems/elimination-game/solutions/954062/)

---

**Thumbs up if you like it!**

Observations (assuming f(n) is the last number when the input is n):
* f(1) = 1
* f(2n + 1) = f(2n)
* f(2n) = 2(n - (f(n) - 1))
	*  f(n) - 1 is the last number offset (**started from left**) when the input is n
	*  f(n) - 1 is also the last number offset (**started from the right**) when the input is 2n
	* So n - (f(n) - 1) is the last number offset (**started from left**) when the input is 2n
	* Finally, 2(n - (f(n) - 1)) is the last number value when the input is 2n
```
class Solution {
    public int lastRemaining(int n) {
        return n == 1 ? 1 : (n / 2 - lastRemaining(n / 2) + 1) * 2;
    }
}
```

</details>
