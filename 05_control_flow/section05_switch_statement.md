# The switch statement

The `switch` statement is useful when you are checking the value of a single variable.
```C++
switch(integer_expression)
{
    case integer_constant1:
        // statements
        break;
    case integer_constant2:
        // statements
        break;
    case integer_constant3:
        // statements
        break;
    default:
        // statements
        // break statement is not needed because this is the last case
}
```
Suppose the `integer_expression` is equal to `integer_constant2`. Each `case` is analyzed step by step. The first `case` fails, because `integer_expression` is not `integer_constant2`. But on second `case` the equality is verified. Therefore, the code after `case integer_constant2:` is executed.

## Why do you need break statements?

On every `case` there's a break statement, expect for the `default`. The break statements are optional, but they are used because of the way switch works. Consider the following code and that `integer_expression` is equal to `integer_constant2`.

General syntax:
```C++
using namespace std;

// integer_expression == integer_constant2

switch(integer_expression)
{
    case integer_constant1:
        cout << "1";
        break;
    case integer_constant2:
        cout << "2";
    case integer_constant3:
        cout << "3";
        break;
    default:
        cout << "default";
}
```

The first `case` fails, but on the second one equality is verified, hence the `cout << "2";` will be executed. But the `cout << "3";` is also executed!! On a switch statement, once a `case` is verified, the following statements that belong to under `case` will also be executed. To control this, you can use `break` statements. Imagine that I remove the `break` from `case integer_constant3`, the output would be `2 3 default`.

### Example
```C++
#include <iostream>

using namespace std;

int main()
{
    char op;
    cout << "Operation? (+,-,*,/) ";
    cint >> op;

    switch(op)
    {
        case '+':
            cout << "Addition!" << endl; 
            break;
        case '-':
            cout << "Subtraction!" << endl; 
            break;
        case '*':
            cout << "Multiplication!" << endl; 
            break;
        case '/':
            cout << "Division!" << endl; 
            break;
        default:
            cout << "Unknown Operation!" << endl; 
    }
}
/*OUTPUT
Operation ? (+,-,*,/) *
Multiplicaiton
*/
```