# Number of Steps to Reduce a Number to Zero

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | cpp |
| **Solved On** | December 30, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-to-zero/) |
| **Runtime** | 0 ms |
| **Memory** | 7.8 MB |

## Problem Description

<p>Given an integer <code>num</code>, return <em>the number of steps to reduce it to zero</em>.</p>

<p>In one step, if the current number is even, you have to divide it by <code>2</code>, otherwise, you have to subtract <code>1</code> from it.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">C++</button></span></span><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> num = 14
<strong>Output:</strong> 6
<strong>Explanation:</strong>&nbsp;
Step 1) 14 is even; divide by 2 and obtain 7.&nbsp;
Step 2) 7 is odd; subtract 1 and obtain 6.
Step 3) 6 is even; divide by 2 and obtain 3.&nbsp;
Step 4) 3 is odd; subtract 1 and obtain 2.&nbsp;
Step 5) 2 is even; divide by 2 and obtain 1.&nbsp;
Step 6) 1 is odd; subtract 1 and obtain 0.
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> num = 8
<strong>Output:</strong> 4
<strong>Explanation:</strong>&nbsp;
Step 1) 8 is even; divide by 2 and obtain 4.&nbsp;
Step 2) 4 is even; divide by 2 and obtain 2.&nbsp;
Step 3) 2 is even; divide by 2 and obtain 1.&nbsp;
Step 4) 1 is odd; subtract 1 and obtain 0.
</pre>

<p><strong class="example">Example 3:</strong></p>

<pre><strong>Input:</strong> num = 123
<strong>Output:</strong> 12
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>0 &lt;= num &lt;= 10<sup>6</sup></code></li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: C++ | Short w/ 4 Approaches - O(1) Space ✅
**Author**: [@prantik0128](https://leetcode.com/prantik0128/)
**Upvotes**: 46 👍
**Link**: [View Original Post](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-to-zero/solutions/2077956/)

---

##### Basic Iterative/Intuitive Approach
**Time Complexity : O(logN)
Space Complexity : O(1)**
```
class Solution {
public:
    int numberOfSteps(int num) { // number of steps to reach 0
        int count=0; // count of steps
        while(num){ // while num is not 0
            if(num%2) // if num is odd
                --num; // decrement num
			else // if num is even
                num=num/2; // divide num by 2
            ++count; // increment count
        }
        return count; // return count    
    }
};
```

##### Recursive Approach
**Time Complexity : O(logN)
Space Complexity : O(N)**
```
class Solution {
public:
    int numberOfSteps(int num) { // number of steps to reach 0
        if(num==0) return 0; // base case 1 
        if(num==1) return 1; // base case 2
        return numberOfSteps(num/2)+(num%2==0?1:2); // recursive case and add 1 if num is odd else add 2
    }
};
```
##### Bit-Manipulation Approach
**Time Complexity : O(No. of bits in N)
Space Complexity : O(1)**
```
class Solution {
public:
int numberOfSteps(int num) { //  number of steps to reach 0    
        int count = 0; // number of steps 
        while(num){ // while n is not 0
            num = num & 1 ? num - 1 : num >> 1; // if n is odd, subtract 1, else right shift by 1
            count++; // increment count
        }
        return count; // return count
    }
};
```
##### Builtin Functions
**Time Complexity :  O(No. of bits in N)
Space Complexity : O(1)**
```
class Solution {
public:
    int numberOfSteps(int num) { // number of steps to reach 0
        return num == 0 ? 0 : sizeof(num) * 8 - __builtin_clz(num) + __builtin_popcount(num) - 1; 
        // if num is 0, return 0 directly else length of num * 8 - number of leading zeros + number of 1s - 1
    }
};
```

</details>
