# MtJava

> Link : lib/mtjava/...

MtJava(Mr.Toad Java extension) - part of toadlib, contains java functions, collections and outher.

## Primitives

> Link : lib/mtjava/"a primitive"/...

Primitives - byte, short, int, long, float, double, boolean, char.
String is not a primitive, but is included here for convenience.

**Functions:**
> Link : lib/mtjava/"a primitive"/func

- 'To' / 'ToBi' function  
```
@FunctionalInterface
public interface ToShortFunction<T> {
    //Get short by 'T' obj
    short applyAsShort(T value);
}
``` 
- 'From' or 'Function' / 'BiFucntion' function

```
@FunctionalInterface
public interface FloatFunction<R> {
    //Get 'R' using float 
    R apply(float value);
}
```

- Supplier 
```
@FunctionalInterface
public interface StringSupplier {
    // Get value in a functional style
    String getAsString();
}
```
- Predicate / BiPredicate
```
@FunctionalInterface
public interface StringBiPredicate {
    // Predicate / BiPredicate - tester
    boolean test(String s, String s2);
}
```
- Consumer
```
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

> Link : lib/mtjava/"a primitive"
> Link : lib/mtjava/util/'quad or triplet or quadruplet'/primitive

Basic interpreting tri, quad, pair for primitives.

## Collections

Queues, Sets and Lists.

## Concurrent

**Atomic values:**
- Byte
- Byte array
- Float 
- Float array