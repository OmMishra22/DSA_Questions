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

------------------------------------------------------
Q5. MAXIMUM NUMBER OF VOWELS IN A SUBSTRING OF GIVEN LENGTH (LeetCode 1456)

Link: https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/

Problem: Return the maximum number of vowels in any substring of exactly k characters of a lowercase English string.

Pattern: Fixed-size sliding window + conditional counting.

Brute force (conceptual, not submitted): Count vowels independently in every length-k substring. O((n-k+1)k) time, O(1) auxiliary space.

### Original learner implementation (Accepted)

```java
class Solution {
    public int maxVowels(String s, int k) {
        int maxCount = 0;
        int currentCount = 0;
        int left = 0;
        String vowels = "aeiou";
        for (int right = 0; right < s.length(); right++) {
            if (vowels.contains(String.valueOf(s.charAt(right)))) {
                currentCount++;
            }
            if (right - left + 1 > k) {
                if (vowels.contains(String.valueOf(s.charAt(left)))) {
                    currentCount--;
                }
                left++;
            }
            maxCount = Math.max(maxCount, currentCount);
        }
        return maxCount;
    }
}
```

Submission: Accepted 107/107; 30 ms (beats 7.53%); 46.34 MB (beats 11.58%); Dec 29, 2026 at 22:34.

### Refined implementation (Accepted)

```java
class Solution {
    public int maxVowels(String s, int k) {
        int maxCount = 0;
        int currentCount = 0;
        int left = 0;

        for (int right = 0; right < s.length(); right++) {
            if (isVowel(s.charAt(right))) {
                currentCount++;
            }

            if (right - left + 1 > k) {
                if (isVowel(s.charAt(left))) {
                    currentCount--;
                }
                left++;
            }

            if (right - left + 1 == k) {
                maxCount = Math.max(maxCount, currentCount);

                if (maxCount == k) {
                    return k;
                }
            }
        }

        return maxCount;
    }

    private boolean isVowel(char c) {
        return c == 'a' || c == 'e' || c == 'i'
            || c == 'o' || c == 'u';
    }
}
```

Submission: Accepted 107/107; 16 ms (beats 41.56%); 46.03 MB (beats 33.38%); Dec 30, 2026 at 22:28.

Invariant: After shrinking, currentCount equals the vowel count in s[left..right], whose length is at most k. Once a complete window is reached, each iteration maintains exactly k characters. The original also checks initial partial windows; this is safe because extending a partial window to k cannot reduce its vowel count. The refinement checks complete windows only, avoids explicit char-to-String conversion and exits when k vowels are found.

Dry run: s="abciiidef", k=3. Full windows abc,bci,cii,iii,iid,ide,def have vowel counts 1,1,2,3,2,2,1. Maximum 3; refined implementation returns at iii.

Edge cases: no vowels -> 0; all vowels -> k; k=1; k=n; single character. Both worst-case O(n) time and O(1) auxiliary space. Original always traverses n characters; refined best case O(k). Original may allocate temporary strings across iterations, but peak auxiliary space remains constant.

Observed comparison: 30 -> 16 ms (46.67% reduction, 1.875x speedup); 46.34 -> 46.03 MB. Individual judge results are not controlled benchmarks and the contribution of each refinement was not isolated. Original implemented by learner; refined implementation supplied by tutor and submitted by learner.

------------------------------------------------------
Q6. NUMBER OF SUB-ARRAYS OF SIZE K AND AVERAGE GREATER THAN OR EQUAL TO THRESHOLD (LeetCode 1343)

Link: https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/

Pattern: Fixed-size sliding window + counting valid windows.
Problem: Count contiguous length-k subarrays with average >= threshold.

Brute force (conceptual, not submitted): recompute each window sum; O((n-k+1)k) time, O(1) auxiliary space.

### Original learner implementation (Accepted)

```java
class Solution {
    public int numOfSubarrays(int[] arr, int k, int threshold) {
        int count = 0;
        int sum = 0;
        for (int i = 0; i < k; i++) {
            sum += arr[i];
        }
        if (sum / k >= threshold) {
            count++;
        }
        for (int i = k; i < arr.length; i++) {
            sum -= arr[i - k];
            sum += arr[i];
            if (sum / k >= threshold) {
                count++;
            }
        }
        return count;
    }
}
```

Accepted 69/69; runtime 3 ms (beats 94.88%); memory 71.57 MB (beats 9.55%); Dec 31, 2026 at 23:34.

Invariant: sum represents exactly k contiguous elements whenever the threshold is checked. Nonnegative sum and integer threshold make integer division comparison correct. Time O(n), auxiliary space O(1).

Dry run: [2,2,2,2,5,5,5,8], k=3, threshold=4; sums 6,6,9,12,15,18; count 3. Edge cases: k=1, k=n, equality, all valid, none valid.

### Refined implementation (tutor supplied, Accepted)

```java
class Solution {
    public int numOfSubarrays(int[] arr, int k, int threshold) {
        int count = 0;
        int sum = 0;
        int requiredSum = k * threshold;
        for (int i = 0; i < k; i++) {
            sum += arr[i];
        }
        if (sum >= requiredSum) {
            count++;
        }
        for (int i = k; i < arr.length; i++) {
            sum += arr[i] - arr[i - k];
            if (sum >= requiredSum) {
                count++;
            }
        }
        return count;
    }
}
```

Since k>0, compare sum >= k*threshold rather than divide every window. Maximum sum and requiredSum are at most 10^9 under constraints, safe in int. Same O(n) time and O(1) auxiliary space. Original independently implemented by learner.

Submission: Accepted 69/69; runtime 2 ms (beats 99.90%); memory 71.13 MB (beats 74.34%); Dec 31, 2026 at 23:37.

Comparison: original 3 ms / 71.57 MB; refined 2 ms / 71.13 MB. Reported runtime reduction 33.33%, memory reduction 0.44 MB. Individual judge measurements are not controlled benchmarks. Both implementations accepted; fixed-size sliding window exercise completed.

------------------------------------------------------
Q7. MINIMUM SIZE SUBARRAY SUM (LeetCode 209)

Link: https://leetcode.com/problems/minimum-size-subarray-sum/

Problem: Given positive integers nums and positive target, return the minimum length of a contiguous subarray with sum >= target, or 0 if none exists.

Pattern: Variable-size sliding window, shortest valid subarray.

Brute force (conceptual, not submitted): Enumerate starts and accumulate sums until reaching target; O(n^2) time, O(1) auxiliary space.
Prefix sum + binary search (conceptual, not implemented): Build increasing prefix sums and binary search for the earliest endpoint reaching prefix[start]+target for each start; O(n log n) time, O(n) auxiliary space. Revisit in binary search module.

### Learner implementation (Accepted)

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int left = 0;
        int sum = 0;
        int minLength = nums.length + 1;
        for (int right = 0; right < nums.length; right++) {
            sum += nums[right];
            while (sum >= target) {
                minLength = Math.min(minLength, right - left + 1);
                sum -= nums[left];
                left++;
            }
        }
        return minLength == nums.length + 1 ? 0 : minLength;
    }
}
```

Submission: Accepted 23/23; runtime 1 ms (beats 99.87%); memory 68.34 MB (beats 92.44%); Jan 2, 2027 at 00:21.

Invariant: sum represents current contiguous window. Expand right, then repeatedly record valid length before removing left while sum >= target. Positive elements ensure removing left reduces sum, and discarded starts cannot yield shorter future windows than those already recorded. Sentinel n+1 indicates no valid window. Both pointers advance at most n times, so O(n) time and O(1) auxiliary space despite nested loops.

Dry run: target=7, nums=[2,3,1,2,4,3]. Valid windows improve minimum from 4 ([2,3,1,2]) to 3 ([1,2,4]) to 2 ([4,3]). Edge cases: single element meeting or missing target, whole array required, no valid window, equality, multiple valid windows. Maximum sum <= 10^9 under constraints, safe in int. Negative elements invalidate this window strategy in general.

Learner independently implemented optimal approach after problem introduction. Alternative approaches not submitted; no acceptance claimed. Judge statistics are reported measurements, not controlled benchmarks.

------------------------------------------------------
Q8. LONGEST SUBSTRING WITHOUT REPEATING CHARACTERS (LeetCode 3)

Link: https://leetcode.com/problems/longest-substring-without-repeating-characters/

Problem: Return the length of the longest contiguous substring containing no repeated characters.
Pattern: Variable-size sliding window + HashMap of last occurrence indices.

### Learner implementation (Accepted)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int ans = 0;
        int left = 0;
        Map<Character, Integer> map = new HashMap<>();
        for (int right = 0; right < n; right++) {
            char c = s.charAt(right);
            if (map.containsKey(c)) {
                left = Math.max(map.get(c) + 1, left);
            }
            map.put(c, right);
            ans = Math.max(ans, right - left + 1);
        }        return ans;
    }
}
```

Submission: Accepted 1036/1036; runtime 41 ms (beats 77.59%); memory 47.04 MB (beats 91.15%); Jan 2, 2027 at 01:33. Java Map and HashMap imports needed outside LeetCode's supplied environment.

Invariant: s[left..right] has no duplicate characters after updating left. The map stores most recent indices, including characters outside the current window. Math.max prevents left moving backward. Dry run "abba": left values 0,0,2,2; maximum lengths 1,2,2,2. Without Math.max final left would incorrectly move to 1.

Expected O(n) time with hash operations; O(min(n, alphabet size)) auxiliary space. Edge cases: empty, single character, all identical, all unique, duplicates outside window, spaces and symbols.

Alternatives (conceptual, not submitted): brute force extending each start until duplicate, O(n^2) upper bound; No acceptance claimed for brute force. Learner independently implemented HashMap approach after problem introduction.


### HashSet sliding window (Accepted)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int ans = 0;
        int left = 0;
        Set<Character> set = new HashSet<>();
        for (int right = 0; right < n; right++) {
            while (set.contains(s.charAt(right))) {
                set.remove(s.charAt(left));
                left++;
            }
            set.add(s.charAt(right));
            ans = Math.max(ans, right - left + 1);
        }
        return ans;
    }
}
```

Submission: Accepted 1036/1036; runtime 67 ms (beats 45.87%); memory 47.27 MB (beats 73.97%); Jan 2, 2027 at 02:14. Set and HashSet imports needed outside LeetCode's supplied environment.

Invariant: set contains exactly the distinct characters of the current window. Before inserting the incoming character, repeatedly remove outgoing characters until it is absent. Then insert and update maximum length. Each index is added once and removed at most once, giving expected O(n) time and O(min(n, alphabet size)) auxiliary space.

Dry run abcabcbb: windows a, ab, abc, bca, cab, abc, cb, b; maximum 3. For abcdb, incoming b requires removing a and the previous b, demonstrating why while rather than if is necessary. Edge cases: empty string, single character, all identical, all unique, spaces and symbols.

Comparison: HashMap 41 ms / 47.04 MB; HashSet 67 ms / 47.27 MB. HashMap reported runtime 38.81% lower, about 1.63x observed speedup. Both accepted and asymptotically optimal in expected time. Individual judge timings are not controlled benchmarks. HashSet teaches reusable repeated shrinking; HashMap directly jumps using last occurrence. Index-array implementation and acceptance recorded below.


### Index array (Accepted)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int ans = 0;
        int left = 0;
        int[] index = new int[128]; // Assuming ASCII character set
        Arrays.fill(index, -1); // Initialize all indices to -1
        for (int right = 0; right < n; right++) {
            char c = s.charAt(right);
            if (index[c] != -1) {
                left = Math.max(index[c] + 1, left);
            }
            index[c] = right;
            ans = Math.max(ans, right - left + 1);
        }
        return ans;
    }
}
```

Submission: Accepted 1036/1036; 6 ms (beats 98.32%); 47.12 MB (beats 84.66%); Jan 2, 2027 at 17:05. Arrays import required outside LeetCode's supplied environment.

Direct indexing replaces hashing and boxing. Initialize to -1 to distinguish unseen characters from index 0. Same last-occurrence invariant as HashMap. Dry run abba: left 0,0,2,2; answer 2. O(n + alphabet size) time, O(alphabet size) auxiliary space; O(n) and O(1) for fixed ASCII. Array payload 512 bytes excluding object overhead. Assumes ASCII, not arbitrary Unicode.

Final comparison: HashSet 67 ms / 47.27 MB; HashMap 41 ms / 47.04 MB; index array 6 ms / 47.12 MB. All accepted 1036/1036. Array reported runtime 91.04% lower than HashSet and 85.37% lower than HashMap. Judge timings are not controlled benchmarks. All three approaches completed; brute force conceptual only.


------------------------------------------------------
Q9. FRUIT INTO BASKETS (LeetCode 904)

Link: https://leetcode.com/problems/fruit-into-baskets/

Problem: Find the longest contiguous subarray with at most two distinct fruit types.
Pattern: Variable-size sliding window + frequency counting.

### Learner implementation (Accepted)

```java
class Solution {
    public int totalFruit(int[] fruits) {
        int maxFruits = 0;
        int left = 0;
        Map<Integer, Integer> fruitCount = new HashMap<>();
        for (int right = 0; right < fruits.length; right++) {
            fruitCount.put(fruits[right], fruitCount.getOrDefault(fruits[right], 0) + 1);
            while (fruitCount.size() > 2) {
                fruitCount.put(fruits[left], fruitCount.get(fruits[left]) - 1);
                if (fruitCount.get(fruits[left]) == 0) {
                    fruitCount.remove(fruits[left]);
                }
                left++;
            }
            maxFruits = Math.max(maxFruits, right - left + 1);
        }        return maxFruits;
    }
}
```

Submission: Accepted 93/93; 58 ms (beats 19.21%); 69.99 MB (beats 50.14%); Jan 2, 2027 at 18:18. Map and HashMap imports needed outside LeetCode environment.

Invariant: map contains positive frequencies of exactly the fruit types in the current window. Shrink while more than two keys exist, deleting keys at zero frequency. Update maximum only after restoring validity. Each pointer advances at most n times. Expected O(n) time, O(1) auxiliary space because at most three keys coexist.

Dry run [1,2,3,2,2]: left values 0,0,1,1,1; maximum lengths 1,2,2,3,4. Edge cases: single element, identical fruits, alternating two types, all distinct, repeated outgoing type.

Brute force: extend each start until a third type appears, O(n^2) worst-case time, O(1) space with bounded type tracking; intentionally not implemented or submitted. Learner independently derived sliding-window logic and implemented frequency-map solution after guidance on frequency tracking. Further accepted alternatives recorded below.


### Frequency array (Accepted)

```java
class Solution {
    public int totalFruit(int[] fruits) {
        int maxFruits = 0;
        int left = 0;
        int[] fruitCount = new int[fruits.length];
        int distinctTypes = 0;
        for (int right = 0; right < fruits.length; right++) {
            if (fruitCount[fruits[right]] == 0) {
                distinctTypes++;
            }
            fruitCount[fruits[right]]++;
            while (distinctTypes > 2) {
                fruitCount[fruits[left]]--;
                if (fruitCount[fruits[left]] == 0) {
                    distinctTypes--;
                }
                left++;
            }
            maxFruits = Math.max(maxFruits, right - left + 1);
        }
        return maxFruits;
    }
}
```

Submission: Accepted 93/93; 7 ms (beats 97.74%); 61.73 MB (beats 97.94%); Jan 2, 2027 at 18:28.

Uses constraint 0 <= fruits[i] < fruits.length. Frequency transitions 0 to 1 and 1 to 0 update distinctTypes. Shrink until at most two types remain. O(n) time including array initialization, O(n) auxiliary space. Dry run [1,2,3,2,2]: distinct types after shrinking 1,2,2,2,2; left 0,0,1,1,1; answer 4. Same edge cases as map approach.

Compared with HashMap 58 ms / 69.99 MB, reported runtime is 87.93% lower (8.29x speedup), reported memory 8.26 MB lower. Judge measurements are not controlled benchmarks; array uses more asymptotic auxiliary space despite lower observed process memory. Two-type tracking implementation recorded below.


### Two fruit-type tracking (Accepted)

```java
class Solution {
    public int totalFruit(int[] fruits) {
        int lastFruit = -1;
        int secondLastFruit = -1;
        int lastFruitCount = 0;
        int currentCount = 0;
        int maxFruits = 0;
        for (int fruit : fruits) {
            if (fruit == lastFruit || fruit == secondLastFruit) {
                currentCount++;
            } else {
                currentCount = lastFruitCount + 1;
            }

            if (fruit == lastFruit) {
                lastFruitCount++;
            } else {
                lastFruitCount = 1;
                secondLastFruit = lastFruit;
                lastFruit = fruit;
            }

            maxFruits = Math.max(maxFruits, currentCount);
        }
        return maxFruits;
    }
}
```

Submission: Accepted 93/93; 6 ms (beats 99.43%); 73.21 MB (beats 5.58%); Jan 2, 2027 at 18:56.

Track the two most recent distinct fruit types, trailing consecutive run length, and longest valid suffix length. A third type resets the suffix length to the previous trailing run plus one. Update suffix length before updating trailing run and types. Sentinel -1 is safe for nonnegative fruit values. O(n) deterministic time, O(1) auxiliary space. Dry run [1,2,1,2,2,2,3,3,2]: current lengths 1,2,3,4,5,6,4,5,6; answer 6. Edge cases: single fruit, all same, alternating types, all distinct, third type after a long trailing run.

Final comparison: HashMap 58 ms / 69.99 MB; frequency array 7 ms / 61.73 MB; two-type tracking 6 ms / 73.21 MB. All accepted 93/93. Reported runtime reduction versus HashMap 89.66%, observed speedup 9.67x. Individual judge measurements are not controlled benchmarks; higher reported memory does not invalidate O(1) auxiliary space. HashMap generalizes to at most K distinct types; specialized tracking is for at most two. All three implementations complete; brute force conceptual only.
