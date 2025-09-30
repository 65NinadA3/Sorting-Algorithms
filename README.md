# Sorting Algorithms  

**Name:** Ninad Phatak  
**PRN:** 24070123065  
**Batch:** ENTC A3  

---

## Overview  

Sorting algorithms are techniques used to arrange data in a specific order, usually **ascending** or **descending**.  
They are fundamental in computer science as sorted data improves searching efficiency, data organization, and overall program performance.  

In C++, common sorting algorithms include:  

- **Bubble Sort:** Repeatedly compares adjacent elements and swaps them if they are in the wrong order.  
- **Quick Sort:** A divide-and-conquer algorithm that partitions the array around a pivot and recursively sorts subarrays.  
- **Selection Sort:** Repeatedly selects the minimum element from the unsorted part and places it in the correct position.  

---

## 1. Code Name: Bubble Sorting  

### Theory  
Bubble Sort works by repeatedly swapping adjacent elements if they are in the wrong order. After each iteration, the largest element "bubbles up" to its correct position.  

### Algorithm  
1. Start with the first element.  
2. Compare each pair of adjacent elements.  
3. Swap them if they are in the wrong order.  
4. Repeat until the array is sorted.  

### Output  
Sorted array: 11 12 22 25 34 64 90

yaml
Copy code

---

## 2. Code Name: Quick Sorting  

### Theory  
Quick Sort is an efficient divide-and-conquer sorting algorithm. It selects a pivot element, partitions the array into two halves (elements smaller than pivot and greater than pivot), and recursively sorts them.  

### Algorithm  
1. Choose a pivot element (commonly the last element).  
2. Partition the array such that smaller elements are on the left and larger ones on the right.  
3. Recursively apply Quick Sort to the left and right subarrays.  
4. Combine results into a sorted array.  

### Output  
Sorted array: 1 5 7 8 9 10

pgsql
Copy code

---

## 3. Code Name: Selection Sorting  

### Theory  
Selection Sort works by repeatedly selecting the smallest element from the unsorted portion of the array and swapping it with the first unsorted element.  

### Algorithm  
1. Start from the first index.  
2. Find the minimum element from the unsorted part of the array.  
3. Swap it with the element at the current index.  
4. Move to the next index and repeat until the array is sorted.  

### Output  
Sorted array: 11 12 22 25 64
