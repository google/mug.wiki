This class is not a "Swiss Army Knife" library like regex. But it's a lot simpler to use and produces more readable code for simple yet mundane string manipullation tasks.

Without explanation, see if you can intuitively guess what the following code does?

```java
Optional<LogFile> log =
    new StringFormat("/home/{usr}/log/{year}/{month}/{day}/job-{shard_id}.log")
        .parse(
            logFileName,
            (usr, year, month, day, shardId) ->
                LogFile.builder()
                   .setUser(usr)
                   .setDate(parseInt(year), parseInt(month), parseInt(day))
                   .setShard(shardId)
                   .build());
```

Yeah just trust your intuitition, it does exactly what it looks like doing!


Besides parsing, the API supports the `format()` method so you can round-trip between string and the object:

```java
String logFileName = logFileFormat.format(user(), year(), month(), day(), shardId());
```

Another useful API is `scan()`, which allows extracting the same pattern repeatedly from the input string. 

For example:

```java
new StringFormat("[{time}: {count}]")
    .scan("[10:01: 100], [10:02: 300], [11:00: 0]", (time, count) -> ...)
    .collect(toList());
```
