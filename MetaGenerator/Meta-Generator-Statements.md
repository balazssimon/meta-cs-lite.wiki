Expessions and variable declarations in the Meta-Generator language have the same syntax as in C#. However, for readability reasons, control statements are different: the curly braces of code blocks should be omitted, and the statements must end with the **end** keyword followed by the starting keyword of the control statement. For example: **foreach - end foreach**, **if - end if**.

The Meta-Generator language supports the following control statements:
* if
* switch
* foreach
* for
* while

## if statement

The **if** control statement allows conditional execution. An **if** statement has the following syntax within templates:

```
  [if (condition1)]
    // ...
  [else if (condition2)]
    // ...
  [else if (condition3)]
    // ...
  [else]
    // ...
  [end if]
```

The **else if** and **else** branches are optional, but the whole **if** statement must be closed with **end if**. The curly braces of C# are replaced with these constructs to provide better readability.

The following example shows how the **if** control statement can be used in templates:

```
template IfT1(int a, string msg)
  [if (a > 0)]
positive
  [else if (a < 0)]
negative
  [else]
[msg]
  [end if]
end template

template IfT2()
  [IfT1(1, "hello")]
  [IfT1(-1, "hello")]
  [IfT1(0, "hello")]
end template
```

The output of the *IfT2()* template is:

```
  positive
  negative
  hello
```

## for statement

For statements are for iterating through values.

The following examples show how the *for* control statement can be used in templates:
```
template ForT1()
	[for (int i = 0; i < 5; ++i)]
[i]
	[end for]
end template
```

Separators can be defined between the elements, for example:
```
template ForT1()
	[for (int i = 0; i < 5; ++i) separator ", "][i][end for]
end template
```


## foreach statement

For-each statements are for iterating through values.

The following examples show how the *foreach* control statement can be used in templates:
```
template ForEachT1()
	[foreach (var item in items)]
[item]
	[end foreach]
end template
```

Separators can be defined between the elements, for example:
```
template ForEachT1()
	[foreach (var item in items) separator ", "][item][end foreach]
end template
```

## while statement

While statements are for iterating as long as a condition is true.

The following examples show how the *while* control statement can be used in templates:
```
template WhileT1()
	[int n = 0]
	[while (n < 5)]
[n++]
	[end while]
end template
```

Separators can be defined between the elements, for example:
```
template WhileT1()
	[int n = 0]
	[while (n < 5) separator ", "][n++][end while]
end template
```
