# The Iteration class converts recursive algorithms into iterative streams.

Have you ever needed to create iterators (or streams) for recursive algorithms such as in-order, post-order traversal of binary trees? Maybe to make the algorithm lazy, flexible, or to avoid stackoverflow error when the tree depth can be large?

If you have, you'll know that it's feasible but requires some careful Deque manipulation to get it right. The code will also tend to be less than intuitive.

The Iteration class attempts to solve this kind of problem in a generic way.

For example, if you have a post-order binary tree traversal code that looks like this:
```java
void printNodesInPostOrder(Tree<N> tree) {
  if (tree.left != null) {
    printNodesInPostOrder(tree.left);
  }
  if (tree.right != null) {
    printNodesInPostOrder(tree.right);
  }
  println(tree.node);
}
```

It's simple but not very flexible. Using Iteration, you can trivially turn it into a Stream of nodes. All you have to do is to wrap the recursion calls in a `yield()`, and then replace the `println()` with `yield()`:
```java
class PostOrder extends Iteration<N> {
  void postOrder(Tree<N> tree) {
    if (tree.left != null) {
      yield(() -> postOrder(tree.left);
    }
    if (tree.right != null) {
      yield(() -> postOrder(tree.right);
    }
    yield(tree.node);
  }
}
Stream<N> postOrder = new PostOrder().iterate();
```

The generated `postOrder` stream is fully lazy.