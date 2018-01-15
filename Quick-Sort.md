## Quick Sort

### Description
   * Quick Sort is given name because sorting speed is fast.
   * Quick Sort sends smaller number than pivot to it's left side and bigger number than pivot to it's right side.
   * Quick Sort decreases size of list to half when the process is over one-time. (한번 하고 나면 크기가 반으로 줆) 
   * Quick Sort isn't stable sort.
   * Divide and conquer.

### Process
   * 1. Set the pivot on the un-ordered list. (pivot 설정)
   * 2. The data is compared with the pivot from both sides to the middle. Large values ​​are sent from front to back, and 
        small values ​​are sent from back to front. 
   * 3. Divide on both side based on the pivot and repeat above process until size of list is 1. 

### Time complexity
   * Best case : O(nlogn) - When data distribution is even. (데이터 분포가 균등할때)
   * Worst case : O(n^2) - When data is ordered and pivot is located at the end. (데이터가 이미 정렬되어 있고 pivot이 한쪽 끝
                           에 있다)

### Value
   * pivot
   * left
   * right

### Implementation
   * [C](https://github.com/hjhng125/Data-Structure/blob/master/Sort/Quick_sort.cpp)