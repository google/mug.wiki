## What?

There are plenty of parsers out there. Heck, JDK has `DateTimeFormatter`. Who needs yet another parser, right?

Right! It's insane to build a *standalone* Java DateTime parser when `DateTimeFormatter` works fine.

But that doesn't mean we can't improve it.

## Why?

What's to improve? 

Yesterday I was using BigQuery to query some dates from a table. BigQuery by default displays all time in UTC, which is annoying so I wanted to use `format_timetamp(period_timestamp, 'America/Los_Angeles')` so that I don't have to translate the timestamps in my head (I suck).

But nope. BigQuery didn't like me being so amateur. After some googling, I finally learned that BigQuery wanted me to use the `%c` format specifier. Oh well. I guess I had tried to learn that maybe 13 times in the past? Just can't keep that in my head.

"But that's BigQuery. Not Java", you say.

You are absolutely right. But Java's isn't much better. It's happened to me a few times when I was looking at some datetime strings, such as `Tue, 10 Jun 2008 11:05:30 America/New_York`. They were either from a csv file I'm trying to load and parse or like an example string given by an API document. And each time I'd scratch my head and wonder: "What format string should I use?".

I did figure out, with enough javadoc reading and trial and error. And honestly, when I had to do the same thing in C++, it's even worse.

But you see the problem? If human eyes can look at a datetime string and immediately understand what it means, with no ambiguity, without anyone giving me the hint "friendly spoiler: that string format is 'EEE, d MMM yyyy HH:mm:ss zzz'", why can't the Java code do the same? It's not 1990 anymore!

## Prior arts


