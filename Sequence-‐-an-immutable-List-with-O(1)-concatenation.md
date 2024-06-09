
## Once upon a time

No, this week, I ran into an interesting discussion: let's say we have a `List<Project>` owned by a company, and the `Project` class has signature like:

```java
class Project {
  abstract Range<LocalDate> timeWindow();
  abstract ImmutableSet<Contributor> contributors();
}
```

How do I create an `ImmutableRangeMap<LocalDate, Set<Contributor>>` to account for all the contributors during each time window? Note that projects can have overlapping time windows, and contributors could work on multiple projects at the same time.

So for projects like:

```
projects = [{
  timeWindow: [10/01..10/30]
  contributors: [Aragon, Ciri, Sansa]
},
p2 {
  timeWindow: [10/15..11/15]
  contributors: [Albus, Aragon, Dean]
}]
```

I want the result to be:

```
[10/01..10/15): [Aragon, Ciri, Sansa]
[10/15..10/30]: [Albus, Aragon, Ciri, Dean, Sansa]
(10/30..11/15]: [Albus, Aragon, Dean] 
```

At first I thought to use the [toImmutableRangeMap()](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/collect/ImmutableRangeMap.html#toImmutableRangeMap(java.util.function.Function,java.util.function.Function)) collector, as in:

```java
projects.stream()
    .collect(toImmutableRangeMap(Project::timeWindow, p -> Project::contributors));
```
Voila, done, right?

But no, my colleague pointed out that `toImmutableRangeMap()` does _not_ allow overlapping ranges. It wants all input time windows to be disjoint.

## `RangeMap` is your friend

Luckily, `TreeRangeMap` has a [merge()](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/collect/TreeRangeMap.html#merge(com.google.common.collect.Range,V,java.util.function.BiFunction)) method that already does the heavylifting: finds overlapping and splits the ranges, and then merge the values mapped to the overlapping subrange. 

With some effort, I created a [toImmutableRangeMap(merger)](https://google.github.io/mug/apidocs/com/google/mu/util/stream/GuavaCollectors.html#toImmutableRangeMap(java.util.function.BinaryOperator)) `BiCollector` on top of the `merge()` function.

So if what I needed is just to count the number of contributors, I could have done:

```java
import static ...BiStream.biStream;

ImmutableRangeMap<LocalDate, Integer> contributorCounts =
    biStream(projects)
        .mapKeys(Project::timeWindow)
        .mapValues(project -> project.contributors().size())
        .collect(toImmutableRangeMap(Integer::sum));
```

(It'll double count the duplicate contributors though)

Anyhoo, here goes the interesting part: how do I merge the `Set<Contributor>`?

## Quadratic runtime

I could merge two `Set`s naively:

```java
import com.google.common.collect.Sets;

ImmutableRangeMap<LocalDate, ImmutableSet<Contributor>> contributorsTimeline =
    biStream(projects)
        .mapKeys(Project::timeWindow)
        .mapValues(project -> project.contributors())
        .collect(toImmutableRangeMap((set1, set2) -> Sets.union(set1, set2).immutableCopy()));
```

The gotcha is that each time a range is split, the overlapped range will need to merge the two original sets into one, which is `O(n)` where n is the number of contributors from the two overlapping ranges. If we are unlucky, we can get into the situation where a time window is repetitively discovered to overlap with another time window, and we keep copying and copying over again. The time complexity is quadratic.

## Stack overflow

Could I remove the `.immutableCopy()`? `Sets.union()` returns a view that takes constant time so we should be good?

Well, not really. We don't know how many times range split will happen, a `Set` can be unioned, then unioned again for unknown times. In the worst case, we'd create a union-of-union N levels deep. If N is a large number, we'll stack overflow when we try to access the final `SetView`!

The same will happen if for example I use `Iterables.concat()`. The [Stream.concat()](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/stream/Stream.html#concat(java.util.stream.Stream,java.util.stream.Stream)) javadoc discusses this problem.

## `Sequence`

I slept on this problem for about two days for an idea to come to me: can we use something like Haskell's `List`? 

Tl;dr, Haskell's List is like `LinkedList` except it's immutable. So given a list of `[2, 3]`, you can `cons` the number 1 onto the list to get a new instance of `[1, 2, 3]`. Under the hood it's as simple as creating a new object with the internal `tail` pointer pointing to the old `[2, 3]` list.

If I can do this, each time range split happens, I only need to pay O(1) cost. The resulting object is probably less efficient to access than `ArrayList` or Guava's `ImmutableList` because of all the pointers and indirections. But that's okay. When all the range splits are done, I can perform a final copy into `ImmutableList`, which is O(n).

The only problem? Haskell's `cons` only allows to add one element. While when a range split happens, I have two `List<Contributor>` to concatenate. And I don't want to cons every element from one list, because then I'm getting back to quadratic.

To support `concat(List, List)`, I decided to use a binary tree to represent the List's state:

```java
class Tree<T> {
  final T value;
  final Tree<T> left;
  final Tree<T> right;

  Tree(T value, Tree<T> left, Tree<T> right) {...}
}
```


