## Vectors
A vector is a directed line segment.

In MtJava it exists in 3 numerical dimensions:
- Integer
- Float
- Double

Maximum number of measurements - 4
Vector null - Vec0 + number(For use vector null use Vec0.INSTANCE)

Let's look at the possibilities using `DoubleVec<Self>` as an example.

**Change:**

- `@CanIgnoreReturnValue S set(S other);` - sets the values.
- `@CanIgnoreReturnValue S add(S other);` - summarizes the vectors.
- `@CanIgnoreReturnValue S sub(S other);` - “Trims” the values of the vector.
- `@CanIgnoreReturnValue S mul(S other);` - multiplies the vector.
- `@CanIgnoreReturnValue S scale(double scalar);` - multiplies a vector by a scalar

```
    @CanIgnoreReturnValue //Invert vector
    default S inverse() {
        return this.scale(-1.0F);
    }
```

```
    @CanIgnoreReturnValue //Equates a vector to its zero value
    default S destroy() {
        return this.set(this.zero());
    }
```

```
    default double set(int index, double value) {
        return this.values().set(index, value); // set value of 'index' dimension.
    } 
``` 

```
    @CanIgnoreReturnValue S min(S other); //Math.min()

    @CanIgnoreReturnValue S max(S other); //Math.max()

    @CanIgnoreReturnValue S abs(); //Math.abs()
```

**Misc:**

```
    S zero(); // zero value of this vector

    default double get(int index) {
        return this.values().getDouble(index); // get vector value by index(if index = 0, value = x)
    }
```

`DoubleList values();` - all values of vector (For Vec3d it is `DoubleList.of(x, y, z)`)

You can also save/load the vector to/from nbt, and write/read the vector to/from ByteBuf.

**Calculations:**

```
    double length(); //Length of vector

    double lengthSqr(); //Length² of vector

    double dist(S other); //Distance between two vectors

    double distSqr(S other); //Distance² between two vectors
```
## Interpolations (BETA):


## MtMath:

Advanced mathematical calculations with float/int and...


**VectorUtils:**

Convert vector to mt/vanilla using MtMath functions. For example:
- `Function<Vec3d, Vec3> TO_MOJ_3D = vec -> new Vec3(vec.x(), vec.y(), vec.z());` - To Vanilla 3d`
- `public static final Function<Vec2, Vec2f> FROM_MOJ_2F = vec -> new Vec2f(vec.x, vec.y);` - To Mt 2f

Rounding vectors - ceil, round, floor. For example:
- `public static<V extends FloatVec<V>> V floor(V vec) {return mapValuesVec(vec, Mth::floor);}` - floor
- `public static<V extends DoubleVec<V>> V ceil(V vec) {return mapValuesVec(vec, Math::ceil);}` - ceil




