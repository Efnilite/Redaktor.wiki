# Getting Async Results

Asynchronous data getting is a mess, since it involves multithreading, and nobody likes that.
Example
```java
List<Something> list = new ArrayList<>();
list = new AsyncDataGetter().getReturns(); // sets list on a different thread
return list;
```
This will return null. Why? Because the `AsyncDataGetter` runs async, and that is on another thread. When you retrieve data on a thread, it freezes for a very small amount of time to make sure that e.g. `list` is a value.

But Java has blessed us with a way to prevent async data not returning in time, since it's on another thread. That's what CompletableFuture is for. I created my own version to make it a bit easier for you to return async things. This class is called AsyncFuture. This works by 'freezing' the `AsyncFuture#get()` method until the value is retrieved.

You can use it as follows:

```java
AsyncFuture<List<Block>> future = new AsyncFuture<>(); // creates a new asyncfuture
new AsyncBlockGetter(pos1, pos2, blocks -> { // gets blocks async (one of the few async things allowed in minecraft)
    future.complete(blocks); // blocks is the result of the async block get 
                             // (so it's basically a list of the blocks from pos1 to pos2). 
                             // #complete(T) is the method that returns what has asynchronously been retrieved.
});
return future.get(); // returns the result given in #complete(T)
```

View the class here: https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/util/AsyncFuture.java