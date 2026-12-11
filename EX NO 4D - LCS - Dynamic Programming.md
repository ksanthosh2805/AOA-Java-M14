

# EX 4D Longest Common SubSequence - Dynamic Programming.

## AIM:
To write a Java program to for given constraints.
Given two strings text1 and text2, return the length of their longest common subsequence. If there is no common subsequence, return 0.
A subsequence of a string is a new string generated from the original string with some characters (can be none) deleted without changing the relative order of the remaining characters.


## Algorithm
1. Input Reading:
Read two strings text1 and text2 whose longest common subsequence needs to be found.
2. Initialization:
Create a 2D array dp[m+1][n+1], where m and n are lengths of the two strings.
Each dp[i][j] will store the length of the LCS of the first i characters of text1 and first j characters of text2.
3. Dynamic Programming Filling:
Traverse both strings using nested loops.
If text1[i-1] == text2[j-1], then dp[i][j] = dp[i-1][j-1] + 1.
Otherwise, dp[i][j] = max(dp[i-1][j], dp[i][j-1]).
4.  Result Extraction:
After filling the table, the value dp[m][n] represents the length of the longest common subsequence.
5. Output:
Print dp[m][n] as the length of the Longest Common Subsequence.  

## Program:
```

Developed by: Santhosh K
Register Number:212223100050

import java.util.Scanner;
public class LCS {
    public static int lcs(String str1, String str2) {
        int m = str1.length();
        int n = str2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (str1.charAt(i - 1) == str2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        return dp[m][n];
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String str1 = scanner.nextLine();
        String str2 = scanner.nextLine();
        int lcsLength = lcs(str1, str2);
        System.out.println("Length of LCS is: " + lcsLength);
        scanner.close();
    }
}


```

## Output:

<img width="545" height="210" alt="image" src="https://github.com/user-attachments/assets/807cf63f-cee4-4ca2-aeb8-8abaa51a83ab" />




## Result:
The program successfully implemented and the expected output is verified.
