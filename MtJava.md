MtJava(Mr.Toad Java extension) - part of toadlib, contains java functions, collections and outher.

## Primitives

Primitives - byte, short, int, long, float, double, boolean, char.
String is not a primitive, but is included here for convenience.

**Functions:**

- 'To' / 'ToBi' function  
```java
@FunctionalInterface
public interface ToShortFunction<T> {
    //Get short by 'T' obj
    short applyAsShort(T value);
}
``` 
- 'From' or 'Function' / 'BiFucntion' function

```java
@FunctionalInterface
public interface FloatFunction<R> {
    //Get 'R' using float 
    R apply(float value);
}
```

- Supplier 
```java
@FunctionalInterface
public interface StringSupplier {
    // Get value in a functional style
    String getAsString();
}
```
- Predicate / BiPredicate
```java
@FunctionalInterface
public interface StringBiPredicate {
    // Predicate / BiPredicate - tester
    boolean test(String s, String s2);
}
```
- Consumer
```java
@FunctionalInterface
public interface StringConsumer {

    // Accpet the action target
    void accept(String s);
    
    // And then...
    default StringConsumer andThen(StringConsumer after) {
        Preconditions.checkNotNull(after);
        return s -> {
            this.accept(s);
            after.accept(s);
        };
    }

}
```

**Pairs/Triplets/Quadruplets:**

Basic interpreting tri, quad, pair for primitives.

## Collections

Queues, Sets and Lists.
Executable collections - store `Runnable` and run them one by one via their own `run`

## Concurrent

**Atomic values:**
- Byte
- Byte array
- Float 
- Float array

**Concurrents**

```java
    public static void shutdownUncommon() {
        Util.shutdownExecutors();
        shutdownService(IO); //Shutdown vanilla Background, IO and MTIO pools
    }
    
    //setup uncaught
    public static void uncaught(Thread pool, Throwable tr) {
        Util.pauseInIde(tr);
        if (tr instanceof CompletionException) {
            tr = tr.getCause();
        }

        if (tr instanceof ReportedException) {
            Bootstrap.realStdoutPrintln(((ReportedException)tr).getReport().getFriendlyReport());
            System.exit(-1);
        }

        ToadLib.LOGGER.error("Caught exception in thread '{}'", pool, tr);
    }
 
    //shutdown
    public static void shutdownService(ExecutorService service) {
        service.shutdown();

        boolean flag;
        try {
            flag = service.awaitTermination(3L, TimeUnit.SECONDS);
        } catch (InterruptedException interruptedexception) {
            flag = false;
        }

        if (!flag) {
            service.shutdownNow();
        }
    }

```

