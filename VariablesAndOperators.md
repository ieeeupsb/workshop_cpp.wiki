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


| Variable Type |           Value Range          | Storage Syze |
|---------------|--------------------------------|--------------|
| int           | -2147483648 to 2147483647      |   4 bytes    |
| unsigned int  | 0 to 4294967295                |   4 bytes    |
| short         | -32768 to 32767                |   2 bytes    |
| unsigned short| 0 to 65,535                    |   2 bytes    |

### Floats and Doubles

We saw previous how do we represent an integer number. But why do we represent real numbers?

We use the IEEE 754 floating point representation (you can visit [this](https://steve.hollasch.net/cgindex/coding/ieeefloat.html) website to learn more about this representation). And how do we do this?

If we want to use simple precision we use the float type of variable, but if we want to use double precision we use, like the name says, the double type of variable. You can do just this:
```C++
float simp_prec_num = 3.5;
double doub_prec_num = 3.5;
```

You may wonder what's the different between the two types of variables because we have assign 3.5 to both variables.

If you read all the documentation we mention above, you realize that the simple precision uses 32 bits (4 bytes) and double precision uses 64 bits (8 bytes). Due to this representation you may experience some errors in your programs. But this is not in the scope of this workshop.

The only thing you have to know is that you have two different ways to represent decimal numbers.

## Characters

A *char* variable stores a character. In C++ and almost every language a character is represented between two \'. If you try to assign to a char a character between two \", the compiler will throw an error.
```C++
char a = 'a';
char b = "b"; //error: invalid conversion from 'const char*' to 'char'
```

## Booleans

Named after George Boole, a boolean can be either true or false. This type of variable is very useful to use in loops and decision structures like we will 
see later. Here is an example of its use:
```C++
bool im_tired = false;
if(im_tired)
 sleep();
else
 learn_cpp();
```

## Arrays

Arrays are a fundamental concept to programming. Imagine you want to represent the temperatures of each month of a year. Instead of creating 12 variables you can create only one array to store all the temperatures, because **an array can store multiple values of the same type**. You can create an array with every type we talk before.

To create an array that represents the temperatures example you have two ways:
```C++
int array[12]; //You declared an array that can store 12 int variables
int array2[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}; //You declared and initialize an array with 12 int variables
```

After you have declared the array you can access all positions
```C++
array[1] = 5;
std::cout << array[2] << std::endl;
```

## Strings

NOT COMPLETED