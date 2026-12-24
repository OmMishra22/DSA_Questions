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
