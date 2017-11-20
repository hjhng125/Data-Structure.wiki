## Selection Sort

### Description
   * Selection sort is method of selecting maximum and minimum value of array list and repeating the operation to 
     forward or backward until sorted the array list. 
     (선택정렬은 나열된 것들의 최소값이나 최대값을 선택하여 앞쪽 혹은 뒤쪽으로 보내는 작업을 반복하여 최종적으로 크기 순서대로 정렬
      하는 방식입니다.)
   * Selection sort is in-place algorithm.
     (선택정렬은 제자리 정렬 알고리즘의 하나이다.)
   * Selection sort isn't stable sort.

### Process
   * 1. Select maximum or minimum value of array list.
        (주어진 수들의 최소값 혹은 최대값을 찾는다.)
   * 2. This value is replaced with first or last value.  
        (이 값을 맨 앞의 값과 교체한다.)
   * 3. Repeat (1. ~ 2.) except for the replaced values.
        (위의 방법으로 교체된 값을 제외한 리스트들을 같은 방식으로 정렬한다.)

### Time complexity
   * O(n^2)

### Implementaion
   * [C](https://github.com/hjhng125/Data-Structure/blob/master/Selection_Sort.cpp)