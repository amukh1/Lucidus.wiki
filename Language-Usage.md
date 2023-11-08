# Basic Usage
## Functions

Declaring a function:
```c
dec <name>(<param>:<type>, <param>:<type>,<...>) -> <type>; // First Parameter, type of first parameter, second parameter, type of second parameter, etc, return type
```
For variable length declarations use ``...``:
```c
dec printf(fmt:char*, ...) -> int;
```
Written in C:
```c
int printf(char* fmt, ...);
```

Defining a function:
```c
def <name>(<param>:<type>, <param>:<type>,<...>) -> <type> {
<statement>
<...>
}
```
Ex.
```c
def main() -> int {
   return 0;
}
```
Written in C:
```c
int main() {
   return 0;
}
```

Calling a function:
```c
<name>(<param>:<type>, <param>:<type>,<...>)
```
Ex.
```c
printf("The quick brown %s jumped over the lazy %s %d times", "fox", "dog", 16);
```
In C:
```c
printf("The quick brown %s jumped over the lazy %s %d times", "fox", "dog", 16);
```
(Notice they are the same)

## Types
The 5 primitive types are ``int``, ``char``, ``bool``, ``float``, and ``void``.
```c
a:int;
b:char;
c:bool;
d:float;
e:void;
```
User defined types are ``structs``.
```c
struct <name> {
   <member>:<type>,
   <...>
};
```
Ex.
```c
struct Car {
   brand: char*,
   cost: int,
   miles: float
};
```

You can use struct names as if they were any other type:
```c
camaro:Car;
```

You can also specify a pointer type with a ``star``:
```c
camaro_p:Car*;
```

## Variables

You can declare a variable with its type like this:
```c
<name>:<type>;
```

To declare and define a variable with its type:
```c
<name>:<type> = <expr>;
```
You can also declare and define a type using type inference:
```c
<name> := <expr>;
```

## Reassignment and Pointers
Given an identifier, the pointer to that identifier is
```c
ptr <ID>
```
This an expression. 

To de reference a pointer, 
```c
*<expr>
```
This is also an expression.

Writing a variables name loads the variable, instead of giving the pointer. When reassigning, the compiler expects a pointer.
```c
<expr> = <expr>;
``` 
Notice <expr> (1) must be a pointer.
```c
x:int = 3;
y:int* = ptr x;

printf("%d\n", *x);
(ptr x) = 4;
printf("%d\n", *x);
y = 5;
printf("%d\n", *x);
```
```
3
4
5
```

# High Level Constructs
## Structures (Structs)
A structure is a user defined type with members. You can define a structure like this.

```c
struct <name> {
    <member>:<type>,
    <...>
}
```

As an example:
```c
struct Car {
    make: char*,
    model: char*,
    mileage: int,
    cost: int
};
```

Structs can be treated as regular types.
```c
Camaro:Car;
```

You can access members of the struct with a dot notation.
```c
<struct>.<member>
```
```c
Camaro.brand
```

Retriving a member of a function returns the ***pointer*** rather than the explicit value.
```c
// incorrect
*Camaro.brand = "Chevvy";
// correct
Camaro.brand = "Chevvy";

// incorrect
printf("%s\n", Camaro.brand);
// correct
printf("%s\n", *Camaro.brand);
```