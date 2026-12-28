1.  MAX POINTS OBTAIN FROM CARDS
2.  MAX CONSECUTIVE ONE III
------------------------------------------------------

Q1. There are several cards arranged in a row, and each card has an associated number of points. The points are given in the integer array cardPoints.
In one step, you can take one card from the beginning or from the end of the row. You have to take exactly k cards.
Your score is the sum of the points of the cards you have taken.
Given the integer array cardPoints and the integer k, return the maximum score you can obtain.

Sol. 

class Solution {
    public int maxScore(int[] cardPoints, int k) {
        int i = 0 ; 
        int j = cardPoints.length - k ;
        int sum = 0 ;
        

        for(int n = j ; n <= cardPoints.length - 1 ; n++){
            sum = sum + cardPoints[n];
        }
        int newSum = sum;
        for(int n = 1 ; n <= k ; n++){
            newSum = newSum - cardPoints[j] + cardPoints[i];

            i++;
            j++;

            sum = Math.max(sum, newSum);
        }
        
        return sum;
    }
}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q2. Given a binary array nums and an integer k, return the maximum number of consecutive 1's in the array if you can flip at most k 0's.

Sol. 
class Solution {
    public int longestOnes(int[] nums, int k) {
        int i = 0 ;
        int zeroes = 0 ;
        int maxlen = 0 ;

        for(int j = 0; j< nums.length ; j++){
            if(nums[j]==0){
                zeroes++;
            }
            while(zeroes>k){
                if(nums[i] == 0){
                    zeroes--;
                }
                    i++;

            }
            maxlen = Math.max(maxlen, j-i+1);
        }
        return maxlen;
    }
}


---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q3. BINARY SUBARRAYS WITH SUM (LeetCode 930)

Problem: Given a binary array nums and an integer goal, return the number of non-empty contiguous subarrays whose sum is exactly goal.

Link: https://leetcode.com/problems/binary-subarrays-with-sum/

Pattern: Prefix Sum + HashMap (frequency) / Sliding Window (AtMost technique)

APPROACH 1: PREFIX SUM + HASHMAP

Idea: For a current prefix sum P, a previous prefix sum P - goal identifies a subarray ending at the current index whose sum is goal. Store the frequency of each prefix sum because the same prefix sum can occur multiple times.

Sol.

import java.util.HashMap;

class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        int prefixSum = 0;
        int count = 0;
        HashMap<Integer, Integer> map = new HashMap<>();
        map.put(0, 1);

        for (int i = 0; i < nums.length; i++) {
            prefixSum += nums[i];
            if (map.containsKey(prefixSum - goal)) {
                count += map.get(prefixSum - goal);
            }
            map.put(prefixSum, map.getOrDefault(prefixSum, 0) + 1);
        }
        return count;
    }
}

Time Complexity: O(n) average time.
Space Complexity: O(n) for the HashMap.

APPROACH 2: SLIDING WINDOW — ATMOST DIFFERENCE (SUBMITTED)

Idea: The number of subarrays with sum exactly goal equals the number with sum at most goal minus the number with sum at most goal - 1.

Exactly(goal) = AtMost(goal) - AtMost(goal - 1)

The atMost helper counts all subarrays whose sum is no greater than k. Since nums is binary (all values are non-negative), a sliding window can maintain a valid window. For each right endpoint, every start index from left through right forms a valid subarray, so add right - left + 1.

Sol.

class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        return atMost(nums, goal) - atMost(nums, goal - 1);
    }

    private int atMost(int[] nums, int k) {
        if (k < 0) {
            return 0;
        }

        int left = 0;
        int sum = 0;
        int count = 0;

        for (int right = 0; right < nums.length; right++) {
            sum += nums[right];

            while (sum > k) {
                sum -= nums[left];
                left++;
            }

            count += right - left + 1;
        }
        return count;
    }
}

Time Complexity: O(n), because each pointer moves at most n times; two atMost passes remain O(n).
Space Complexity: O(1).

Why the subtraction works: AtMost(goal) includes subarrays with sums 0 through goal. AtMost(goal - 1) includes subarrays with sums 0 through goal - 1. Subtracting removes all smaller sums and leaves only subarrays with sum exactly goal.

Important constraint: This sliding-window atMost method relies on non-negative array elements. It is valid for this binary array, but is not a general replacement for prefix sum + HashMap when negative values are allowed.

Submission: Accepted — 61/61 test cases passed; runtime 1 ms; memory 50.12 MB (Dec 24, 2026). This acceptance result is for Approach 2. Acceptance of Approach 1 has not been separately recorded.

------------------------------------------------------
Q4. MAXIMUM AVERAGE SUBARRAY I (LeetCode 643)

Link: https://leetcode.com/problems/maximum-average-subarray-i/

Problem: Return the maximum average of a contiguous subarray of exactly k elements.

Pattern: Fixed-size sliding window.

Brute force (conceptual, not submitted): Recompute each window sum independently, O((n-k+1)k) time, O(1) auxiliary space.

Optimal sliding window (Accepted):

```java
class Solution {
    public double findMaxAverage(int[] nums, int k) {
        int n = nums.length;
        double maxSum = 0;
        for (int i = 0; i < k; i++) {
            maxSum += nums[i];
        }
        double currentSum = maxSum;
        for (int i = k; i < n; i++) {
            currentSum += nums[i] - nums[i - k];
            maxSum = Math.max(maxSum, currentSum);
        }
        return maxSum / k;
    }
}
```

Initialize the first window, then add the incoming element and subtract the outgoing element at i-k. Since k is fixed, maximizing sum also maximizes average. Divide only once at the end.

Dry run: [1,12,-5,-6,50,3], k=4 -> sums 2,51,42 -> max 51 -> average 12.75.

Edge cases: k=1, k=n, all negative, all zero, identical values. Initialize maxSum with the actual first window sum, not zero, before comparisons.

Time O(n), auxiliary space O(1). Submission: Accepted 128/128; runtime 5 ms (beats 34.48%); memory 69.13 MB (beats 44.75%); Dec 28, 2026 at 22:51.

### Integer-based sliding window refinement (Accepted)

```java
class Solution {
    public double findMaxAverage(int[] nums, int k) {
        int n = nums.length;
        int maxSum = 0;
        for (int i = 0; i < k; i++) {
            maxSum += nums[i];
        }
        int currentSum = maxSum;
        for (int i = k; i < n; i++) {
            currentSum += nums[i] - nums[i - k];
            maxSum = Math.max(maxSum, currentSum);
        }
        return (double)maxSum / k;
    }
}
```

Absolute window sum <= 10^9 under constraints, safe in int. Cast before division to avoid integer truncation. Time O(n), auxiliary space O(1).

Submission: Accepted 128/128; runtime 3 ms (beats 89.54%); memory 69.25 MB (beats 25.86%); Dec 28, 2026 at 23:59.

Comparison: Original double implementation 5 ms / 69.13 MB; integer refinement 3 ms / 69.25 MB. Reported runtime decreased 40%, with runtime percentile improving by 55.06 percentage points. Both have identical asymptotic complexity; individual judge measurements are not controlled benchmarks. Learner independently implemented original solution and submitted integer refinement after tutor suggestion.
