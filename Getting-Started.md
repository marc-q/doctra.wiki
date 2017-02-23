In order to use Doctra for documenting your code, you must follow the rules described on this page.

##Documenting Functions
To add a function to the documentation, insert the following text above the function and change it to the details of your function.
```C
/**
 * function()
 * @arg1 - Argument1
 * @arg2 - Argument2
 *
 * A simple function description.
 *
 * Return: A simple description of the return value.
 */
```
###Example
```C
/**
 * adder()
 * @a - First number.
 * @b - Second number.
 *
 * A simple adding function.
 *
 * Return: The result of adding b to a.
 */
int
adder (int a, int b)
{
  return a + b;
}
```

To get the documentation for the file above, use the following command.

```SH
$ ./doctra test.c test.md
```

After the command finishes, there should be another file named test.md.
This file contains the documentation in github markdown format.