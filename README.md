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


# Author

Name: G S Samiksha

Course: B.Tech CSE (AI & ML)

Language: C

IDE: Visual Studio Code

Compiler: GCC (MinGW)
