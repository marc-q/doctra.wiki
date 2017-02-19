> :warning: Warning
>
>This page is currently under construction!

For each function place the following block above it and change it to fit your function.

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

## Example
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