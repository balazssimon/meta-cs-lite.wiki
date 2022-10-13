## Result of a template

The Meta-Generator language allows precise control over the formatting of the result.

The following formatting rules apply to templates:

* Only lines with template outputs or expressions are written to the result.
* Empty lines are preserved.
* Lines that contain only statements are ignored in the result.
* When another template is called, the white space indentation before the calling expression is inserted before all the lines returned from the template.

The following example demonstrates these rules:

```
template FormattingExample()
  Red

  Green
  [SingleLine()]
  [ConditionalLines(false)]
end template

template SingleLine()
Blue
end template

template ConditionalLines(bool flag)
  [if (flag)]
  Yellow
  [else]
  Orange
    Black
  White
  [end if]
end template
```

The *FormattingExample()* template results in:

```
  Red

  Green
  Blue
    Orange
      Black
    White
```

## Single line mode

By default, separate lines in a template are written as separate lines to the result. However, this behavior can be overriden by the **@single-line** template output modifier keyword:

```
template SingleLine()
[@single-line]
  Blue,
  Green,
  Red
end template
```

The indentation is taken from the first template output or expression. So the result of the example above is:

```
  Blue,Green,Red
```

## Multi line mode

The default line separation mode can be restored by the **@multi-line** template output modifier keyword:

```
template SingleThenMultiLine()
[@single-line]
  Blue,
  Green,
  Red,
[@multi-line]
  Orange,
  Yellow,
  White
end template
```

The result of this example will be:

```
  Blue,Green,Red,
  Orange,
  Yellow,
  White
```

The template modifier keywords can be used anywhere, where C# expects statements. For example, in two branches of a conditional statement:

```
template GenerateEnum(string name, List<string> literals)
[if (literals.Count <= 3) @single-line else @multi-line end if]
enum [name]
{
  [foreach (var literal in literals)]
  [literal],
  [end foreach]
}
end template
```

If we call *GenerateEnum(name: "Colors", literals: new List<string>() { "Red", "Green", "Blue" })*, the result will be:

```
enum Colors { Red, Green, Blue, }
```

However, if we call *GenerateEnum(name: "Colors", literals: new List<string>() { "Red", "Green", "Blue", "Yellow" })*, the result will be:

```
enum Colors 
{
  Red,
  Green,
  Blue,
  Yellow,
}
```

## Separator

Usually, the extra comma at the end of the enum above is not desirable. It can be eliminated by using the **@separator** keyword in the **foreach** loop:

```
template GenerateEnum(string name, List<string> literals)
[if (literals.Count <= 3) @single-line else @multi-line end if]
enum [name]
{
  [foreach (var literal in literals) @separator ", "]
  [literal]
  [end foreach]
}
end template
```

Now the results for the previous two examples would be:

```
enum Colors { Red, Green, Blue }
```

and:

```
enum Colors 
{
  Red
  ,
  Green
  ,
  Blue
  ,
  Yellow
}
```

## Ignoring line ends

The problem now is that in the multi-line case the separators are on separate lines. This problem can be resolved by ignoring the line end after the literals. The **@skip-line-end** template output modifier keyword does exactly this:

```
template GenerateEnum(string name, List<string> literals)
[if (literals.Count <= 3) @single-line else @multi-line end if]
enum [name]
{
  [foreach (var literal in literals) @separator ", "]
  [literal][@skip-line-end]
  [end foreach]
}
end template
```

Now both examples will output the expected results:

```
enum Colors { Red, Green, Blue }
```

and:

```
enum Colors 
{
  Red,
  Green,
  Blue,
  Yellow
}
```
