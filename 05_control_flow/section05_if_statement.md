# The if statement

Sometimes you want to run a block of statements only if one or more conditions are verified. You already know logical and relational operators which are useful to make those conditions into an expression. Now let's explore the `if` statement and its different variants.

## if statement

```C++
if(expression) {
   /* statements go here */
}
```

This is the most basic version of the `if` statement. How does it work? The *expression* between paranthesis is evaluated as a numeric value. If it evaluates to zero, it has a falsy meaning, thus the statements between curly brackets, `{...}`, are not executed. Otherwise, if the expression evaluates to a value different from zero, which is a thruthy value, the statements inside the `if` block are executed.

Because the expression is evaluated as a numeric value, in many scenarios we can make shorter but still clean code. The following two `if` statements are equivalent, but the first is shorter. This is useful for more compact and clean expressions, but should be used carefuly, otherwise your code might become unreadable.

```C++
if(expression) {
	/* code goes here */
}

if(expression != 0) {
	/* code goes here */
}
```

## if ... else 

The second variant of the `if` statement ensures that something is done, following a reasoning like: `if expressionA is true, do statementA, otherwise do statementB`.

It doesn't matter if the expression evaluates to falsy or truthy value, we have the guarantee that one of the blocks of statements is executed.

```C++
if(expression) {
	statementA;
}
else {
	statementB;
}
```

## Single statement if blocks

So far we have used the `if` statement followed by a block of statements indicated with curly brackets, `{...}`. This is optional if and only if the block has a single statement. The generic example for `if...else` statement could be re-written as follows:

```C++
if(expression)
    statementA;
else
    statementB;
```

Other valid examples are:

```C++
if(expression) {
    statement1;
    statement2;
    statement3;
} else 
    statement;
```

```C++
if(expression)
    statement;
else {
    statement1;
    statement2;
}
```

Both examples illustrate examples where either the `if` block or the `else` block consist of a single statement, thus the curly brackets can be removed.

However, this is sometimes the reason for not very easy to detect bugs, more specifically when using nested `if` statements, which results in ambiguity.

```C++
if(n > 0)
    if(n % 2 == 0)
        printf("Positive even number");
    else
        printf("Negative number");
```

Looking at code above, if `n` is `-5` you probably would expect the message `Negative number` to be printed. In fact, nothing would be shown! Indeed, the identation here is misleading, as the `else` statement doesn't belong to the outter `if` but to the inner `if`. Below, is the equivalent code, more naturally indented and with the print message fixed to make sense.

```C
if(n > 0)
    if(n % 2 == 0)
    	printf("Positive even number");
    else
    	printf("Negative odd number");
```

In general, an `else` statement always belongs to the closest `else`-less `if` statement. When using nested `if` statements, make sure you use brackets to avoid bugs, because this kind of bugs is really difficult to see with naked-eye.

## if...else if...else

The last version of the `if` statement is the `if...else if...else`. This let's you test several conditions. The conditions are evaluated downwards, starting at the `if` statement, followed by `else if` statement, moving to the second `else if`, and so on. It stops until one of the statements evaluates to true. If no expression is true and an `else` statement is available, then the `else` body is executed.

```C
if (expression1) {
    ...
} 
else if (expression2) {
    ...
}
else if (expression3){
    ...
}
else /* optional */ {
    ...
}
```

## Example

A simple example that outputs the largest number introduced by the user.

```C++
#include <iostream>

using namespace std;

int main()
{
    int a, b, c;
    cout << "Insert three values: ";
    cin >> a >> b >> c;

    if(a > b && a > c) {
        cout << "Max = " << a << endl;;
    }
    else if(b > a && b > c) {
        cout << "Max = " << b << endl;
    }
    else if(c > a && c > b) {
        cout << "Max = " << c << endl;
    }
}
/*
OUTPUT
Insert three values: 1 5 2
Max = b
*/
```

Let's see another example:

```C++
#include <iostream>

using namespace std;

int main()
{
	if(0 == 1)
        cout << "First if" << endl;
	else if (3 < 4)
        cout << "Second if" << endl;
	else if (0 == 0)
        cout << "Third if" << endl;

}
// OUTPUT
// Second if
```

The first statement, `0 == 1` is not true, the expression evaluates to the zero value. The second statement, `3 < 4` is evaluated to 1, which means the statement is true. Therefore, the `cout << "Second if" << endl;` is executed. The third expression, altough is also true, its body is not executed because a previous expression was true and no further expressions are tested.
