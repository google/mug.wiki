String manipulation (matching, extraction, splitting, removals, replacements etc.) in Java traditionally resorts to 2 approaches.

For the simplest cases (such as taking the part before, after a delimiter, or between two delimiters), it takes a `input.indexOf(myChar)` and then a `input.substring(startIndex, endIndex)` call. Along the way some remember to check the index being `-1` and some just feel lucky and not bother.

For anything more, there's regex.

But regex in Java is in a sad state:

* Its [recursive backtracking implementation](https://swtch.com/%7Ersc/regexp/regexp1.html) suffers worst-case exponential time complexity. See the [StackOverflow outage](https://stackstatus.tumblr.com/post/147710624694/outage-postmortem-july-20-2016).
* Regex patterns tend to be cryptic to read, especially in Java where you need to scape `\`, which then requires `\\` for any regex escape.

Is it that bad, you ask?

No. because ***you don't really need regex as you may have thought!***

Imagine you need to find the ChromeOS version from the device model number that looks like `"Linux,CrOS,eve|x86_64,EVE D6B-A6B-C4C-F8N-P8A-A36|10863.0.0"`. In summary, the device model string is in the format of `{OS}|{hardware}|{OS-version}`.

Being a regex wizard, you may come up with the regex pattern like `"^\\w+,CrOS,[^|]+\\|[^|]+\\|([0-9\\.]+)"`. But it's not quite easy to read is it (at least to the regex muggles)?

Or, just don't use regex:

```java {.good}
int version = new StringFormat("{...},CrOS,{...}|{hardward}|{version}")
    .parseOrThrow(deviceModel, (hardware, v) -> Integer.parseInt(v));
```

* The `{hardware}`, `{version}` syntax are a placeholders captured by the lambda.
* `{...}` is a wildcard that matches but isn't captured by the lambda.
* All other characters (comma, `|`) are literal.

Another example: let's say you are scanning production debug log and want to find the exception class names from messages like `Caused by: com.mycompany.myproject.FooException: ...`, why bother with regex when you can easily do:

```java {.good}
List<String> causalExceptionTypes =
    new StringFormat("Caused by: {exception_type}:")
        .scan(logLine, exceptionType -> exceptionType)
        .collect(toList());
```

?

The code is intuitive to read. And `StringFormat` does *zero* backtracking.

By the way for the simplest cases like finding the part before/after/between, don't use `indexOf()`. Use either `StringForamt` like:

```java {.good}
new StringFormat("'{quoted}'").scan(input, quoted -> quoted);
```


Or `Substring` like:

```java {.good}
Substring.between('\'', '\'').repeatedly().from(input);
```

In the past 5 years, I've never needed to use regex once. `StringFormat` + `Substring` + `CharMatcher` give me all I've needed.
