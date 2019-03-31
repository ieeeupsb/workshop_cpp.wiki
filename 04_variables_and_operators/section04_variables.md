# Introduction

We live in the data age. Data makes the world go 'round and the same can be said in relation to programs. There are different kinds of data, so we have different kinds of **variables**. Variables are a portion of memory that can store a value. In the end, it's all represented as *bits* but is useful to store and manipulate a string as a **String** and an integer as an **int**.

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

There are many ways to store an integer, depending on the range you want to use. In the following table, you can see the most common type of integer variables, the range you can represent and the memory you use to represent it.


| Variable Type |           Value Range          | Storage Size |
|---------------|--------------------------------|--------------|
| int           | -2147483648 to 2147483647      |   4 bytes    |
| unsigned int  | 0 to 4294967295                |   4 bytes    |
| short         | -32768 to 32767                |   2 bytes    |
| unsigned short| 0 to 65,535                    |   2 bytes    |

### Floats and Doubles

We saw previous how do we represent an integer number. But why do we represent real numbers?

We use the IEEE 754 floating point representation (you can visit [this](https://steve.hollasch.net/cgindex/coding/ieeefloat.html) website to learn more about this representation). And how do we do this?

If we want to use simple precision we use the float type of variable, but if we want to use double precision we use like the name says, the double type of variable. You can do just this:
```C++
float simp_prec_num = 3.5;
double doub_prec_num = 3.5;
```

You may wonder what's the difference between the two types of variables because we have assign 3.5 to both variables.

If you read all the documentation we mention above, you realize that the simple precision uses 32 bits (4 bytes) and double precision uses 64 bits (8 bytes). Due to this representation, you may experience some errors in your programs. But this is not in the scope of this workshop.

The only thing you have to know is that you have two different ways to represent decimal numbers.

## Characters

A *char* variable stores a character. In C++ and almost every language, a character is represented between two \'. If you try to assign to a char a character between two \", the compiler will throw an error.
```C++
char a = 'a';
char b = "b"; //error: invalid conversion from 'const char*' to 'char'
```

## Booleans

Named after George Boole, a boolean can be either `true` or `false`. This type of variable is very useful to use in loops and decision structures as we will see later. Here is an example of its use:

```C++
bool im_tired = false;

if(im_tired)
   sleep();
else
   learn_cpp();
```

We can also make a condition the opposite boolean value of what it is supposed to be using the `!` operator as we will see. But it looks something like this:

```C++
bool notTrue = false;

if(!notTrue)
   cout << "Not not true is true!" << endl;
```

## Strings

C++ provides the **two** following types of string representation:
 * The C-style character string
 * The **string class** type introduced with Standard C++

### The C-Style Character String

If you are familiar with the C language syntax, you can skip this part, but if you need to freshen up your C skills, feel free to read through this part.

This string is actually a **one-dimensional array** of characters which is terminated by a `null` character `'\0'`. Thus a null-terminated string contains the characters that comprise the string followed by a `null`.

The following declaration and initialization create a string consisting of the word "Hello". To hold the null character at the end of the array, the size of the character array containing the string is one more than the number of characters in the word "Hello."

```C++
char greetings[6] = {'H', 'e', 'l', 'l', 'o', '\0'};
```
or simply:
```C++
char greetings[] = "Hello";
```
Following is the **memory presentation** of the above defined string in C/C++:

![](https://www.tutorialspoint.com/cplusplus/images/string_representation.jpg "Pay attention :(")<br>
```C++
#include <iostream>

using namespace std;

int main () {

   char greeting[6] = {'H', 'e', 'l', 'l', 'o', '\0'};

   cout << "Greeting message: ";
   cout << greeting << endl;

   return 0;
}
```
When the above code is compiled and executed, it produces the following result:
```
Greeting message: Hello
```

C++, like C, supports a wide range of functions that manipulate null-terminated string:

| Function         | Purpose                                          |
|------------------|--------------------------------------------------|
| strcpy(s1, s2)   | Copies string s2 into string s1                  |
| strcat(s1, s2)   | Concatenates string s2 onto the end of string s1 |
| strlen(s1)       | Returns the length of string s1                  |
| strcmp(s1,s2 )   | Returns 0 if s1 and s2 are the same; less than 0 if s1<s2; greater than 0 if s1>s2.     |
| strchr(s1, ch)   | Returns a pointer to the first occurrence of character ch in string s1.                  |
| strcat(s1, s2)   | Returns a pointer to the first occurrence of string s2 in string s1.                  |

### The String Class in C++

The standard C++ library provides a `string` class type that supports all the operations mentioned above, additionally much more functionality. Let us check the following example:
```C++
#include <iostream>
#include <string>

using namespace std;

int main () {

   string str1 = "Hello";
   string str2 = "World";
   string str3;
   int  len ;

   // copy str1 into str3
   str3 = str1;
   cout << "str3 : " << str3 << endl;

   // concatenates str1 and str2
   str3 = str1 + str2;
   cout << "str1 + str2 : " << str3 << endl;

   // total length of str3 after concatenation
   len = str3.size();
   cout << "str3.size() :  " << len << endl;

   return 0;
}
```
Output:
```
str3 : Hello
str1 + str2 : HelloWorld
str3.size() :  10
```

So as you can see, string manipulation in C++ is much more intuitive and you don't have to worry about pointers(for now) and declaring string size, for example.

## void

Another primitive data type is void. This means nothing or can be used as a generic data type in more advanced use cases. A function that produces no value can have a void return type. It means the function doesn't return any value.

```C++
void foo() {
    
}
```

## The `const` keyword

In C++ and almost every programming language, we have the concept of constant - **a "variable" that cannot be modified.**

If you are starting programming this can seem useless, but in fact, is a useful resource of programming languages.

Imagine you want to store the value of PI... You know that this value won't change while your program runs. So you can declare this value as a constant and prevent you from changing its value. 
```C++
const PI = acos(-1);
```

## The `static` keyword

When a variable is declared as `static`, **space for it gets allocated for the lifetime of the program**. Even if the function is called multiple times, space for the static variable **is allocated only once and the value of variable in the previous call gets carried through the next function call**. This is useful for implementing coroutines in C/C++ or any other application where previous state of function needs to be stored.

```C++
#include <iostream> 
#include <string> 
using namespace std; 
  
void demo() {
   // static variable
   static int count = 0;

   // printing count
   cout << count << " ";
     
   // value is updated and will be carried to next function calls
   count++;
} 
  
int main() {
   for (int i=0; i<5; i++)
      demo();
   return 0;
}
```
Output
```
0 1 2 3 4 
```