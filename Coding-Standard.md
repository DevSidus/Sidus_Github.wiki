In order to improve the readability of the Sigma Autopilot code, please use the following coding standard. This page is based on the various coding style guides and modified according to the Sigma Autopilot needs.

# Names
## Variable and function names
Variable and function names are lower case with words separated by an underscore.
### Right:
```
float my_variable;
int my_function(int);
```
### Wrong:
```
float MyVariable;
int My_Function(int);
```

Functions that return a single physical value or variables that represent a physical value should be suffixed by the physical unit.
### Right:
```
uint16 get_angle_rad() { ... };
float distance_m;
```
### Wrong:
```
uint16 get_angle() { ... };
float distance;
```

Functions or variables that represent a value relative to a frame should be suffixed with the frame first, then with the physical unit (if any).
### Right:
```
uint16 get_distance_ned_cm() { ... };
float position_neu_mm;
```
### Wrong:
```
uint16 get_distance() { ... };
float position;
```

## Class names
Class names should capitalise each word and separate them using underscores.
### Right:
```
class My_Class { };
```
### Wrong:
```
class my_class { };
```

## Private members
Private members in classes should be prefixed with an underscore:
### Right:
```
class My_Class {
private:
    int _field;
};
```
### Wrong:
```
class My_Class {
private:
    int field;
};
```



# Indentation
## Spaces
Indent using 4 spaces everywhere. Do not use tabs.
### Right:
```
int my_function()
{
    return 0;
}
```
### Wrong:
```
int my_function()
{
  return 0;
}
```

## Case statements
The case label indentation is acceptable either when lined up with the switch or indented once.
### Right:
```
switch (condition) {
    case my_condition:
        my_function();
        break;
    case your_condition:
        your_function();
        break;
}
```
```
switch (condition) {
case my_condition:
    my_function();
    break;
case your_condition:
    your_function();
    break;
}
```
### Wrong:
```
switch (condition) {
case my_condition:
    my_function();
break;
case your_condition:
    your_function();
break;
}
```



# Spacing
## Unary operators
Do not place spaces around unary operators.
### Right:
```
i++;
```
### Wrong:
```
i ++ ;
```



## Control statements
Place spaces between control statements and their parentheses.
### Right:
```
if (condition) {
    my_function();
}
```
### Wrong:
```
if(condition) {
    my_function();
}
```
```
if (condition){
    my_function();
}
```



## Function calls
Do not place spaces between a function and its parentheses, or between a parenthesis and its content.
### Right:
```
my_function(n, 10);
```
### Wrong:
```
my_function (n, 10);
```
```
my_function(n, 10 );
```



# Line breaks
## Single statements
Each statement should get its own line.
### Right:
```
x++;
y++;
if (condition) {
    my_function();
}
```
### Wrong:
```
x++; y++;
if (condition) my_function();
```

## Else statement
An else statement should go on the same line as a preceding close brace.
### Right:
```
if (condition) {
    my_function();
} else {
    your_function();
}
```
### Wrong:
```
if (condition) {
    my_function();
}
else {
    your_function();
}
```



# Braces
## Control statements
Control statements (if, while, do, else) should always use braces around the statements.
### Right:
```
if (condition) {
    my_function();
} else {
    your_function();
}
```
### Wrong:
```
if (condition)
    my_function();
else
    your_function();
```

## Other braces
Place the open brace on the line preceding the code block; place the close brace on its own line.
### Right:
```
class My_Class {
    ...
};
for (int i = 0; i < 10; i++) {
    ...
}
```
### Wrong:
```
class My_Class
{
    ...
};
for (int i = 0; i < 10; i++)
{
    ...
}
```



# Header file rules
In order to allow header files to include other header files, all header files will be protected by adding a:
```
#ifndef __HEADER_FILE_NAME_H 
#define __HEADER_FILE_NAME_H 

   Header File Goes Here  

#endif  // __HEADER_FILE_NAME_H
```