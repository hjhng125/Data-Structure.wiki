## Doubly Linked list

### Description
   * It is important that nodes are connected each other.
   * Doubly Linked list contains address of two nodes(prev and next).
  
### Advantage
   * It is able to navigate in both direction.
   * It is more efficient than array when new key is inserted or deleted.
   * It is possible that dynamic allocation.

### Disadvantage
   * Inevitably it uses additional memory(prev variable).
   * Decided number of node, inefficient than array. 
### Operation
   * isEmpty() : Check this list is empty or not.
   * reverse() : Reverse list.
   * sortByKey() : Arrange key of nodes.
   * sortByPointer() : Arrange unaligned keys by finding exact location.
   * find() : Find exact location of unaligned key. 
   * insertPrev() : Always insert prev key of head(always left side).
   * insertNext() : Always insert next key of last(always right side).
   * insertKey() : Insert key in sorted order.
   * deletePrev() : Always delete key of head(always left side).
   * deleteNext() : Always delete key of last(always right side).
   * deleteKey() : Delete key entered on keyboard from list.
   * length() : Return length of list.
   * disp() : Print keys of list.

### Implementation
   * **[C](https://github.com/hjhng125/Data-Structure/blob/master/%EC%86%8C%EC%8A%A4.c)**

   