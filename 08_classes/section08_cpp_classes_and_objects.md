# C++ Classes and Objects

When you define a class, you define a **"blueprint" for a data type**. This doesn't actually define any data, but it does define what the class name means, that is, what an object of the class will consist of and what operations can be performed on such an object.

A class definition starts with the keyword `class` followed by the class name; and the class body, enclosed by a pair of curly braces. A class definition must be followed either by a semicolon or a list of declarations. For example, we defined the Box data type using the keyword class as follows:

```C++
class Box {
    public:
        double length;  // Length of box
        double width;   // Width of box
        double height;  // Height of box
}
```

## Declaring C++ Objects

A class provides the blueprints for objects, so basically an **object is created from a class**. We declare objects of a class with exactly the same sort of declaration that we declare variables of basic types. Following statements declare two objects of class Box:

```C++
Box Box1;   // Declare Box1 of type Box
Box Box2;   // Declare Box2 of type Box
```

Both of the objects Box1 and Box2 will have their **own copy of data members**.

## Data Members

The `public` data members of objects of a class can be accessed using the direct member access operator (.). Let us try the following example to make the things clear:

```C++
#include <iostream>

using namespace std;

class Box {
   public:
      double length;   // Length of a box
      double breadth;  // Breadth of a box
      double height;   // Height of a box
};

int main() {
   Box Box1;                // Declare Box1 of type Box
   Box Box2;                // Declare Box2 of type Box
   double volume = 0.0;     // Store the volume of a box here
 
   // box 1 specification
   Box1.height = 5.0; 
   Box1.length = 6.0; 
   Box1.breadth = 7.0;

   // box 2 specification
   Box2.height = 10.0;
   Box2.length = 12.0;
   Box2.breadth = 13.0;
   
   // volume of box 1
   volume = Box1.height * Box1.length * Box1.breadth;
   cout << "Volume of Box1: " << volume << endl;

   // volume of box 2
   volume = Box2.height * Box2.length * Box2.breadth;
   cout << "Volume of Box2: " << volume << endl;
   return 0;
}
```
Output:
```
Volume of Box1: 210
Volume of Box2: 1560
```

It is important to note that `private` and `protected` members can not be accessed directly using direct member access operator (.) as we'll see later on.

## Member Functions

A member function of a class is a **function that has its definition or its prototype within the class definition like any other variable.** It operates on any object of the class of which it is a member, and has access to all the members of a class for that object.

Let us take previously defined class to access the members of the class using a member function instead of directly accessing them:

```C++
class Box {
   public:
      double length;            // Length of a box
      double breadth;           // Breadth of a box
      double height;            // Height of a box
      double getVolume(void);   // Returns box volume
};
```

Member functions can be defined **within the class definition** or **separately using scope resolution operator '::'**, like so:

```C++
/* In box.h header file */
class Box {
   public:
        /* ... */
        double getVolume(void);   // Returns box volume
};
```

```C++
/* In box.cpp source file */
#include "box.h"

double Box::getVolume() {
    return length * breadth * height;
}
```

**OR**

```C++
class Box {
   public:
        /* ... */
        double getVolume(void) {    // Returns box volume
            return length * breadth * height;
        }
};
```

## Public vs Private vs Protected

The keyword `public`, `private`, `protected` determines the access attributes of the members of the class that follows it. 

```C++
class Object {
    public:
        int publicMember;
    private:
        int privateMember;
    protected:
        int protectedMember;
}
```

 * A `public` member is **accessible from anywhere outside the class** but within a program. You can set and get the value of public variables without any member.

 * A `private` member variable or function **cannot be accessed, or even viewed from outside the class**. Only the class and friend functions can access private members.

 * A `protected` member variable or function is very similar to a private member but it provided one additional benefit that they **can be accessed in child classes which are called derived classes**.

## Complete Class Example

To better illustrate what we have learnt so far, please go through the box example 

### box.h
```C++
class Box {
   public:
      double length;         // Length of a box
      double breadth;        // Breadth of a box
      double height;         // Height of a box

      // Member functions declaration
      double getVolume(void);
      void setLength( double len );
      void setBreadth( double bre );
      void setHeight( double hei );
};
```

### box.cpp
```C++
#include "box.h"

// Member functions definitions
double Box::getVolume(void) {
   return length * breadth * height;
}

void Box::setLength( double len ) {
   length = len;
}
void Box::setBreadth( double bre ) {
   breadth = bre;
}
void Box::setHeight( double hei ) {
   height = hei;
}

### main.cpp
// Main function for the program
int main() {
   Box Box1;                // Declare Box1 of type Box
   Box Box2;                // Declare Box2 of type Box
   double volume = 0.0;     // Store the volume of a box here
 
   // box 1 specification
   Box1.setLength(6.0); 
   Box1.setBreadth(7.0); 
   Box1.setHeight(5.0);

   // box 2 specification
   Box2.setLength(12.0); 
   Box2.setBreadth(13.0); 
   Box2.setHeight(10.0);

   // volume of box 1
   volume = Box1.getVolume();
   cout << "Volume of Box1 : " << volume <<endl;

   // volume of box 2
   volume = Box2.getVolume();
   cout << "Volume of Box2 : " << volume <<endl;
   return 0;
}
```