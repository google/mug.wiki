## Why Substring?

Substring is a fluent API to define substring patterns. But why? Don't we have regex?

We believe there is a considerable gap between the trivial string operations such as `String.trim()` and the complex regex logic.

Often times, we have to roll our own substring logic with `indexOf()`, `lastIndexOf()`, `startsWith()` etc. followed by index arithmetic. Consider the following example where I need to strip a prefix from a string:

```java
if (url.startsWith("https://")) {
  url = url.substring(8);
}
```
I'll always need to be careful with the indexing to avoid off-by-one bugs. And the code is not self-evidently correct.

Or I may need to find the domain name and user id from an email address:

```java
int index = email.indexOf('@');
String user = email.substring(0, index);
String host = email.substring(index + 1);
```
Is this correct? Did the author forget about checking whether `index` is negative? Or the author intended for the code to fail because the email string is expected to always include the '@' character?

And how about finding the book shelf name from a uri that looks like "//*.googleapis.com/shelves/shelf1/books/book2"?

```java
int startIndex = uri.indexOf("/shelves/") + 9;
int endIndex = uri.indexOf("/", startIndex);
String shelf = uri.substring(startIndex, endIndex);
```
Again, this code fails to check error conditions and uses magic number in its index arithmetic.

Some of these could have used regex to solve, like the last one, but regex patterns sometimes can be cryptic and easy to get wrong. It's not very efficient either.


## How does Substring help?

Substring tries to fill the gap between trivial string operation and regex. Let regex handle the real complex patterns, but use a readable, efficient and portable API for the majority of substring finding problems with simple or moderate complexity.

For the above examples, Substring makes the code self-evident and hard to do wrong:
```java
// strip https:// if it exists
Substring.prefix("https://").removeFrom(url);

// find user name and domain from email adddress
Substring.first('@').split(email).map((user, domain) -> ...);

// Find the shelf name
Substring.between(first("/shelves/"), first("/")).from(uri);
```

Or to remove any arbitrary scheme (be it "http://", "https://", "chrome://") from a url:
```java
Substring.upToIncluding(first("://")).removeFrom(url);
```

Or to remove line comments starting with "//":
```java
Substring.first("//").toEnd().removeFrom(line);
```

Unlike Guava `CharMatcher`, Substring is position-aware. `CharMatcher.is('?').removeFrom(s)` will remove all occurrences of '?', but `Substring.first('?').removeFrom(s)` only removes the first occurrence.

If you need to find, remove or replace all occurrences, you'll need to use the `iterateIn()`, `removeAll()`, `replaceAll()` APIs to explicitly ask for the iterative application of the substring pattern throughout the input string.

## More Advanced Usage Patterns

Substring API can also use regex Pattern. For example, if we want to strictly find a "\<id:\d+\>" tag, where the id after the "id:" must be numbers, you can do:

```java
Substring.first(Pattern.compile("<id:\\d+>"));
```

And if you are trying to find the cotents between the \<id:...\> and \</id\> tags, you can do:

```java
Stream<String> idContents = Substring.between(first(Pattern.compile("<id:\\d+>")), first("</id>"))
    .iterateIn("this is doc with <id:1>foo</id> and <id:2>bar</id>");
  // will return [foo, bar]
```

The following example composes `delimit()` with `split()` to parse HTTP query string where the query parameters are delimited by the "&" character, and the query names and values are separated by "=" (not to be used by production-critical HTTP server):
```java
import static com.google.mu.util.stream.MoreStreams.flatMapping;

ImmutableListMultimap<String, String> queryParams = first('&')
    .delimit("who=Amy&when=Yesterday&what=Game&what=Fun")
    .map(first('=')::split)
    .collect(flatMapping(BiOptional::stream, toImmutableSetMultimap()));
  // will return {who: Amy, when: Yesterday, what: Game, what: fun}
```
