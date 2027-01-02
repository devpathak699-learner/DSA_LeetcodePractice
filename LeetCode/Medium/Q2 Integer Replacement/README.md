# Q2. Integer Replacement

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | January 2, 2027 |
| **Link** | [View Problem](https://leetcode.com/problems/integer-replacement/) |
| **Runtime** | 0 ms |
| **Memory** | 41.9 MB |

## Approach

Approach:
- If n is even, divide it by 2.
- If n is odd and ends in binary 11, add 1 to make more trailing zeros.
- If it ends in 01, subtract 1.
- Special case: when n == 3, subtract 1.

## Problem Description

<p>Given a positive integer <code>n</code>,&nbsp;you can apply one of the following&nbsp;operations:</p>

<ol>
	<li>If <code>n</code> is even, replace <code>n</code> with <code>n / 2</code>.</li>
	<li>If <code>n</code> is odd, replace <code>n</code> with either <code>n + 1</code> or <code>n - 1</code>.</li>
</ol>

<p>Return <em>the minimum number of operations needed for</em> <code>n</code> <em>to become</em> <code>1</code>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">Java</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> n = 8
<strong>Output:</strong> 3
<strong>Explanation:</strong> 8 -&gt; 4 -&gt; 2 -&gt; 1
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> n = 7
<strong>Output:</strong> 4
<strong>Explanation: </strong>7 -&gt; 8 -&gt; 4 -&gt; 2 -&gt; 1
or 7 -&gt; 6 -&gt; 3 -&gt; 2 -&gt; 1
</pre>

<p><strong class="example">Example 3:</strong></p>

<pre><strong>Input:</strong> n = 4
<strong>Output:</strong> 2
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= n &lt;= 2<sup>31</sup> - 1</code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: JAVA UNIQUE RECURSION SOLUTION!
**Author**: [@a11h](https://leetcode.com/a11h/)
**Upvotes**: 25 👍
**Link**: [View Original Post](https://leetcode.com/problems/integer-replacement/solutions/625874/)

---

ok! lets do this!
first of all
what does the question ask!
**WE NEED TO GO FROM A NUMBER "N" TO 1 IN MINIMUM NUMBER OF STEPS!**
we are allowed to 
1> replace n by n/2 if n is even
2>replace n by n+1 or n-1 when n is odd

# INTUITION -1(correct)
BY intuition what comes to mind is  we need to maximise the number of times we  reach an even number because then we are able to reduce the number by half of the original number

# INTUITION -2 (incorrect)
we need   to reach 1 hence its better if we reduce the number everytime rather than increasing it  when we get to odd number !

intuition 1 is absolutely correct

but there is a problem with intuition 2 for numbers of the form
a=2^i - 1 (for i>3)

let me explain:
if i=4
then a =15

we have two choices:

15->14->7->6->3->2->1 (7 steps)

15-16->8>4>2->1 (6 steps)

wow!
what a weird behaviour!!

anyways this is the main ascpect of the question, that its not always beneficial to reduce the number by 1.


# Solution:

```
class Solution {
    public int integerReplacement(int n) {
    return replace((long)n);
    }
    
    int replace(long n)
    {
       int ans=0;
        if(n<=1)
        {
            return 0;
        }
        
        if(n%2==0)
        {
            ans=1+replace(n/2);
        }
        else
        {
            ans=1+Math.min(replace(n+1),replace(n-1));
        }
        return ans;
        
}
}
```

explanation:
so basically we are using recursion to find out whether it is beneficial to use n+1 or n-1 to make our decision!



P.S
I SEE A LOT OF PEOPLE DOING VERY COMPLEX BIT MANIPULATIONS AND USING BIT COUNT LIBRARIES!
I PERSONALLY FEEL MY APPROACH IS MORE INTUITIVE AND EASY TO UNDERSTAND!

HOPE IT HELPS:
PLEASE UPVOTE IF THIS POST HELPED YOU!

</details>
