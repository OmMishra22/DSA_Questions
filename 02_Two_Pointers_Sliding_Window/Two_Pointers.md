1.  MINIMUM COMMON VALUE
---------------------------------------------------------------------------
Q1. Given two integer arrays nums1 and nums2, sorted in non-decreasing order, return the minimum integer common to both arrays. If there is no common integer amongst nums1 and nums2, return -1.
Note that an integer is said to be common to nums1 and nums2 if both arrays have at least one occurrence of that integer.

Sol.  class Solution {
    public int getCommon(int[] nums1, int[] nums2) {
        int i = 0;
        int j = 0;

        while(i< nums1.length && j<nums2.length){
            if(nums1[i]==nums2[j]){
                return nums1[i];
            }
            if(nums1[i]<nums2[j]){
                i++;
            }
            else{
                j++;
            }
        }
        return -1;
    }
}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Q2. CONTAINER WITH MOST WATER (LeetCode 11)

Problem: Given an integer array height where height[i] represents the height of a vertical line at index i, choose two lines that form a container with the x-axis and return the maximum amount of water the container can hold.

Link: https://leetcode.com/problems/container-with-most-water/

Pattern: Two Pointers

Sol.

class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int maxArea = 0;

        while (left < right) {
            int currArea = (right - left) * Math.min(height[left], height[right]);
            maxArea = Math.max(currArea, maxArea);

            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        return maxArea;
    }
}

How it works:
1. Start with the widest possible container by placing left at index 0 and right at the last index.
2. The container width is right - left.
3. The water height is limited by the shorter line, so area = width * min(height[left], height[right]).
4. Update maxArea with the larger of the current area and the best area found so far.
5. Move the pointer at the shorter line inward. Moving the taller line cannot improve the limiting height, and it would reduce the width. Moving the shorter line is the only move that may find a taller limiting boundary.
6. Continue until the pointers meet.

Time Complexity: O(n), because each iteration moves one pointer inward and each pointer moves at most n times.
Space Complexity: O(1), because only a fixed number of variables are used.

Submission: Accepted — 65/65 test cases passed; runtime 5 ms (beats 84.96%); memory 77.00 MB (beats 26.97%); submitted Dec 24, 2026.


Q3. 3SUM (LeetCode 15)

Problem: Given an integer array nums, return all unique triplets [nums[i], nums[j], nums[k]] such that i, j, and k are distinct and nums[i] + nums[j] + nums[k] == 0. The result must not contain duplicate triplets.

Link: https://leetcode.com/problems/3sum/

Pattern: Sorting + Two Pointers

Sol.

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        if (nums == null || nums.length < 3) {
            return new ArrayList<>();
        }
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < nums.length - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue; // Skip duplicates
            }
            int left = i + 1;
            int right = nums.length - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum == 0) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++; // Skip duplicates
                    }
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--; // Skip duplicates
                    }
                    left++;
                    right--;
                } else if (sum < 0) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        return result;
    }
}

How it works:
1. Sort the array so pointer movement can be guided by the sign of the sum.
2. Fix nums[i] as the first value of the triplet. The outer loop starts at i = 0, so the first sorted element is considered normally.
3. Set left = i + 1 and right = nums.length - 1. This reduces the remaining search to a Two Sum problem: find nums[left] + nums[right] == -nums[i].
4. If the sum is less than zero, move left rightward to try a larger value. If the sum is greater than zero, move right leftward to try a smaller value.
5. If the sum is zero, store the triplet, skip repeated left and right values, then move both pointers inward to continue searching.
6. Skip repeated fixed values with nums[i] == nums[i - 1] so the same value is not processed as the first triplet element more than once.

Time Complexity: O(n^2) overall. Sorting takes O(n log n), and the outer loop runs O(n) times with a linear two-pointer scan for each fixed index.
Space Complexity: O(1) auxiliary space excluding the output and the sorting implementation's internal stack/workspace. The returned list requires space proportional to the number of unique triplets.

Submission: Accepted — 316/316 test cases passed; runtime 33 ms (beats 73.07%); memory 58.57 MB (beats 69.55%); submitted Dec 25, 2026.


Q4. 3SUM CLOSEST (LeetCode 16)

Problem: Given an integer array nums of length n and an integer target, choose three integers from nums such that their sum is closest to target. Return the sum of the three integers. You may assume that each input has exactly one solution.

Link: https://leetcode.com/problems/3sum-closest/

Pattern: Brute Force → Sorting + Two Pointers

### Approach 1: Brute Force (Three Nested Loops)

Idea:
1. Enumerate every possible triplet using three nested loops.
2. Ensure the indices are distinct by starting j at i + 1 and k at j + 1.
3. Calculate the sum of each triplet.
4. Compare its absolute distance from target with the distance of the best sum found so far.
5. Update closestSum whenever the current triplet is closer.

Java implementation:

class Solution {
    public int threeSumClosest(int[] nums, int target) {
        int closestSum = nums[0] + nums[1] + nums[2];
        int n = nums.length;

        for (int i = 0; i < n - 2; i++) {
            for (int j = i + 1; j < n - 1; j++) {
                for (int k = j + 1; k < n; k++) {
                    int currentSum = nums[i] + nums[j] + nums[k];

                    if (Math.abs(currentSum - target) <
                        Math.abs(closestSum - target)) {
                        closestSum = currentSum;
                    }
                }
            }
        }
        return closestSum;
    }
}

Complexity:
- Time: O(n^3), because all possible triplets are examined.
- Auxiliary space: O(1), because only a fixed number of variables are used.

Submission: Accepted — 110/110 test cases passed; runtime 688 ms (beats 5.00%); memory 44.50 MB (beats 94.25%); submitted Dec 25, 2026.

### Approach 2: Sorting + Two Pointers (Optimal)

Sol.

class Solution {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int ans = nums[0] + nums[1] + nums[nums.length - 1];
        for (int i = 0; i < nums.length - 2; i++) {
            int left = i + 1;
            int right = nums.length - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (sum == target) {
                    return target;
                }
                if (Math.abs(sum - target) < Math.abs(ans - target)) {
                    ans = sum;
                }
                if (sum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        return ans;
    }
}

How it works:
1. Sort the array.
2. Initialise ans to the sum of a valid triplet.
3. Fix nums[i] and use left = i + 1 and right = nums.length - 1 to search the remaining pair.
4. Calculate the current triplet sum. If it equals target, return immediately because no sum can be closer.
5. If the current sum is closer to target than ans, update ans.
6. If sum is less than target, increment left to seek a larger sum. Otherwise decrement right to seek a smaller sum.
7. Return the closest sum found after all pointer searches.

Unlike 3Sum, duplicate-skipping is not required because the task asks for the closest sum, not a list of unique triplets. Only one pointer should move in each non-equal iteration.

Time Complexity: O(n^2) overall: O(n log n) for sorting and O(n) two-pointer scanning for each of O(n) fixed indices.
Space Complexity: O(1) auxiliary space excluding the sorting implementation's internal workspace.

Submission: Accepted — 110/110 test cases passed; runtime 17 ms (beats 86.85%); memory 44.88 MB (beats 77.34%); submitted Dec 25, 2026.

Q5. 4SUM (LeetCode 18)

Problem: Given an integer array nums and an integer target, return all unique quadruplets [nums[i], nums[j], nums[k], nums[l]] such that the sum of the four values equals target. The four indices must be distinct.

Link: https://leetcode.com/problems/4sum/

Pattern: Sorting + Nested Loops + Duplicate Skipping (Brute Force)

### Approach 1: Brute Force — Four Nested Loops

Idea:
1. Sort the array.
2. Use four nested loops with i < j < k < l to enumerate each possible quadruplet of distinct indices.
3. Skip repeated values at each loop level to avoid generating duplicate quadruplets.
4. Calculate the sum using long to avoid integer overflow.
5. Add the quadruplet when its sum equals target.
6. Since the array is sorted, break the innermost loop when the sum exceeds target: increasing l can only make the sum larger.

Java implementation:

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        Arrays.sort(nums);

        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue;

            for (int j = i + 1; j < n - 2; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1]) continue;

                for (int k = j + 1; k < n - 1; k++) {
                    if (k > j + 1 && nums[k] == nums[k - 1]) continue;

                    for (int l = k + 1; l < n; l++) {
                        if (l > k + 1 && nums[l] == nums[l - 1]) continue;

                        long sum = (long) nums[i] + nums[j] + nums[k] + nums[l];

                        if (sum == target) {
                            result.add(Arrays.asList(nums[i], nums[j], nums[k], nums[l]));
                        } else if (sum > target) {
                            break;
                        }
                    }
                }
            }
        }
        return result;
    }
}

How it works:
- The increasing loop indices guarantee four distinct positions.
- Sorting makes equal values adjacent, allowing duplicate values to be skipped at each loop level.
- The cast to long is applied before addition, so the full sum is evaluated using 64-bit arithmetic.
- The innermost break is safe because, with i, j and k fixed, later l values cannot decrease the sum.

Complexity:
- Time: O(n^4) in the worst case. Sorting costs O(n log n), but the four nested loops dominate.
- Auxiliary space: O(1) excluding sorting workspace; output space is proportional to the number of unique quadruplets.

Submission: Accepted — 295/295 test cases passed; runtime 176 ms (beats 5.02%); memory 45.06 MB (beats 85.69%); submitted Dec 26, 2026.



### Approach 2: Two Fixed Elements + Two Pointers (Optimized)

Idea:
1. Sort the array.
2. Fix the first two values using the i and j loops, skipping duplicate values at each level.
3. Set left = j + 1 and right = n - 1 to search for the remaining pair.
4. Calculate the four-element sum using long to avoid integer overflow.
5. If the sum equals target, add the quadruplet, skip duplicate left and right values, and move both pointers inward.
6. If the sum is smaller than target, increment left. If it is greater, decrement right.

Java implementation:

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        Arrays.sort(nums);

        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue;

            for (int j = i + 1; j < n - 2; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1]) continue;

                int left = j + 1;
                int right = n - 1;

                while (left < right) {
                    long sum = (long) nums[i] + nums[j] + nums[left] + nums[right];

                    if (sum == target) {
                        result.add(Arrays.asList(nums[i], nums[j], nums[left], nums[right]));

                        while (left < right && nums[left] == nums[left + 1]) left++;
                        while (left < right && nums[right] == nums[right - 1]) right--;

                        left++;
                        right--;
                    } else if (sum < target) {
                        left++;
                    } else {
                        right--;
                    }
                }
            }
        }
        return result;
    }
}

Complexity:
- Time: O(n^3) overall: O(n log n) sorting plus O(n^2) fixed-element pairs, each with an O(n) two-pointer scan.
- Auxiliary space: O(1) excluding sorting workspace; output space depends on the number of unique quadruplets.

Submission: Accepted — 295/295 test cases passed; runtime 21 ms (beats 41.16%); memory 45.42 MB (beats 31.00%); submitted Dec 26, 2026.

Q6. TWO SUM II — INPUT ARRAY IS SORTED (LeetCode 167)

Problem: Given a 1-indexed array of integers numbers sorted in non-decreasing order and a target, return the two indices whose values sum to target. Exactly one solution exists, and the same element cannot be used twice.

Link: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/

Pattern: Two Pointers on a Sorted Array

Java implementation:

class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            int sum = numbers[left] + numbers[right];

            if (sum == target) {
                return new int[]{left + 1, right + 1};
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
        return new int[]{-1, -1};
    }
}

How it works:
1. Initialize pointers at the two ends of the sorted array.
2. If the current sum is smaller than target, move left rightward to increase the sum.
3. If the current sum is greater than target, move right leftward to decrease the sum.
4. When the sum equals target, return both positions converted to 1-based indexing.

Time Complexity: O(n), because each iteration moves one pointer inward.
Auxiliary Space: O(1), because only two pointers and a sum variable are used.

Submission: Accepted — 26/26 test cases passed; runtime 2 ms (beats 98.91%); memory 48.16 MB (beats 13.77%); submitted Dec 26, 2026.

Q7. VALID PALINDROME (LeetCode 125)

Problem: Given a string s, determine whether it is a palindrome after converting uppercase letters to lowercase and removing all non-alphanumeric characters.

Link: https://leetcode.com/problems/valid-palindrome/

Pattern: Two Pointers — Opposite Directions with Character Filtering

Java implementation:

class Solution {
    public boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;

        while (left < right) {
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
                left++;
            }
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
                right--;
            }

            if (Character.toLowerCase(s.charAt(left)) !=
                Character.toLowerCase(s.charAt(right))) {
                return false;
            }

            left++;
            right--;
        }
        return true;
    }
}

How it works:
1. Start one pointer at each end of the string.
2. Move left and right past any non-alphanumeric characters.
3. Compare the remaining characters without case sensitivity.
4. If a pair differs, return false; otherwise move both pointers inward.
5. If the pointers meet or cross without a mismatch, the string is a palindrome.

Time Complexity: O(n), because each character is visited at most a constant number of times.
Auxiliary Space: O(1), because the comparison is performed in place without building a normalized string.

Submission: Accepted — 491/491 test cases passed; runtime 2 ms (beats 99.70%); memory 44.55 MB (beats 36.41%); submitted Aug 27, 2026.

Q8. REMOVE DUPLICATES FROM SORTED ARRAY (LeetCode 26)

Problem: Given an integer array nums sorted in non-decreasing order, remove duplicates in place so each unique element appears only once. Return k, the number of unique elements; the first k positions must contain the unique values in their original sorted order.

Link: https://leetcode.com/problems/remove-duplicates-from-sorted-array/

Pattern: Two Pointers — Slow and Fast Pointers

Java implementation:

class Solution {
    public int removeDuplicates(int[] nums) {
        int n = nums.length;
        int i = 1;

        for (int j = 1; j < n; j++) {
            if (nums[j] != nums[j - 1]) {
                nums[i] = nums[j];
                i++;
            }
        }
        return i;
    }
}

How it works:
1. The first element is already unique, so i starts at 1 and represents the next write position.
2. j scans the array from index 1.
3. Because the array is sorted, a value is new exactly when nums[j] differs from nums[j - 1].
4. Write each new value at nums[i], then increment i.
5. Return i, which is the number of unique elements. Only the first i positions are relevant.

Time Complexity: O(n), because the array is traversed once.
Auxiliary Space: O(1), because the updates happen in the input array.

Submission: Accepted — 362/362 test cases passed; runtime 1 ms (beats 99.70%); memory 46.08 MB (beats 75.95%); submitted Dec 26, 2026.

Q9. REMOVE DUPLICATES FROM SORTED ARRAY II (LeetCode 80)

Problem: Given an integer array nums sorted in non-decreasing order, remove duplicates in place so each distinct value appears at most twice. Return k, the number of retained elements; the first k positions must contain the valid values in sorted order.

Link: https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/

Pattern: Two Pointers — Slow and Fast Pointers

Java implementation:

class Solution {
    public int removeDuplicates(int[] nums) {
        int n = nums.length;
        if (n == 0) {
            return 0;
        }

        int i = 1;
        for (int j = 1; j < n; j++) {
            if (i < 2 || nums[j] != nums[i - 2]) {
                nums[i] = nums[j];
                i++;
            }
        }
        return i;
    }
}

How it works:
1. i is the next write position; j scans the input.
2. The first two values are allowed, so while i < 2, each scanned value can be retained.
3. Once at least two values have been written, compare nums[j] with nums[i - 2].
4. If they are equal, writing nums[j] would create a third consecutive occurrence, so skip it.
5. Otherwise write nums[j] at nums[i] and increment i.
6. Return i as the valid prefix length.

Time Complexity: O(n), because the array is scanned once.
Auxiliary Space: O(1), because the algorithm modifies the input array in place.

Submission: Accepted — 170/170 test cases passed; runtime 1 ms (beats 69.84%); memory 47.90 MB (beats 91.59%); submitted Dec 26, 2026.


Q10. MOVE ZEROES (LeetCode 283)

Problem: Given an integer array nums, move all 0's to the end of it while maintaining the relative order of the non-zero elements. Perform the operation in place.

Link: https://leetcode.com/problems/move-zeroes/

Pattern: Two Pointers — Stable In-Place Array Compaction

### Approach 1: Overwrite Non-Zero Elements, Then Fill Zeroes

Idea:
1. Use count as the next position where a non-zero value should be written.
2. Traverse the array and copy each non-zero value to nums[count], then increment count.
3. After all non-zero values have been copied to the front, fill the remaining positions with zeroes.
4. The scan preserves the original order of non-zero elements.

Java implementation:

class Solution {
    public void moveZeroes(int[] nums) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                nums[count++] = nums[i];
            }
        }
        while (count < nums.length) {
            nums[count++] = 0;
        }
    }
}

Complexity:
- Time: O(n). The first pass scans n elements and the fill loop writes at most n elements. Together, the number of operations is linear.
- Auxiliary space: O(1). The array is modified in place using a fixed number of variables.

Submission: Accepted — 75/75 test cases passed; runtime 2 ms (beats 97.80%); memory 47.23 MB (beats 55.57%); submitted Dec 26, 2026.

### Approach 2: Single-Pass Swapping

Idea:
1. Maintain count as the number of zeroes encountered so far.
2. For each non-zero value at index i, its correct position among the processed elements is i - count.
3. Swap nums[i] with nums[i - count]. The destination is a zero whenever count is greater than zero.
4. Increment count whenever a zero is encountered.
5. This preserves the relative order of non-zero values and moves zeroes to the end.

Java implementation:

class Solution {
    public void moveZeroes(int[] nums) {
        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                int x = nums[i];
                nums[i] = nums[i - count];
                nums[i - count] = x;
            } else {
                count++;
            }
        }
    }
}

Complexity:
- Time: O(n). Each array element is visited once, and each iteration performs constant work.
- Auxiliary space: O(1). Swapping is performed in place with one temporary variable.

Submission: Accepted — 75/75 test cases passed; runtime 3 ms (beats 35.25%); memory 47.18 MB (beats 72.81%); submitted Dec 26, 2026.

Comparison:
- Both approaches have O(n) time complexity and O(1) auxiliary space.
- Approach 1 performs a pass to compact non-zero values and a fill pass for the remaining zeroes. It uses assignments and is straightforward to reason about.
- Approach 2 uses one traversal and swaps each non-zero value into its destination. When no zero has been encountered yet, it also performs self-swaps; these are unnecessary operations but do not affect correctness.
- The measured 2 ms versus 3 ms runtime is a single LeetCode observation, not proof that Approach 1 is universally faster. Small runtime differences can vary due to JVM warm-up, machine load, and judge measurement noise. Both are asymptotically optimal.
- Approach 1 is a clean default because its compaction-and-fill logic is simple. Approach 2 is a valid one-pass alternative and demonstrates the zero-count destination invariant.


Q11. SORT ARRAY BY PARITY (LeetCode 905)

Problem: Given a non-negative integer array nums, return an arrangement with all even integers before all odd integers. Relative order is not required.

Link: https://leetcode.com/problems/sort-array-by-parity/

Pattern: Two Pointers — Partitioning

### Approach 1: Extra Array + Opposite-End Write Pointers

Java implementation:

class Solution {
    public int[] sortArrayByParity(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int left = 0, right = n - 1;
        for (int i = 0; i < n; i++) {
            if (nums[i] % 2 == 0) {
                result[left++] = nums[i];
            } else {
                result[right--] = nums[i];
            }
        }
        return result;
    }
}

Scan the input once, writing even elements from the beginning and odd elements from the end of the result array. The two write regions cannot overlap before all n elements are placed.

Time: O(n). Additional array space: O(n); working variables excluding the returned array: O(1).

Submission: Accepted — 286/286 test cases passed; runtime 1 ms (beats 99.78%); memory 46.00 MB (beats 89.20%); submitted Dec 27, 2026 at 14:59.

### Approach 2: In-Place Two Pointers (Optimal)

Java implementation:

class Solution {
    public int[] sortArrayByParity(int[] nums) {
        int n = nums.length;
        int left = 0, right = n - 1;
        while (left < right) {
            if (nums[left] % 2 > nums[right] % 2) {
                int temp = nums[left];
                nums[left] = nums[right];
                nums[right] = temp;
            }
            if (nums[left] % 2 == 0) left++;
            if (nums[right] % 2 == 1) right--;
        }
        return nums;
    }
}

For non-negative integers, even values have remainder 0 and odd values have remainder 1. The comparison is true only for an odd left value and even right value. Swap those values, then advance each pointer independently if its value is correctly positioned. At least one pointer moves every iteration. The processed prefix is even and the processed suffix is odd.

Time: O(n). Auxiliary space: O(1). In-place: yes.

Submission: Accepted — 286/286 test cases passed; runtime 1 ms (beats 99.78%); memory 46.54 MB (beats 13.38%); submitted Dec 27, 2026 at 15:02.

Dry run: [3,1,2,4,5,6] -> [6,1,2,4,5,3] -> [6,4,2,1,5,3] for the in-place approach; the extra-array approach returns [2,4,6,5,1,3]. Both are valid.

Edge cases: single element, all even, all odd, zero, alternating parity, already partitioned, and reverse partitioned.

Comparison: Both are linear-time solutions. The in-place approach avoids allocating a new array and is preferable when minimizing additional storage. The reported memory difference is not a controlled benchmark and does not contradict the theoretical space complexities. The remainder comparison relies on the non-negative input constraint; for arbitrary signed integers use != 0 to detect odd values.


Q12. SQUARES OF A SORTED ARRAY (LeetCode 977)

Problem: Given an integer array sorted in non-decreasing order, return the squares of its elements in non-decreasing order.

Link: https://leetcode.com/problems/squares-of-a-sorted-array/

Pattern: Binary Search + Merge; Opposite-Direction Two Pointers

### Approach 1: Binary Search + Outward Two Pointers

Java implementation:

class Solution {
    public int[] sortedSquares(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int low = 0, high = n;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] < 0) {
                low = mid + 1;
            } else {
                high = mid;
            }
        }
        int left = low - 1;
        int right = low;
        int k = 0;
        while (left >= 0 && right < n) {
            if (Math.abs(nums[left]) <= Math.abs(nums[right])) {
                result[k++] = nums[left] * nums[left];
                left--;
            } else {
                result[k++] = nums[right] * nums[right];
                right++;
            }
        }
        while (left >= 0) {
            result[k++] = nums[left] * nums[left];
            left--;
        }
        while (right < n) {
            result[k++] = nums[right] * nums[right];
            right++;
        }
        return result;
    }
}

Find the first non-negative index (or n if all negative) using lower-bound binary search. Traverse negative values backwards and non-negative values forwards; both sequences have non-decreasing absolute values. Merge by selecting the smaller absolute value, then consume the remaining sequence.

Time: O(log n + n) = O(n). Auxiliary space: O(1), excluding O(n) output.

Submission: Accepted — 137/137 test cases passed; runtime 1 ms (beats 100.00%); memory 46.61 MB (beats 72.48%); submitted Dec 27, 2026 at 15:24.

### Approach 2: Inward Two Pointers (Preferred)

Java implementation:

class Solution {
    public int[] sortedSquares(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int left = 0, right = n - 1;
        for (int i = n - 1; i >= 0; i--) {
            int square;
            if (Math.abs(nums[left]) > Math.abs(nums[right])) {
                square = nums[left];
                left++;
            } else {
                square = nums[right];
                right--;
            }
            result[i] = square * square;
        }
        return result;
    }
}

The largest absolute value in the remaining sorted interval must be at an endpoint. Select that endpoint, square its value, write from the end of the output, and move the selected pointer inward. Exactly n iterations ensure the final element is processed.

Time: O(n). Auxiliary space: O(1), excluding O(n) output.

Submission: Accepted — 137/137 test cases passed; runtime 1 ms (beats 100.00%); memory 46.53 MB (beats 83.11%); submitted Dec 27, 2026 at 15:16.

Dry run: [-4,-1,0,3,10] -> select 10, -4, 3, -1, 0 in descending absolute-value order -> write backwards -> [0,1,9,16,100].

Edge cases: all negative, all non-negative, multiple zeroes, equal absolute values, single element, one merge side exhausted early. Squaring is safe for the problem's absolute-value limit of 10,000.

Comparison: Both are asymptotically optimal. The inward approach eliminates binary search and separate remainder loops. Both measured 1 ms; the 0.08 MB memory difference is not evidence of a theoretical space advantage. The learner independently proposed the binary-search merge idea; the inward approach was implemented after a hint, and the binary-search implementation was supplied by the tutor and then submitted by the learner.


Q13. SORT COLORS (LeetCode 75)

Problem: Sort an array containing only 0, 1 and 2 in place without built-in sorting.

Link: https://leetcode.com/problems/sort-colors/

Pattern: Three Pointers — Dutch National Flag Algorithm

### Initial attempt (Wrong Answer)

class Solution {
    public void sortColors(int[] nums) {
        int left = 0;
        int right = nums.length - 1;
        while (left < right) {
            if (nums[left] == 0) {
                left++;
            }
            else if (nums[right] == 2) {
                right--;
            }
            else if(nums[left] > nums[right]) {
                int temp = nums[left];
                nums[left] = nums[right];
                nums[right] = temp;
            }
            else {
                left++;
                right--;
            }
        }
    }
}

Counterexample: [1,0,1] remains unchanged because the equal endpoints cause both pointers to advance without processing the middle zero. Relative endpoint order does not establish correct global placement.

### Counting approach (conceptual, not submitted)

Count occurrences of 0, 1 and 2, then overwrite the array in that order. Time O(n), auxiliary space O(1), two passes.

### Dutch National Flag (Accepted)

class Solution {
    public void sortColors(int[] nums) {
        int low = 0;
        int mid = 0;
        int high = nums.length - 1;

        while (mid <= high) {
            if (nums[mid] == 0) {
                int temp = nums[low];
                nums[low] = nums[mid];
                nums[mid] = temp;
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                int temp = nums[mid];
                nums[mid] = nums[high];
                nums[high] = temp;
                high--;
            }
        }
    }
}

Invariant: [0,low) contains zeroes; [low,mid) contains ones; [mid,high] is unprocessed; (high,n) contains twos. When swapping a two with high, do not increment mid because the incoming element is unprocessed. Every iteration reduces the unknown region by one.

Dry run: [2,0,2,1,1,0] -> [0,0,2,1,1,2] -> [0,0,1,1,2,2], with pointer-only iterations between swaps.

Edge cases: single element, all identical, missing any category, [1,0,1], reverse order, already sorted.

Time: O(n). Auxiliary space: O(1). In-place, single pass, not stable in general.

Submission: Accepted — 90/90 test cases passed; runtime 0 ms (beats 100.00%); memory 42.80 MB (beats 71.01%); submitted Dec 27, 2026 at 15:54. The reported zero milliseconds reflects timing resolution, not zero work.

Learning note: The initial two-pointer approach was independently proposed but failed. The learner implemented the correct three-pointer solution after a hint about the partition invariant and rechecking the element swapped from high.


Q14. TRAPPING RAIN WATER (LeetCode 42)

Link: https://leetcode.com/problems/trapping-rain-water/

Problem: Given nonnegative bar heights of unit width, calculate total trapped rainwater.

Pattern: Two pointers, running maximums.

Water at i = min(maximum from 0 through i, maximum from i through n-1) - height[i].

### Brute force (conceptually understood; intentionally skipped, not submitted)
For each index scan both sides for maximums, then accumulate water. O(n^2) time, O(1) auxiliary space.

### Prefix/suffix maximums (Accepted)
Precompute inclusive left and right maximum arrays, then accumulate using the same formula.

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int[] leftMax = new int[n];
        int[] rightMax = new int[n];
        int water = 0;

        // Step 1: Construct prefix maximum array
        leftMax[0] = height[0];

        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(leftMax[i - 1], height[i]);
        }

        // Step 2: Construct suffix maximum array
        rightMax[n - 1] = height[n - 1];

        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(rightMax[i + 1], height[i]);
        }

        // Step 3: Calculate total trapped water
        for (int i = 0; i < n; i++) {
            water += Math.min(leftMax[i], rightMax[i]) - height[i];
        }

        return water;
    }
}
```

Dry run: [4,2,0,3,2,5] gives leftMax=[4,4,4,4,4,5], rightMax=[5,5,5,5,5,5], water contributions [0,2,4,1,2,0], total 9.

Time O(n), auxiliary space O(n). Three loops execute 3n-2 iterations for n>=1; two int arrays require 8n bytes of element storage excluding headers. The nonempty constraint makes initialization safe.

Submission: Accepted, 326/326; runtime 2 ms (beats 10.67%); memory 48.24 MB (beats 13.68%); Dec 28, 2026 at 22:27. Tutor supplied implementation after explaining prefix/suffix maximums; learner submitted it.

Comparison: two pointers reported 1 ms and 47.13 MB, versus 2 ms and 48.24 MB for prefix/suffix. Both O(n) time, but two pointers uses O(1) auxiliary space and n-1 iterations. Individual judge measurements are not controlled benchmarks.

### Optimal two pointers (Accepted)

```java
class Solution {
    public int trap(int[] height) {
        if (height == null || height.length == 0) {
            return 0;
        }
        int left = 0;
        int right = height.length - 1;
        int leftMax = 0;
        int rightMax = 0;
        int water = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                if (height[left] >= leftMax) {
                    leftMax = height[left];
                } else {
                    water += leftMax - height[left];
                }
                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }
                right--;
            }
        }
        return water;
    }
}
```

Process the shorter current boundary. For any previously processed left maximum, a right boundary at least that high was witnessed when that maximum was processed. Symmetrically, a processed right maximum has a witnessed left boundary at least that high. Thus when processing the left side, its inclusive running maximum determines water; likewise for the right side. A new maximum traps zero water at its own position. The final meeting position is a global maximum and traps no water. Each iteration moves one pointer, so time O(n), auxiliary space O(1).

Dry run [4,2,0,3,2,5]: process left heights 4,2,0,3,2; leftMax remains 4; contributions 0,2,4,1,2; total 9.

Edge cases: single bar, two bars, monotonic heights, equal heights, zeroes, multiple valleys. Examples [5,0,5] -> 5; [3,0,0,3] -> 6; [1,2,3,4] -> 0.

Submission: Accepted, 326/326; runtime 1 ms (beats 99.81%); memory 47.13 MB (beats 64.32%); Dec 27, 2026 at 16:56.

Learning note: Learner initially suggested immediate neighbors, then recognized maximums on both sides after explanation and submitted the optimal two-pointer implementation. Brute force intentionally skipped at learner's request after self-reported conceptual understanding; no submission or TLE verdict claimed. Prefix/suffix maximums subsequently accepted on Dec 28, 2026. Q14 completed with two accepted approaches.

