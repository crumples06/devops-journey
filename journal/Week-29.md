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


### Binary Tree
There are two common approaches to represent a binary tree:
1. Array Representation:
The root node is stored at index 0. For any node at index i:
- The left child is at 2 * i + 1
- The right child is at 2 * i + 2
- And the parent is at (i - 1) / 2

2.  Linked Representation:
Instead of an array, each node is an object that contains:
- The value of the node
- A reference to the left child
- A reference to the right child

The DFS traversals are easiest to write recursively because the call stack does the bookkeeping automatically. Each function call is a small frame that remembers where to resume after the children return. 

Traversals:
1. Inorder Traversal: Visit the entire left subtree first, then the root, then the right subtree.
2. Preorder Traversal: Visit the root first, then the left subtree, then the right subtree.
3. Postorder Traversal: Visit the left subtree first, then the right subtree, then the root last.
4. Level Order Traversal: Visit the tree one level at a time, from top to bottom and left to right within each level.



#### Path Sum II
Given the root of a binary tree and an integer targetSum, return all root-to-leaf paths where the sum of the node values in the path equals targetSum. Each path should be returned as a list of the node values, not node references.

Instead of copying the path at every node, we maintain a single path list that we modify in place. Before exploring a node's children, we add the node to the path. After both children are done, we remove the node. This add-then-remove step is backtracking.

Main recursive function:
```
def dfs(node, remaining, path, result):
    if node is None:
        return
    path.append(node.val)
    if not node.left and not node.right and remaining == node.val:
        result.append(list(path))
    else:
        dfs(node.left, remaining - node.val, path, result)
        dfs(node.right, remaining - node.val, path, result)
    path.pop()
```

Backtracking and recursion is used a lot in binary tree problems

#### Diameter of Binary Tree
Given the root of a binary tree, return the length of the diameter of the tree.
The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.

Each recursive call returns the height of its subtree, and before returning, it updates a global maximum with leftHeight + rightHeight. When the traversal finishes, the global maximum holds the answer.

Main recursive function:
```
def calculate_height(node):
            if node is None:
                return 0

            left_height = calculate_height(node.left)
            right_height = calculate_height(node.right)

            diameter_through_node = left_height + right_height
            self.max_diameter = max(self.max_diameter, diameter_through_node)

            return 1 + max(left_height, right_height)
```

#### Subtree of Another Tree
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

Convert both trees into strings, then check whether one string contains the other. If we serialize both trees with preorder traversal, including markers for null nodes, then subRoot is a subtree of root if and only if the serialized subRoot appears as a substring of the serialized root.




    		
    	


## Terraform

Terraform is a powerful Infrastructure as Code (IaC) tool useful for managing and provisioning infrastructure resources. It helps in automating the process of creating, modifying, and destroying infrastructure resources. 
The set of files used to describe infrastructure in Terraform is known as a Terraform configuration. Each Terraform configuration must be in its own working directory. The file is a `.tf` file. 


### Terraform Block

The `terraform {}` block contains Terraform settings, including the required providers Terraform will use to provision infrastructure. 
For each provider, the `source` attribute defines an optional hostname, a namespace, and the provider type. Terraform installs providers from the Terraform Registry by default. I can set a version constraint for each provider defined in the `required_providers` block. The `version` attribute is optional.


### Providers

The `provider` block configures the specified provider, for example docker. A provider is a plugin that Terraform uses to create and manage resources.
I can use multiple provider blocks in my Terraform configuration to manage resources from different providers.


### Resources

The `resource` blocks are used to define components of the infrastructure. A resource might be a physical or virtual component. Resource blocks have two strings before the block: the resource type and the resource name.
Together, the resource type and resource name form a unique ID for the resource. For example, the ID for a Docker image having resource type `docker_image` and resource name `nginx` is `docker_image.nginx`.
Resource blocks contain arguments which are used to configure the resource.


### Initialization and Creation

Initializing a configuration directory downloads and installs the providers defined in the configuration. I can initialize the directory with `terraform init`.
Terraform downloads the mentioned provider and installs it in a hidden subdirectory of the current working directory, named `.terraform`. The `terraform init` command prints out which version of the provider was installed. Terraform also creates a lock file named `.terraform.lock.hcl` which specifies the exact provider versions used.

The `terraform fmt` command automatically updates configurations in the current directory for readability and consistency. Terraform will print out the names of the files it modified, if any.
`terraform validate` makes sure the configuration is syntactically valid and internally consistent.

To apply the configuration, `terraform apply` command is used. 
Before it applies any changes, Terraform prints out the execution plan which describes the actions Terraform will take in order to change the infrastructure to match the configuration.
The output has a `+` next to for example a resource `docker_container.nginx`, meaning that Terraform will create this resource. Beneath that, it shows the attributes that will be set. When the value displayed is `(known after apply)`, it means that the value will not be known until the resource is created.
Terraform will now pause and wait for approval before proceeding. 


### Inspect state

After applying the configuration, Terraform writes data into a file called `terraform.tfstate`. Terraform stores the IDs and properties of the resources it manages in this file, so that it can update or destroy those resources going forward.
I can inspect the current state using `terraform show`.

Terraform has a built-in command called `terraform state` for advanced state management. The `list` subcommand to list of the resources in the project's state.













