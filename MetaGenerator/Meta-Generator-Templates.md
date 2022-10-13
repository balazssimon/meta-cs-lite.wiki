## Templates

The most important part of the Meta-Generator language is a template. Templates define what the generator outputs when it is executed.

A template is translated to a C# function which returns a string. This string represents the output result of the template. It can be written to a file or can be embedded in another template.

The following example shows how a generator is defined with a simple Hello World template (*HelloGenerator.mgen* file):

```
namespace MGenTutorial

generator HelloGenerator

template SayHello(string name)
Hello, [name]!
end template
```

A template can have parameters, like any function in C#. The syntax of the parameter list is the same as in C#.

The code between the control characters (square brackets in the example above) is used for controlling the output. In the example above, the value of the *name* parameter will be inserted in place of the *[name]* expression. Everything outside of control characters is printed directly to the output.

This is how the generator can be called from C#:

```csharp
namespace MGenTutorial
{
    class Program
    {
        static void Main(string[] args)
        {
            HelloGenerator generator = new HelloGenerator();
            string output = generator.SayHello("World");
            Console.WriteLine(output);
        }
    }
}
```

This program will output:

```
Hello, World!
```

The code above works, because the *HelloGenerator.mgen* generator file above is translated to a C# code called *HelloGenerator.cs* similar to the following:
```csharp
namespace MGenTutorial
{
	public partial class HelloGenerator
	{
		public string SayHello(string name)
        {
			// C# code translated from the SayHello template
		}
	}
}
```

## Control characters

Expressions and statements inside a template must be enclosed between control characters. Everything outside the control characters are written directly to the output.

The default control characters are square brackets:

```
template SayHello(string name)
Hello, [name]!
end template
```

Sometimes the square brackets collide with the output language, and in that case, they have to be escaped. For example:

```
template GenerateCSharpArray(string itemType)
[itemType]["[]"]
end template
```

Here we generate the square brackets to the output as a string expression *"[]"*.

The square bracket control characters can be overriden with custom characters using the **control** keyword. The first special character sequence after the keyword is the opening control character sequence, while the second special character sequence after the keyword is the closing control character sequence.

For example:

```
control {{ }}

template GenerateCSharpArray(string itemType)
{{itemType}}[]
end template
```

Now the square brackets are part of the output, and they do not have to be escaped.

The special guillemets (quotation) characters of [Xtend](https://www.eclipse.org/xtend/documentation/203_xtend_expressions.html#templates) can also be used if **quots** is specified after the **control** keyword:

```
control quots

template GenerateCSharpArray(string itemType)
«itemType»[]
end template
```

Control characters can be specified at the beginning of the file, and they can also be switched between templates:

```
namespace MGenTutorial

generator HelloGenerator

control quots

template GenerateCSharpArray(string itemType)
«itemType»[]
end template

control [ ]

template GenerateHtml(string title)
<html>
  <h1>[title]</h1>
</html>
end template
```

## Template body

The body of a template can contain the following parts:

* **Template output:** everything outside the control characters
* **Template expression:** a C# expression enclosed within control characters
* **Template statement:** a C# statement enclosed within control characters

Only template outputs and template expressions are written to the output. Template statements control what should be written and when (e.g. using conditional or loop statements).

For example:

```
1:template ConditionalLines(bool flag, string color)
2:  [if (flag)]
3:  Yellow
4:  [else]
5:  Orange
6:    [color]
7:  White
8:  [end if]
9:end template
```

In this example, lines 1 and 9 enclose the template itself. Lines 3, 5 and 7 are template outputs. Lines 2, 4 and 8 are template statements, and these lines form an if-else statement in C#. Line 6 is a template expression, and the value of the *color* parameter will be printed out in place of the expression.

If we call the template as *ConditionalLines(flag: false, color: "Black")*, the result will be:

```
  Orange
    Black
  White
```
