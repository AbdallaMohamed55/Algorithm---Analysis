# Algorithm---Analysis
Algorithm Analysis Using Big O Notation

## Aim
To study and understand the concept of algorithm analysis using Big O Notation and analyze the efficiency of different algorithms.

## Theory
Algorithm analysis determines the computational complexity of algorithms, indicating the resources (time and memory) required as a function of input size. It helps compare algorithms and choose the most efficient one.

**Big O Notation** expresses the upper bound of an algorithm’s running time, focusing on the term that grows fastest as input size increases. It represents the worst-case scenario.

**Common Big O Notations:**

| Notation  | Description        | Example                         |
|-----------|------------------|---------------------------------|
| O(1)      | Constant time     | Accessing an element in an array |
| O(n)      | Linear time       | Linear Search                   |
| O(n²)     | Quadratic time    | Bubble Sort, Nested Loops       |
| O(log n)  | Logarithmic time  | Binary Search                   |
| O(n log n)| Log-linear time   | Merge Sort, Quick Sort          |

**Steps to Analyze an Algorithm:**
1. Count the number of basic operations (comparisons, assignments).  
2. Identify the operation that dominates growth as input size increases.  
3. Express the growth rate using Big O notation.

---

## Procedure
1. **Understand the Algorithm**  
   - Identify loops, recursive calls, and assignments.

2. **Analyze the Complexity**  
   - Count the number of times each operation executes.  
   - Determine the dominating term.  
   - Express the time complexity in Big O notation.

3. **Test the Algorithm**  
   - Implement the algorithm in a programming language.  
   - Run it with different input sizes.  
   - Observe execution time changes.

4. **Compare Algorithms**  
   - Analyze multiple algorithms for the same problem.  
   - Use Big O notation to compare efficiency.  
   - Identify the most efficient algorithm for large inputs.

---

## Example Algorithms

### Linear Search
``text
for i = 1 to n
    if array[i] == key
        return i


  ## Applications

   i/ Software Optimization: Helps developers choose algorithms that reduce execution time and memory usage.

  ii/ Competitive Programming: Essential for designing efficient solutions under time constraints.

  iii/ Large-scale Systems: Used in databases, search engines, and data processing where performance matters.

  iv/ Algorithm Design: Enables comparison and selection of the most efficient algorithms for specific problems.      


## Conclusion

Big O Notation provides a standardized method for analyzing the efficiency of algorithms. By focusing on the growth rate rather than exact execution times, developers can predict performance for large inputs and select the most suitable algorithm for a problem. Understanding algorithm analysis is crucial for writing optimized, high-performance code in both academic and professional contexts.










