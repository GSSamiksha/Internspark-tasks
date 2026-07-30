            Task 1 


# Linked List Implementation in C

## Project Title

Implementation of Singly Linked List using C


## Objective

The objective of this project is to implement a Singly Linked List in C. The program allows users to perform basic linked list operations such as insertion, deletion, searching, and displaying elements. It also measures the execution time for each operation and provides the corresponding time complexity.


## Project Description

A Singly Linked List is a dynamic data structure where each node contains data and a pointer to the next node. This program provides a menu-driven interface that enables users to perform different linked list operations.


## Features

- Insert a node at the end of the linked list
- Delete a node by value
- Search for a node
- Display the linked list
- Measure execution time for each operation
- Display time and space complexity
- User-friendly menu-driven interface


## Software Requirements

- Operating System: Windows 10/11
- Programming Language: C
- Compiler: GCC (MinGW)
- IDE: Visual Studio Code

## Operations Performed

### 1. Insert

**Description:**
Adds a new node at the end of the linked list.

**Input:**
- Integer value

**Output:**
- Node inserted successfully
- Execution time

**Time Complexity:** O(n)


### 2. Delete

**Description:**
Deletes a node containing the specified value.

**Input:**
- Integer value

**Output:**
- Node deleted successfully or value not found
- Execution time

**Time Complexity:** O(n)

### 3. Search

**Description:**
Searches for a given value in the linked list.

**Input:**
- Integer value

**Output:**
- Position of the value if found
- Not found message
- Execution time

**Time Complexity:** O(n)


### 4. Display

**Description:**
Displays all elements of the linked list.

**Output:**
- Complete linked list
- Execution time

**Time Complexity:** O(n)


## Time Complexity Summary

| Operation | Time Complexity |
|-----------|-----------------|
| Insert | O(n) |
| Delete | O(n) |
| Search | O(n) |
| Display | O(n) |


## Space Complexity

O(n)

where **n** is the number of nodes in the linked list.


## Execution Time

The program measures execution time using the `clock()` function from the `<time.h>` library.


## How to Compile


gcc linked_list.c -o linked_list


## How to Run

.\linked_list.exe

## Learning Outcomes

- Dynamic memory allocation
- Linked List operations
- Pointer manipulation
- Searching techniques
- Time complexity analysis
- Execution time measurement

## Conclusion

This project successfully implements a Singly Linked List in C with insertion, deletion, searching, and display operations. The execution time and complexity analysis help understand the performance of each operation.


# Binary Search Tree Implementation in C

## Project Title

Implementation of Binary Search Tree (BST) using C


## Objective

The objective of this project is to implement a Binary Search Tree (BST) in C. The program allows users to perform insertion, deletion, searching, and inorder traversal while measuring the execution time of each operation and displaying their time complexities.


## Project Description

A Binary Search Tree (BST) is a hierarchical data structure in which each node has at most two children. The left child contains values smaller than the parent node, while the right child contains values greater than the parent node.

This program provides a menu-driven interface to perform various BST operations.


## Features

- Insert nodes
- Delete nodes
- Search for a node
- Display BST using Inorder Traversal
- Measure execution time
- Display time and space complexity
- Prevent duplicate values
- User-friendly interface


## Software Requirements

- Operating System: Windows 10/11
- Programming Language: C
- Compiler: GCC (MinGW)
- IDE: Visual Studio Code

## Operations Performed

### 1. Insert

**Description:**
Inserts a new node into the Binary Search Tree.

**Input:**
- Integer value

**Output:**
- Node inserted successfully
- Execution time

**Average Time Complexity:** O(log n)

**Worst Time Complexity:** O(n)

### 2. Delete

**Description:**
Deletes the specified node from the Binary Search Tree.

**Input:**
- Integer value

**Output:**
- Node deleted successfully or value not found
- Execution time

**Average Time Complexity:** O(log n)

**Worst Time Complexity:** O(n)

### 3. Search

**Description:**
Searches for a value in the Binary Search Tree.

**Input:**
- Integer value

**Output:**
- Value found or not found
- Execution time

**Average Time Complexity:** O(log n)

**Worst Time Complexity:** O(n)


### 4. Display (Inorder Traversal)

**Description:**
Displays all nodes in ascending order using inorder traversal.

**Output:**
- Sorted sequence of elements
- Execution time

**Time Complexity:** O(n)


## Time Complexity Summary

| Operation | Average Case | Worst Case |
|-----------|--------------|------------|
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Search | O(log n) | O(n) |
| Inorder Traversal | O(n) | O(n) |


## Space Complexity

O(n)

where **n** is the number of nodes in the Binary Search Tree.


## Execution Time

The program measures execution time using the `clock()` function available in the `<time.h>` library.

## How to Compile

gcc binary_search_tree.c -o bst


## How to Run

.\bst.exe


## Learning Outcomes

- Binary Search Tree implementation
- Recursive programming
- Tree traversal
- Dynamic memory allocation
- Searching and deletion in trees
- Time complexity analysis
- Execution time measurement


## Conclusion

This project successfully implements a Binary Search Tree in C. It demonstrates insertion, deletion, searching, and inorder traversal while analyzing execution time and computational complexity. The project provides practical understanding of tree-based data structures and recursive algorithms.




                                                TASK 2
# Data Structures and Algorithms using C

## Project Title
Implementation of Binary Search, Quick Sort, and 0/1 Knapsack Algorithm in C

## Objective

The objective of this project is to implement three fundamental algorithms in C. Each program accepts input from the user, executes the algorithm, displays the result, and measures the execution time. The project also includes the time and space complexity analysis for each algorithm.


# Programs Included

# 1. Binary Search

# Description
Binary Search is an efficient searching algorithm that searches for an element in a sorted array by repeatedly dividing the search interval into two halves.

# Input
- Number of elements
- Sorted array elements
- Element to be searched

# Output
- Position of the element (if found)
- Appropriate message if the element is not found
- Execution time

# Time Complexity
- Best Case: O(1)
- Average Case: O(log n)
- Worst Case: O(log n)

# Space Complexity
- O(1)


# 2. Quick Sort

# Description
Quick Sort is a Divide and Conquer sorting algorithm that sorts an array by selecting a pivot element and partitioning the array around it.

# Input
- Number of elements
- Array elements

# Output
- Sorted array
- Execution time

# Time Complexity
- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n²)

# Space Complexity
- O(log n)


# 3. 0/1 Knapsack Algorithm

# Description
The 0/1 Knapsack algorithm uses Dynamic Programming to determine the maximum profit that can be obtained without exceeding the given weight capacity.

# Input
- Number of items
- Weight of each item
- Profit (value) of each item
- Maximum capacity of the knapsack

# Output
- Maximum obtainable profit
- Execution time

# Time Complexity
- O(n × W)

where:
- n = Number of items
- W = Maximum weight capacity

# Space Complexity
- O(n × W)


## Execution Time

Execution time for each program is measured using the `clock()` function available in the `<time.h>` library.

Example:

clock_t start, end;
start = clock();

/* Algorithm Execution */

end = clock();

double time_taken = ((double)(end - start)) / CLOCKS_PER_SEC;
printf("Execution Time: %f seconds\n", time_taken);



## Software Requirements

- Operating System: Windows 10/11
- Programming Language: C
- Compiler: GCC (MinGW)
- IDE: Visual Studio Code



## How to Compile

# Binary Search
gcc binary_search.c -o binary_search
binary_search


# Quick Sort
gcc quick_sort.c -o quick_sort
quick_sort


# Knapsack
gcc knapsack.c -o knapsack
knapsack


# Features

- User-friendly console interface
- Accepts input from the user
- Displays correct output
- Calculates execution time
- Includes algorithm complexity analysis
- Well-commented source code


  # Conclusion

This project demonstrates the implementation of Binary Search, Quick Sort, and 0/1 Knapsack algorithms in C. It provides practical understanding of searching, sorting, and dynamic programming techniques while analyzing their execution time and computational complexity.



                                          TASK 3

  # Simple Windows Mini Shell in C

## Project Title

Simple Windows Mini Shell using C


## Objective

The objective of this project is to develop a simple command-line shell in C that allows users to execute Windows Command Prompt commands. The shell also records every executed command along with its execution status and timestamp in a log file.


## Project Description

The Mini Shell is a console-based application that accepts commands from the user and executes them using the `system()` function. It continues accepting commands until the user enters the `exit` command.

Every command executed is automatically stored in a log file (`command_log.txt`) with the following information:

- Date and Time
- Command entered
- Execution Status (Success/Failed)

This project demonstrates concepts of file handling, command execution, string manipulation, and error handling in C.


## Features

- Interactive command-line interface
- Executes Windows Command Prompt commands
- Supports continuous command execution
- Logs every command with timestamp
- Records execution status (Success/Failed)
- Handles invalid and empty inputs gracefully
- Exits safely using the `exit` command

---

## Software Requirements

- Operating System: Windows 10/11
- Programming Language: C
- Compiler: GCC (MinGW)
- IDE: Visual Studio Code


## Files Included

| File Name | Description |
|-----------|-------------|
| `mini_shell.c` | Main source code of the Mini Shell |
| `command_log.txt` | Stores executed commands with timestamp and status (generated automatically) |
| `README.md` | Project documentation |


## How the Program Works

1. The program displays a Mini Shell prompt.
2. The user enters a Windows command.
3. The command is executed using the `system()` function.
4. The execution status is displayed.
5. The command, timestamp, and status are saved in `command_log.txt`.
6. The shell continues until the user types `exit`.


## Sample Input

MiniShell> dir

MiniShell> mkdir TestFolder

MiniShell> cd

MiniShell> exit


## Sample Output

    SIMPLE WINDOWS MINI SHELL

MiniShell> dir

Command executed successfully.

MiniShell> mkdir TestFolder

Command executed successfully.

MiniShell> exit

Closing Mini Shell...

All commands were saved in command_log.txt


## Sample Log File

Time : Thu Jul 30 21:30:25 2026
Command : dir
Status : Success

Time : Thu Jul 30 21:31:10 2026
Command : mkdir TestFolder
Status : Success


## Error Handling

The program handles the following situations:

- Empty command input
- Invalid commands
- Failure to open the log file
- Command execution failure


## Concepts Used

- File Handling
- Command Execution using `system()`
- String Handling (`string.h`)
- Date and Time Functions (`time.h`)
- Loops and Conditional Statements
- Error Handling


## Time Complexity

| Operation | Time Complexity |

| Reading User Input | O(n) |
| String Comparison | O(n) |
| Removing Newline Character | O(n) |
| Writing to Log File | O(1) |
| Executing System Command | Depends on the command executed |

**Note:** The execution time of the `system()` function depends entirely on the Windows command entered by the user and cannot be represented by a fixed time complexity.


## Space Complexity

- O(n)

where **n** is the maximum length of the command entered by the user.

## How to Compile

Using GCC (MinGW):

gcc mini_shell.c -o mini_shell


## How to Run

.\mini_shell.exe

## Expected Output

- Executes Windows commands entered by the user.
- Displays whether the command executed successfully.
- Creates or updates `command_log.txt`.
- Terminates when the user enters `exit`.



## Learning Outcomes

Through this project, the following concepts are demonstrated:

- Implementation of a simple command-line shell
- Execution of external commands using `system()`
- File handling in C
- Logging system events
- String manipulation
- Error handling
- Console-based application development



## Conclusion

This project successfully implements a simple Windows Mini Shell in C. It provides an interactive interface for executing Windows commands while maintaining a log of all executed commands. The project demonstrates practical applications of file handling, command execution, and basic operating system concepts.


# Author

Name: G S Samiksha

Course: B.Tech CSE (AI & ML)

Language: C

IDE: Visual Studio Code

Compiler: GCC (MinGW)
