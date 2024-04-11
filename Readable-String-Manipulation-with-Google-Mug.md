This library provides easy-to-read string manipulation utils. Some examples:

## Match and Extract

```java {.good}
new StringFormat("/{user}-home/{year}/{month}/{day}")
    .parse(path, (user, year, month, day) -> ...);
```

## Scan and Collect

```java {.good}
String input = "I have [k1:v1] and [k2:v2] etc.";
// Returns Map.of("k1", "v1", "k2", "v2")
Map<String, String> keyValues =
    new StringFormat("[{key}:{value}]")
        .scanAndCollectFrom(input, Collectors::toMap);
```

## Replace

```java {.good}
// replace file extension name
Substring.last('.').toEnd().replaceFrom(filename, ".yaml");
```

## Remove

```java {.good}
// remove the scheme from a url
Substring.upToIncluding(first("://")).removeFrom(url);
```

## Parse a date time string (no pattern string required)

```java {.good}
// Parse the datetime string read from a file
List<String> lines = readLinesFromTestFile(...);
StringFormat lineFormat =
    new StringFormat("{time}, {event_id}, {event_type}");
var results = lines.stream()
    .map(line ->
        lineFormat.parseOrThrow(line, (time, id, type) -> {
          ZonedDateTime dateTime = DateTimeFormats.parseZonedDateTime(time);
          ...
        }))
    .collect(toList());
```

See [javadoc](https://google.github.io/mug/apidocs/com/google/mu/util/package-summary.html) for details. 

Mug is a general purpose library. Omitted, but other useful utils include [BiStream](https://github.com/google/mug/wiki/BiStream-Explained) for streaming pairs, [Optionals](https://github.com/google/mug?tab=readme-ov-file#optionals), [String Templating](https://github.com/google/mug/wiki/String-Templating), simplified [structured concurrency](https://github.com/google/mug/wiki/StructuredConcurrency-Explained) etc.