# Concatenation of Array

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | cpp |
| **Solved On** | December 29, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/concatenation-of-array/) |
| **Runtime** | 0 ms |
| **Memory** | 16.7 MB |

## Problem Description

<p>Given an integer array <code>nums</code> of length <code>n</code>, you want to create an array <code>ans</code> of length <code>2n</code> where <code>ans[i] == nums[i]</code> and <code>ans[i + n] == nums[i]</code> for <code>0 &lt;= i &lt; n</code> (<strong>0-indexed</strong>).</p>

<p>Specifically, <code>ans</code> is the <strong>concatenation</strong> of two <code>nums</code> arrays.</p>

<p>Return <em>the array </em><code>ans</code>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">C++</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> nums = [1,2,1]
<strong>Output:</strong> [1,2,1,1,2,1]
<strong>Explanation:</strong> The array ans is formed as follows:
- ans = [nums[0],nums[1],nums[2],nums[0],nums[1],nums[2]]
- ans = [1,2,1,1,2,1]</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> nums = [1,3,2,1]
<strong>Output:</strong> [1,3,2,1,1,3,2,1]
<strong>Explanation:</strong> The array ans is formed as follows:
- ans = [nums[0],nums[1],nums[2],nums[3],nums[0],nums[1],nums[2],nums[3]]
- ans = [1,3,2,1,1,3,2,1]
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>n == nums.length</code></li>
	<li><code>1 &lt;= n &lt;= 1000</code></li>
	<li><code>1 &lt;= nums[i] &lt;= 1000</code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: C++  Easy Solution with different Approaches
**Author**: [@Richa_kochar](https://leetcode.com/Richa_kochar/)
**Upvotes**: 130 👍
**Link**: [View Original Post](https://leetcode.com/problems/concatenation-of-array/solutions/1330474/)

---

**1st Method using extra space.**
```
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums)
    {
        vector<int>ans;
        int n = nums.size();
        for(int i=0;i<n;i++)
        {
            ans.push_back(nums[i]);
        }
        for(int i=0;i<n;i++)
        {
            ans.push_back(nums[i]);
        }
        return ans;
    }
};
```
**2nd method  without extra Space.**
```
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int n=nums.size();
        for(int i=0;i<n;i++)
        {
            nums.push_back(nums[i]);
        }
        return nums;
    }
};
```
**3rd method using copy_n**
```
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int len = nums.size();
        vector<int> res(len * 2);
        copy_n(nums.begin(), len, res.begin());
        copy_n(nums.begin(), len, res.begin() + len);
        return res;
    }
};
```
**4 method using vectors.**
```
class Solution {
public:
    vector<int> getConcatenation(vector<int>& arr1) {
        vector<int> results;
        results.reserve(arr1.size() + arr1.size());
        results.insert(results.end(), arr1.begin(), arr1.end());
        results.insert(results.end(), arr1.begin(), arr1.end());
        return results;
    }
};
```
**5 Method using Maths & vector.**
```
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int n=nums.size();
        vector<int>s(n*2);
        for(int i=0;i<n;i++){
            s[i]=nums[i];
              s[n*2-(n-i)]=nums[i];
        }
        return s;
    }
};
```
**Upvote if this helps you :)**

</details>
