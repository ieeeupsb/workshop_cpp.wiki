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

After declare the function you can write code inside it. You have to do the same as you see in main function. After the the return type, the name and the parameters, inside **{}**, you write the function code.
```C++
return_type function_name(parameter1_type parameter1_name, ..., parametern_type parametern_name){
   //Function code
}
```

It's good practice to declare functions in a header file or the beginnig of your program and write their code after the main function (if you opt for the second), because in this way you avoid some possible errors if you use functions inside other functions.

Now you can see how f(x) = x² + 2x + 5, is used in C++:
```C++
int f(int x){
 return pow(x, w) + 2*x + 5;
}
```

## Call-by-Value and Call-by-Reference


## Function Overloading