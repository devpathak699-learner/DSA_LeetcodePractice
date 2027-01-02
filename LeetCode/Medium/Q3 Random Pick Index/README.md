# Q3. Random Pick Index

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | January 2, 2027 |
| **Link** | [View Problem](https://leetcode.com/problems/random-pick-index/) |
| **Runtime** | 1408 ms |
| **Memory** | 60.9 MB |

## Approach

Approach:

We can solve this problem using Reservoir Sampling, which selects a random matching index with equal probability.
1. Store the given array in a class variable.
2. In pick(), traverse the entire array.
3. Whenever nums[i] == target, increase the count.
4. Randomly select the current index with probability 1/count.
5. Return the selected index.

## Problem Description

<p>Given an integer array <code>nums</code> with possible <strong>duplicates</strong>, randomly output the index of a given <code>target</code> number. You can assume that the given target number must exist in the array.</p>

<p>Implement the <code>Solution</code> class:</p>

<ul>
	<li><code>Solution(int[] nums)</code> Initializes the object with the array <code>nums</code>.</li>
	<li><code>int pick(int target)</code> Picks a random index <code>i</code> from <code>nums</code> where <code>nums[i] == target</code>. If there are multiple valid i's, then each index should have an equal probability of returning.</li>
</ul>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre><strong>Input</strong>
["Solution", "pick", "pick", "pick"]
[[[1, 2, 3, 3, 3]], [3], [1], [3]]
<strong>Output</strong>
[null, 4, 0, 2]

<strong>Explanation</strong>
Solution solution = new Solution([1, 2, 3, 3, 3]);
solution.pick(3); // It should return either index 2, 3, or 4 randomly. Each index should have equal probability of returning.
solution.pick(1); // It should return 0. Since in the array only nums[0] is equal to 1.
solution.pick(3); // It should return either index 2, 3, or 4 randomly. Each index should have equal probability of returning.
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 2 * 10<sup>4</sup></code></li>
	<li><code>-2<sup>31</sup> &lt;= nums[i] &lt;= 2<sup>31</sup> - 1</code></li>
	<li><code>target</code> is an integer from <code>nums</code>.</li>
	<li>At most <code>10<sup>4</sup></code> calls will be made to <code>pick</code>.</li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: ✅97.87%🔥python3/C/C#/C++/Java🔥Randomized Index Selection for Target Values in an Array🔥
**Author**: [@MrAke](https://leetcode.com/MrAke/)
**Upvotes**: 71 👍
**Link**: [View Original Post](https://leetcode.com/problems/random-pick-index/solutions/4042503/)

---

![Screenshot 2023-08-20 065922.png](https://assets.leetcode.com/users/images/2a849569-493f-4d48-bfe2-9b8fc2be5d95_1694668475.0602646.png)


```Python3 []
class Solution:

    def __init__(self, nums: List[int]):
        self.indices = defaultdict(list)
        for i, num in enumerate(nums):
            self.indices[num].append(i)

    def pick(self, target: int) -> int:
        return random.choice(self.indices[target])

```
```Python []
class Solution:

    def __init__(self, nums: List[int]):
        self.indices = defaultdict(list)
        for i, num in enumerate(nums):
            self.indices[num].append(i)

    def pick(self, target: int) -> int:
        return random.choice(self.indices[target])

```
```C# []
public class Solution
{
    private Dictionary<int, List<int>> indices;

    public Solution(int[] nums)
    {
        indices = new Dictionary<int, List<int>>();
        for (int i = 0; i < nums.Length; i++)
        {
            if (!indices.ContainsKey(nums[i]))
            {
                indices[nums[i]] = new List<int>();
            }
            indices[nums[i]].Add(i);
        }
    }

    public int Pick(int target)
    {
        Random random = new Random();
        List<int> targetIndices = indices.ContainsKey(target) ? indices[target] : new List<int>();
        
        int randomIndex = random.Next(0, targetIndices.Count);
        
        return targetIndices[randomIndex];
    }
}
```
```C []
typedef struct {
    int* nums;
    int numsSize;
} Solution;

Solution* solutionCreate(int* nums, int numsSize) {
    Solution* obj = (Solution*)malloc(sizeof(Solution));
    obj->nums = (int*)malloc(numsSize * sizeof(int));
    obj->numsSize = numsSize;
    
    for (int i = 0; i < numsSize; i++) {
        obj->nums[i] = nums[i];
    }
    
    return obj;
}

int solutionPick(Solution* obj, int target) {
    int count = 0;
    int result = -1;
    
    for (int i = 0; i < obj->numsSize; i++) {
        if (obj->nums[i] == target) {
            count++;
            if (rand() % count == 0) {
                result = i;
            }
        }
    }
    
    return result;
}

void solutionFree(Solution* obj) {
    free(obj->nums);
    free(obj);
}
```
```C++ []
class Solution {
private:
    std::unordered_map<int, std::vector<int>> indices;

public:
    Solution(std::vector<int>& nums) {
        for (int i = 0; i < nums.size(); ++i) {
            indices[nums[i]].push_back(i);
        }
    }

    int pick(int target) {
        std::random_device rd;
        std::mt19937 gen(rd());

        if (indices.find(target) != indices.end()) {
            std::vector<int>& targetIndices = indices[target];
            std::uniform_int_distribution<int> dist(0, targetIndices.size() - 1);
            int randomIndex = dist(gen);
            return targetIndices[randomIndex];
        }

        return -1;
    }
};
```
```Java []
public class Solution {
    private Map<Integer, List<Integer>> indices = new HashMap<>();

    public Solution(int[] nums) {
        for (int i = 0; i < nums.length; i++) {
            if (!indices.containsKey(nums[i])) {
                indices.put(nums[i], new ArrayList<>());
            }
            indices.get(nums[i]).add(i);
        }
    }

    public int pick(int target) {
        Random random = new Random();

        if (indices.containsKey(target)) {
            List<Integer> targetIndices = indices.get(target);
            int randomIndex = random.nextInt(targetIndices.size());
            return targetIndices.get(randomIndex);
        }

        return -1;
    }
}
```


</details>
