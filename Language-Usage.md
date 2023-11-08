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

