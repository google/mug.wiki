
# Once Upon a Time

No, this week, I ran into an interesting discussion: let's say we have a `List<Project>` owned by a company, and the `Project` class has signature like:

```java
class Project {
  abstract Range<Instant> timeWindow();
  abstract ImmutableSet<Contributor> contributors();
}
```

How do I create an `ImmutableRangeMap<Instant, Set<Contributor>>` to account for all the contributors during each time window? Note that projects can have overlapping time windows, and contributors could work on multiple projects at the same time.

At first I thought I'd use the [toImmutableRangeMap()](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/collect/ImmutableRangeMap.html#toImmutableRangeMap(java.util.function.Function,java.util.function.Function)) collector, as in:

```java
projects.stream()
    .collect(toImmutableRangeMap(Project::timeWindow, p -> Project::contributors));
```
Voila, done, right?

But no, my colleague pointed out that `toImmutableRangeMap()` does _not_ allow overlapping ranges. It wants all input time windows to be disjoint.

Luckily, `TreeRangeMap` has a [merge()](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/collect/TreeRangeMap.html#merge(com.google.common.collect.Range,V,java.util.function.BiFunction)) method that already does the heavylifting: finds overlapping and splits the ranges, and then merge the values mapped to the overlapping subrange. 

With some effort, I created a [toImmutableRange(mergerFunction)](https://google.github.io/mug/apidocs/com/google/mu/util/stream/GuavaCollectors.html#toImmutableRangeMap(java.util.function.BinaryOperator)) collector on top of the `merge()` function.

But here goes the interesting part: how do I merge the `Set<Contributor>`?

# 


has a `timeWindow()` that returns `Range<Instant>`, and then  I'm playing with Guava's [RangeMap](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/collect/RangeMap.html), and an internal discussion taught me that the 