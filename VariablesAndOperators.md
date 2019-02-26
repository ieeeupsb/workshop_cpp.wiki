# Introduction

We live in the data age. Data makes the world go 'round and the same can be said in relation to programs. There are different kind of data, so we have different kinds of **variables**. Variables are a portion of memory that can store a value. In the end, it's all represented as *bits*, but is useful to store and manipulate a string as a **String** and an integer as an **int**.

To declare and initialize a variable in C++, we use and following syntax:
```C++
var_type var_name;
var_name = value;
```
With integers we do:
```C++
int number;
number = 10;
```
And now we have created an integer variable called number and we assign the value 10 to it.

We can also do this in just one line:
```C++
int number = 10;
```

# Variable types

## Numbers

We know different types of numbers: integer, rational, real... And depending on the type of number we want to represent, we have different types of variables to do this.

### Integers

An **int** is a type of variable that stores, guess what, an integer. That means if you try to do an assignment like `int i=3.14;` and then do `cout << i;`, the number that is going to be printed is just **3** because C++ converts the number you assign to the int variable to the integer below.

There are many ways to store a integer, depending on the range you want to use. In the following table you can see the most common type of integer variables, the range you can represent and the memory you use to represents it.


| Variable Type | Value Range | Storage Syze |
|---------------|-------------|--------------|
| int           |             |              |
| unsigned int  |             |              |
| short         |             |              |
| unsigned short|             |              |
| long          |             |              |
| unsigned long |             |              |


### Floats and Doubles
