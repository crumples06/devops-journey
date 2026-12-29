# Week - 29
*28/12/26 - 03/01/27*

## DSA

### Backtracking


#### Permutations
Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.

Build a permutation one position at a time. With three slots to fill, the first slot can take any of the three elements, the second slot takes one of the two remaining, and the third takes the one left over.

This "pick from what's left" process maps onto backtracking. We maintain the permutation we are building and a record of which elements are still available. At each step, we try every unused element, add it to the current permutation, recurse to fill the next position, then remove it (backtrack) to try the next option.

Algo:
1. Create an empty list to hold the current permutation being built and a boolean array to track which elements are used.
2. Define a recursive function that takes the current state.
3. If the current permutation has n elements, it is complete. Add a copy to the result and return.
4. Otherwise, iterate through all elements. For each unused element, mark it as used, add it to the current permutation, and recurse.
5. After the recursive call returns, remove the element from the current permutation and mark it as unused (backtrack).

#### Letter Combinations of a Phone Number
Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.
A mapping of digits to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.

Each recursive call holds a digit index and the prefix built so far, then tries each letter for that digit. Every digit position has a fixed set of choices, so each distinct sequence of choices is a distinct root-to-leaf path, and every leaf is a valid combination. No path is pruned, because there is no invalid combination to reject.

Algo:
1. Create a mapping from each digit to its letters.
2. Start a recursive function with index 0 and an empty string as the current combination.
3. Base case: if the index equals the length of digits, add the current combination to results.
4. Recursive case: get the letters for digits[index]. For each letter, append it to the current combination and recurse with index + 1.
5. Return the collected results.

#### Generate Parentheses
Given n pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

Two counters carry all the state we need: open (how many ( we have placed) and close (how many ) we have placed). At each step:
- Place ( if open < n, since opening brackets remain to be used.
- Place ) if close < open, since there is an unmatched ( waiting to be closed.
Every string that reaches length 2n under these rules is valid, so no time is spent on dead ends.

Algo:
1. Start with an empty string and both open and close counters at 0.
2. If the string length equals 2n, we have a complete valid combination. Add it to the result.
3. If open < n, append ( and recurse with open + 1.
4. If close < open, append ) and recurse with close + 1.
5. Backtrack by removing the last character after each recursive call.

#### Palindrome Partitioning
Given a string `s`, partition `s` such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of `s`.

Build partitions left to right. Starting from index 0, try every possible first piece: "a", "aa", "aab". If a piece is a palindrome, recurse on the rest of the string. On reaching the end, every piece collected along the way is palindromic, so the path is a valid partition.

The main recursive loop is:
```
for end in range(start, len(s)):
            if isPalindrome(s, start, end):
                current.append(s[start:end + 1])
                self._backtrack(s, end + 1, current, result)
                current.pop()
```

#### N-Queens
The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other.
Given an integer n, return all distinct solutions to the n-queens puzzle.

Instead of generating all permutations and filtering afterward, we place queens one row at a time and check for conflicts immediately. If placing a queen in a particular column conflicts with any previously placed queen, we skip that column entirely. 
All squares on the same main diagonal share the same value of (row - col), and all squares on the same anti-diagonal share the same value of (row + col). So we maintain three sets, one for occupied columns, one for occupied diagonals (row - col), and one for occupied anti-diagonals (row + col).


    		
    	


## Terraform

Terraform is a powerful Infrastructure as Code (IaC) tool useful for managing and provisioning infrastructure resources. It helps in automating the process of creating, modifying, and destroying infrastructure resources. 












