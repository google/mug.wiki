Java String parsing has conventionally relied on regex for almost all ad-hoc string parsing, unless the syntax is either specialized enough to come with a dedicated parser (like email addresses, urls), or trivial enough to be handled by primitive string methods like `s.startsWith("//")`.

Regex is powerful but often not very readable:

* Special characters make the expression dense.
* Escaping literal characters like `\\\\` hurts readability.
* One line of text with crowded sub-patterns.
* The `.` special character doesn't match `\n` by default, which may be surprising if you are dealing with free text string.

The JDK regex API is also verbose when you need to extract some captured sub-patterns.

The [`StringFormat`](https://google.github.io/mug/apidocs/com/google/mu/util/StringFormat.html) class offers an easy-to-read and easy-to-use API.

For example, if you have a string that looks like `"breakpoint: {line=123, color=red}"` to record the line of a breakpoint and the color, you can easily parse the line and color out as in:

```java
new StringFormat("breakpoint: {line={line}, color={color}}")
    .parse(breakpointLine, (line, color) -> ...);
```

Furthermore, if you have multiple lines of texts and some lines may include such breakpoint specs, you can parse them all out using the [`scan()`](https://google.github.io/mug/apidocs/com/google/mu/util/StringFormat.html#scan(java.lang.String,java.util.function.BiFunction)) method:

```java
List<Breakpoint> breakpoints =
    new StringFormat("breakpoint: {line={line}, color={color}}")
        .scan(inputString, Breakpoint::new)
        .collect(toList());
``` 

Both the `parse()` and `scan()` methods have overloads that support from 1 to 6 placeholders.

You can also post-filter to ignore matches that don't satisfy a post-condition. For example, if you want to ignore invalid breakpoint specs, just return null for the invalid matches:

```java
List<Breakpoint> breakpoints =
    new StringFormat("breakpoint: {line={line}, color={color}}")
        .scan(
            inputString,
            (line, color) ->
                isNumeric(line) && isValidColor(color) ? new Breakpoint(line, color) : null)
        .collect(toList());
``` 


