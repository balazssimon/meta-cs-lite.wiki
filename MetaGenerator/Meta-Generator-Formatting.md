The Meta-Generator language allows precise control over the formatting of the output.

The following formatting rules apply to templates:

* Only lines with template outputs or expressions are written to the output.
* Empty lines are preserved.
* Lines that contain only statements are ignored in the output.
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

The *FormattingExample()* template outputs:

```
  Red

  Green
  Blue
    Orange
      Black
    White
```

By writing the 