# Q3. Perfect Rectangle

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Hard |
| **Language** | java |
| **Solved On** | December 31, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/perfect-rectangle/) |
| **Runtime** | 41 ms |
| **Memory** | 55.8 MB |

## Approach

Simple Explanation
1. Find the outermost boundaries of all rectangles.
2. Calculate the total area of all small rectangles.
3. Store all four corners of every rectangle in a HashSet.
4. If a corner already exists, remove it; otherwise, add it.
5. Check whether the total area equals the area of the big rectangle.
6. Finally, check whether only the four outer corners remain.
If both conditions are satisfied, return true.

## Problem Description

<p>Given an array <code>rectangles</code> where <code>rectangles[i] = [x<sub>i</sub>, y<sub>i</sub>, a<sub>i</sub>, b<sub>i</sub>]</code> represents an axis-aligned rectangle. The bottom-left point of the rectangle is <code>(x<sub>i</sub>, y<sub>i</sub>)</code> and the top-right point of it is <code>(a<sub>i</sub>, b<sub>i</sub>)</code>.</p>

<p>Return <code>true</code> <em>if all the rectangles together form an exact cover of a rectangular region</em>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">Java</button></span></span><strong class="example">Example 1:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2021/03/27/perectrec1-plane.jpg" style="width: 300px; height: 294px;">
<pre><strong>Input:</strong> rectangles = [[1,1,3,3],[3,1,4,2],[3,2,4,4],[1,3,2,4],[2,3,3,4]]
<strong>Output:</strong> true
<strong>Explanation:</strong> All 5 rectangles together form an exact cover of a rectangular region.
</pre>

<p><strong class="example">Example 2:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2021/03/27/perfectrec2-plane.jpg" style="width: 300px; height: 294px;">
<pre><strong>Input:</strong> rectangles = [[1,1,2,3],[1,3,2,4],[3,1,4,2],[3,2,4,4]]
<strong>Output:</strong> false
<strong>Explanation:</strong> Because there is a gap between the two rectangular regions.
</pre>

<p><strong class="example">Example 3:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2021/03/27/perfecrrec4-plane.jpg" style="width: 300px; height: 294px;">
<pre><strong>Input:</strong> rectangles = [[1,1,3,3],[3,1,4,2],[1,3,2,4],[2,2,4,4]]
<strong>Output:</strong> false
<strong>Explanation:</strong> Because two of the rectangles overlap with each other.
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= rectangles.length &lt;= 2 * 10<sup>4</sup></code></li>
	<li><code>rectangles[i].length == 4</code></li>
	<li><code>-10<sup>5</sup> &lt;= x<sub>i</sub> &lt; a<sub>i</sub> &lt;= 10<sup>5</sup></code></li>
	<li><code>-10<sup>5</sup> &lt;= y<sub>i</sub> &lt; b<sub>i</sub> &lt;= 10<sup>5</sup></code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: ✅ Java | Easy Understanding | Simple Maths
**Author**: [@kalinga](https://leetcode.com/kalinga/)
**Upvotes**: 5 👍
**Link**: [View Original Post](https://leetcode.com/problems/perfect-rectangle/solutions/2989119/)

---

**THE INTUITION BEHIND THE APPROACH IS SIMPLE MATH. MANUALLY FINDING ALL COORDINATES OF EACH RECTANGLE AND FINDING COORDINATES OF RECTANGLE IN WHOLE AND IF THEY ARE EQUAL THEN RETURN TRUE OR RETURN FALSE.**
```
class Solution {
    public boolean isRectangleCover(int[][] rectangles) {
        HashSet<String> hs=new HashSet<>();
        int area=0;
        int minX=Integer.MAX_VALUE;
        int minY=Integer.MAX_VALUE;
        int maxA=Integer.MIN_VALUE;
        int maxB=Integer.MIN_VALUE;
        for(int i=0;i<rectangles.length;i++){
            int x=rectangles[i][0];
            int y=rectangles[i][1];
            int a=rectangles[i][2];
            int b=rectangles[i][3];
            area+=Math.abs(y-b)*Math.abs(x-a);
            minX=Math.min(minX,x);
            minY=Math.min(minY,y);
            maxA=Math.max(maxA,a);
            maxB=Math.max(maxB,b);
            String bottomLeft=x+":"+y;
            String bottomRight=a+":"+y;
            String topLeft=x+":"+b;
            String topRight=a+":"+b;
            if(!hs.contains(bottomLeft))
                hs.add(bottomLeft);
            else
                hs.remove(bottomLeft);
            if(!hs.contains(bottomRight))
                hs.add(bottomRight);
            else
                hs.remove(bottomRight);
            if(!hs.contains(topLeft))
                hs.add(topLeft);
            else
                hs.remove(topLeft);
            if(!hs.contains(topRight))
                hs.add(topRight);
            else
                hs.remove(topRight);
        }
        String FullbottomLeft=minX+":"+minY;
        String FullbottomRight=maxA+":"+minY;
        String FulltopLeft=minX+":"+maxB;
        String FulltopRight=maxA+":"+maxB;
        if(!(hs.size()==4) || !hs.contains(FullbottomLeft) || !hs.contains(FullbottomRight) || !hs.contains(FulltopRight) || !hs.contains(FulltopLeft))
            return false;
        int newarea=Math.abs(minX-maxA)*Math.abs(minY-maxB);
        if(newarea==area)
            return true;
        return false;
        
    }
}
```
**IF YOU LIKED THE APPROACH PLEASE UPVOTE \uD83D\uDE4F\uD83D\uDE4F\uD83D\uDE4F**

</details>
