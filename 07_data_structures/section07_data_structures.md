# Array

Arrays are a fundamental concept to programming. Imagine you want to represent the temperatures of each month of a year. Instead of creating 12 variables you can create only one array to store all the temperatures, because **an array can store multiple values of the same type**. You can create an array with every type we talk before.

To create an array that represents the temperatures example you have two ways:
```C++
int array[12]; //You declared an array that can store 12 int variables
int array2[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}; //You declared and initialize an array with 12 int variables
```

After you have declared the array you can access all positions
```C++
array[1] = 5;
std::cout << array[1] << std::endl;
```

# Vector

Vectors are same as **dynamic arrays** with the ability to resize itself automatically when an element is inserted or deleted, with their storage being handled automatically by the container. Vector elements are placed in contiguous storage so that they can be accessed and traversed using `iterators`. In vectors, data is inserted at the end. Inserting at the end takes differential time, as sometimes there may be a need of extending the array. Removing the last element takes only constant time because no resizing happens. Inserting and erasing at the beginning or in the middle is linear in time.

```C++
#include <iostream> 
// DO NOT FORGET TO ADD THE NECESSARY LIBRARY
#include <vector>

using namespace std; 
  
int main() 
{ 
    vector<int> g1; 
    
    // g1 content -> {1, 2, 3, 4, 5}
    for (int i = 1; i <= 5; i++) 
        g1.push_back(i); 
  
    cout << "Size : " << g1.size();
    cout << "\nCapacity : " << g1.capacity(); 
    cout << "\nMax_Size : " << g1.max_size(); 
  
    // resizes the vector size to 4 
    g1.resize(4); 
  
    // prints the vector size after resize() 
    cout << "\nSize : " << g1.size(); 
  
    // checks if the vector is empty or not 
    if (g1.empty() == false) 
        cout << "\nVector is not empty"; 
    else
        cout << "\nVector is empty"; 
  
    // Shrinks the vector 
    g1.shrink_to_fit(); 
    cout << "\nVector elements are: "; 
    for (int i = 0; i < g1.size(); i++) 
        cout << g1[i] << " "; 
  
    return 0; 
} 
```
Output:
```
Size : 5
Capacity : 8
Max_Size : 4611686018427387903
Size : 4
Vector is not empty
Vector elements are: 1 2 3 4
```

# Map

# Queue

# Priority Queue

# Stack

# Pair

# Heap