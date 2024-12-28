# Arrays

## Overview
An array is a data structure that stores a collection of elements, typically of the same type, in a fixed-size sequence.

### Types of Arrays:
1. **Static Arrays**: Fixed size at the time of creation.
2. **Dynamic Arrays**: Resizable arrays that can grow and shrink as needed.

---

## Operations on Arrays:
- **Insertion**: Add an element at a specific position.
- **Deletion**: Remove an element from a specific position.
- **Traversal**: Visit each element in the array.
- **Searching**:
  - **Linear Search**: Sequentially searches through each element.
  - **Binary Search**: Efficient search on sorted arrays (O(log n)).

---

### Array implementation in C++
```cpp 
#include <iostream> 
#include <vector> 
#include <algorithm> 
using namespace std; 
void insert(vector<int>& arr, int element) 
{ 
    arr.push_back(element); 
}
void delete_element(vector<int>& arr, int element) 
{ 
    arr.erase(remove(arr.begin(), arr.end(), element), arr.end()); 
} 
void traverse(const vector<int>& arr) 
{ 
    for (int element : arr) 
    { 
        cout << element << " "; 
    } 
    cout << endl; 
} 
int main() 
{ 
    vector<int> arr = {1, 2, 3, 4, 5}; 
    insert(arr, 6); 
    delete_element(arr, 2); 
    traverse(arr);
    return 0; 
}
```
### Array Implementation in Python
``` python
def insert(arr, element):
    arr.append(element)

def delete_element(arr, element):
    arr.remove(element)

def traverse(arr):
    for element in arr:
        print(element, end=" ")
    print()

# Test array operations
arr = [1, 2, 3, 4, 5]
insert(arr, 6)
delete_element(arr, 2)
traverse(arr)
```
