# Introduction

Functions allow structuring programs in segments of code to perform individual tasks.

Imagine you have to calculate some points of a mathematics function, like f(x) = x² + 2x + 5. To do this you can do ``` pow(x, 2) + 2*x + 5 ``` in your code every time you want to calculate this. But, what happens if you want to calculate 100 points or a 1000 points of this function? C++ functions allow us to do this in a simple way. 

Let's see it...

## Declaring and Writing a function

In C++, a function is a group of statements that is given a name, and which can be called from some point of the program. 

To declare a function you have to do almost the same as variables. 

Functions have a name, a type (the return type) and parameters (that appears inside **()**):
```C++
return_type function_name(parameter1_type parameter1_name, ..., parametern_type parametern_name);
```

After declaring the function you can write code inside it. You have to do the same as you see in the main function. After the return type, the name and the parameters, inside **{}**, you write the function code.
```C++
return_type function_name(parameter1_type parameter1_name, ..., parametern_type parametern_name){
   //Function code
}
```

It's good practice to declare functions in a header file or the beginning of your program and write their code after the main function (if you opt for the second) because in this way you avoid some possible errors if you use functions inside other functions.

Now you can see how f(x) = x² + 2x + 5, is used in C++:
```C++
int f(int x){
 return pow(x, 2) + 2*x + 5;
}
```

## Call-by-Value and Call-by-Reference

When using functions, you can pass parameters as references or values. These two methods differ especially in memory used. 

If you pass a variable by value to a function, C++ makes a copy of the variable. This means that you use two times the memory you need. 

Imagine you pass an integer to a function by value. As you know, an integer uses 4 bytes of memory. When calling the function you use 8 bytes. If you want to call a function recursively, it's probably that you have a memory leak.

If you pass a variable by reference to a function, C++ uses the same variable in the function. This means that if you change the value of the variable inside the function when you use the variable outside the function it will have the value you assign in the function.
 
To pass a variable by reference you put a *&* after the parameter name:
```C++
return_type func_name(par_type &par_name);
```

## Function Overloading

In C++, you can use different functions with the same name, if they have a different number or types of parameters. 

If you want to create a function to print a *double* and a function to print an *int*, you can call them print and use two different functions:
```C++
void print(double value){
 cout << "Printing double: " << value;
}

void print(int value){
 cout << "Printing int: " << value;
}
```