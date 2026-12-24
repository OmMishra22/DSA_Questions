1.  RUNNING SUM OF 1D ARRAY
2.  FIND THE HIGHEST ALTITUDE
3.  FIND THE MIDDLE ELEMENT OF AN ARRAY
4.  CORPORATE FLIGHT BOOKING
5.  CAR POOLING
6.  PRODUCT OF ARRAY EXCEPT SELF
7.  NUMBER OF WAYS TO SPLIT ARRAY
8.  CONTIGUOUS ARRAY
9.  NUMBER OF SUBARRAY WITH ODD SUM
-------------------------------------------

Q1. Given an array nums. We define a running sum of an array as runningSum[i] = sum(nums[0]…nums[i]).
Return the running sum of nums.

Sol. 
class Solution {
    public int[] runningSum(int[] nums) {
        int n = nums.length ;
        int[] newArr = new int[n];
        
        int ans = 0 ;

        for(int i = 0 ; i < n ; i++){
            ans = ans + nums[i];
            newArr[i] = ans ;
        }
        return newArr;
    }
}
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q2. There is a biker going on a road trip. The road trip consists of n + 1 points at different altitudes. The biker starts his trip on point 0 with altitude equal 0.
You are given an integer array gain of length n where gain[i] is the net gain in altitude between points i​​​​​​ and i + 1 for all (0 <= i < n). Return the highest altitude of a point.

Sol. 
class Solution {
    public int largestAltitude(int[] gain) {
        int n = gain.length;
        int[] alt = new int[n+1];
        int max = 0 ;
        alt[0] = 0;

        for(int i = 0 ; i < n ; i++){
            alt[i+1] = alt[i] + gain[i];
            if(alt[i+1] > max){
                max = alt[i+1];
            }
        }
        return max;
    }
}

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q3. Given a 0-indexed integer array nums, find the leftmost middleIndex (i.e., the smallest amongst all the possible ones).
A middleIndex is an index where nums[0] + nums[1] + ... + nums[middleIndex-1] == nums[middleIndex+1] + nums[middleIndex+2] + ... + nums[nums.length-1].
If middleIndex == 0, the left side sum is considered to be 0. Similarly, if middleIndex == nums.length - 1, the right side sum is considered to be 0.
Return the leftmost middleIndex that satisfies the condition, or -1 if there is no such index.

Sol. 

class Solution {
    public int findMiddleIndex(int[] nums) {
        int ans = 0;
        int n = nums.length;
        int[] prefixSum = new int[n+1];
        int[] suffixSum = new int[n+1];
        prefixSum[0] = 0;
        suffixSum[n] = 0;
        for(int i = 0 ; i < n ; i++){
            prefixSum[i+1] = prefixSum[i] + nums[i]; 
            suffixSum[n-i-1] = suffixSum[n-i] + nums[n-i-1];
        }
        for(int i = 0 ; i < n ; i++){
            if(prefixSum[i] == suffixSum[i+1]){
                return i;
            }
        }

        return -1;
    }
}

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Q4. There are n flights that are labeled from 1 to n.
You are given an array of flight bookings bookings, where bookings[i] = [firsti, lasti, seatsi] represents a booking for flights firsti through lasti (inclusive) with seatsi seats reserved for each flight in the range.
Return an array answer of length n, where answer[i] is the total number of seats reserved for flight i.

Sol.

class Solution {

    public int[] corpFlightBookings(int[][] bookings, int n) {

        int[] diff = new int[n];

        for(int i = 0; i < bookings.length; i++) {

            int first = bookings[i][0];
            int last = bookings[i][1];
            int seats = bookings[i][2];

            diff[first - 1] += seats;

            if(last < n) {
                diff[last] -= seats;
            }
        }

        for(int i = 1; i < n; i++) {
            diff[i] += diff[i - 1];
        }

        return diff;
    }
}

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Q5. There is a car with capacity empty seats. The vehicle only drives east (i.e., it cannot turn around and drive west).
You are given the integer capacity and an array trips where trips[i] = [numPassengersi, fromi, toi] indicates that the ith trip has numPassengersi passengers and the locations to pick them up and drop them off are fromi and toi respectively. The locations are given as the number of kilometers due east from the car's initial location.
Return true if it is possible to pick up and drop off all passengers for all the given trips, or false otherwise.

Sol.  

class Solution {
    public boolean carPooling(int[][] trips, int capacity) {

        int pas = 0;
        int from = 0;
        int to = 0;

        int[] ans = new int[1001];

        for (int i = 0; i < trips.length; i++) {

            pas = trips[i][0];
            from = trips[i][1];
            to = trips[i][2];

            ans[from] += pas;
            ans[to] -= pas;
        }

        for (int i = 0; i < ans.length; i++) {

            if (i > 0) {
                ans[i] = ans[i] + ans[i - 1];
            }

            if (ans[i] > capacity) {
                return false;
            }
        }

        return true;
    }
}

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q6. Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].
The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.
You must write an algorithm that runs in O(n) time and without using the division operation.

Sol. 

class Solution {
    public int[] productExceptSelf(int[] nums) {
        int[] prefixProd = new int[nums.length+2];
        int[] suffixProd = new int[nums.length+2];
        int[] ans = new int[nums.length];
        prefixProd[0] = 1;
        prefixProd[nums.length+1] = 1;
        suffixProd[0] = 1;
        suffixProd[nums.length+1] = 1;

        for(int i = 0; i < nums.length ; i++){
            prefixProd[i+1] = nums[i]*prefixProd[i];
            suffixProd[nums.length - i] = nums[nums.length-1-i]*suffixProd[nums.length+1-i];
        }
        for(int i = 0 ; i < nums.length ; i++){
            
            ans[i] = prefixProd[i]*suffixProd[i+2];
        }

        return ans;
    }
}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q7.  You are given a 0-indexed integer array nums of length n.
nums contains a valid split at index i if the following are true:
The sum of the first i + 1 elements is greater than or equal to the sum of the last n - i - 1 elements.
There is at least one element to the right of i. That is, 0 <= i < n - 1.
Return the number of valid splits in nums.

Sol.

class Solution {
    public int waysToSplitArray(int[] nums) {
        long total = 0;

        for (int num : nums) {
            total += num;
        }

        long leftSum = 0;
        int count = 0;

        for (int i = 0; i < nums.length - 1; i++) {
            leftSum += nums[i];

            long rightSum = total - leftSum;

            if (leftSum >= rightSum) {
                count++;
            }
        }

        return count;
    }
}

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q8. Given a binary array nums, return the maximum length of a contiguous subarray with an equal number of 0 and 1
Sol.

class Solution {
    public int findMaxLength(int[] nums) {

        HashMap<Integer, Integer> map = new HashMap<>();

        map.put(0, -1);

        int sum = 0;
        int maxLen = 0;

        for (int i = 0; i < nums.length; i++) {

            if (nums[i] == 0) {
                sum += -1;
            } else {
                sum += 1;
            }

            if (map.containsKey(sum)) {

                int len = i - map.get(sum);
                maxLen = Math.max(maxLen, len);

            } else {

                map.put(sum, i);
            }
        }

        return maxLen;
    }
}
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q9. Given an array of integers arr, return the number of subarrays with an odd sum.
Since the answer can be very large, return it modulo 10^9 + 7.
Sol.

class Solution {
    public int numOfSubarrays(int[] arr) {

        long even = 1;
        long odd = 0;

        int sum = 0;

        for (int num : arr) {

            sum += num;

            if (sum % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        long MOD = 1_000_000_007;

        return (int)((even * odd) % MOD);
    }
}
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Q10. SUBARRAY SUM EQUALS K (LeetCode 560)

Problem: Given an array of integers nums and an integer k, return the total number of continuous subarrays whose sum equals k. The array may contain positive, negative, and zero values.

Link: https://leetcode.com/problems/subarray-sum-equals-k/

Pattern: Prefix Sum + HashMap (frequency)

Sol.

import java.util.HashMap;

class Solution {
    public int subarraySum(int[] nums, int k) {
        int prefixSum = 0;
        int count = 0;
        HashMap<Integer, Integer> map = new HashMap<>();
        map.put(0, 1);

        for (int i = 0; i < nums.length; i++) {
            prefixSum += nums[i];
            if (map.containsKey(prefixSum - k)) {
                count += map.get(prefixSum - k);
            }
            map.put(prefixSum, map.getOrDefault(prefixSum, 0) + 1);
        }
        return count;
    }
}

Time Complexity: O(n) average time, where n is the length of nums.
Space Complexity: O(n), for storing prefix-sum frequencies in the HashMap.

Key idea: For current prefix sum P, a previous prefix sum P - k identifies a subarray ending at the current index with sum k. Store the frequency of each prefix sum because the same prefix sum can occur multiple times.

Important initialization: map.put(0, 1) accounts for subarrays that start at index 0.

Submission: Accepted — 93/93 test cases passed; runtime 25 ms; memory 48.61 MB (Dec 24, 2026).
