## Insertion Sort

### Description
   * Insertion sort is method it insert appropriate position by comparing array that all element of the array already 
     sorted from the front. 
     (배열의 모든 요소를 앞에서부터 차례대로 이미 정렬된 배열 부분과 비교하여 적절한 위치를 찾아 삽입하는 정렬 방식.)
   * Insertion sort begin at the second index in the array.(배열의 두번째 위치부터 정렬을 시작함.)
   * The longer the array, the less efficient it is. but implement is simple.
     (배열이 길어질수록 효율은 떨어지지만 구현이 간단하다.)
   * Compare with time complexity of O(n^2) like Insertion sort and Bubble sort, Insertion sort is faster than them. and 
     this is stable sort and in-place algorithm.
     (선택 정렬과 거품정렬과 같은 O(n^2)과 비교하여 보다 빠르고 안정정렬이며 in-place 알고리즘이다.)
     (in-place 알고리즘 : 정렬 알고리즘에서 입력한 배열 이외의 추가 기억장소의 수가 상수개를 넘지 않는 알고리즘.) 
   * It repeat cycle (n-1)th.(n-1번 반복됩니다.)
   * 배열의 크기가 작은 경우와 이미 정렬되어있는 배열일 경우에 효율이 좋다. 

### Process
   * 1. Store key temporary value and compare with previous index. If previous value bigger than key, It is copied 
        position where key is existed. And put the temporary value front of the copied value.
        (비교할 키 값(초기 배열의 두번째 값)을 임시변수에 저장하고 앞의 값과 비교하여 앞의 값이 크면 키값이 있던 위치로 복사합니다.) 
        그리고 임시 변수에 저장한 값을 복사된 값의 앞에 넣어 줍니다.(초기 맨앞)
   * 2. Next index value is stored like 1. And it compares with value of previous index to insert at appropriate position
        (그 다음 값을 1.처럼 임시변수에 저장하고 전 인덱스 값들과 비교해주면서 적절한 위치를 찾아 삽입합니다.)  

### Time Complexity
   * O(n^2) = n(n-1)/2

### Implementation
   * [C](https://github.com/hjhng125/Data-Structure/blob/master/Insertion_sort.cpp)