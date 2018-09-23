In order to improve the readability of the SigmaPilot code, please use the following styles.

# Case
Variables and function names are lower case with words separated by an underscore.
### Right:
```
yaw_angle
```
### Wrong:
```
YawAngle
```



# Indentation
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
Each statement should get its own line except in method implementations in header files which may (or may not be) on a single lines.
### Right:
```
x++;
y++;
if (condition) {
    foo();
}
```
### Wrong:
```
x++; y++;
if (condition) foo();
```

## Else statement
An else statement should go on the same line as a preceding close brace.
### Right:
```
if (condition) {
    foo();
} else {
    bar();
}
```
### Wrong:
```
if (condition) {
    foo();
}
else {
    bar();
}
```