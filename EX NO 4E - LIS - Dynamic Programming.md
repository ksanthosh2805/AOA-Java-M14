
# EX 4E Longest Increasing Subsequence - Dynamic Programming.

## AIM:
To write a Java program to for given constraints.
Given an integer array nums, return the length of the longest strictly increasing subsequence.

## Algorithm
1. Input Reading:
Read the number of elements n and the array nums[] containing integers.
2. Initialization:
Create an array dp[] of size n and initialize all values to 1 (each element is an LIS of length 1 by itself).
3. Dynamic Programming Update:
For each element nums[i] (from index 1 to n-1),
compare it with all previous elements nums[j] (where 0 ≤ j < i).
If nums[i] > nums[j], then update dp[i] = max(dp[i], dp[j] + 1).
4.  Find Maximum Length:
After filling the dp[] array, the length of the longest increasing subsequence is the maximum value in dp[].
5.  Output:
Print the maximum LIS length as the final result. 

## Program:
```

Program to implement Longest Increasing Subsequence
Developed by: Santhosh K
Register Number:212223100050

import java.util.*;

public class NumberOfLongestIncreasingSubsequences {

    public static int findNumberOfLIS(int[] nums) {
        int n = nums.length;
        if (n == 0) return 0;
        int[] len = new int[n];
        int[] count = new int[n];
        Arrays.fill(len, 1);
        Arrays.fill(count, 1);
        int maxLen = 1;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    if (len[j] + 1 > len[i]) {
                        len[i] = len[j] + 1;
                        count[i] = count[j];
                    } else if (len[j] + 1 == len[i]) {
                        count[i] += count[j];
                    }
                }
            }
            maxLen = Math.max(maxLen, len[i]);
        }

        int result = 0;
        for (int i = 0; i < n; i++) {
            if (len[i] == maxLen) {
                result += count[i];
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        if (scanner.hasNextInt()) {
            int n = scanner.nextInt();
            int[] nums = new int[n];

            for (int i = 0; i < n; i++) {
                nums[i] = scanner.nextInt();
            }

            int result = findNumberOfLIS(nums);
            System.out.println("Number of longest increasing subsequences: " + result);
        }
        scanner.close();
    }
}


```

## Output:

<img width="948" height="213" alt="image" src="https://github.com/user-attachments/assets/d9438a69-c799-4b7d-bd18-07339fc2b0fe" />




## Result:
The program successfully implemented and the expected output is verified.
