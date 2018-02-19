### Naming
- Function names should use underscores between the name, in all lower case. Example: `my_function`
- Variable names should use underscores between the name, Pascal Capitalized. Example: `My_Variable` 
- Function and variable names should describe it's use. Generic names should be avoided, except for `for` loops, where variables like `x`, `y`, and `i` are allowed as long as it's apparent what it's being used for.
### Spacing
- Spaces should exist between function call parameters. 
- 4 spaces should be used.
- Function opening braces are on the same line as the definition.

### Example
```C
void my_function(int Some_Data, int More_Data) {
    return some_math_function(Some_Data + More_Data);
}
```