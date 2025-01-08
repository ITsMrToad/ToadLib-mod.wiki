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
```java
@CanIgnoreReturnValue S set(S other); // - sets the values.
@CanIgnoreReturnValue S add(S other); // - summarizes the vectors.
@CanIgnoreReturnValue S sub(S other); // - “Trims” the values of the vector.
@CanIgnoreReturnValue S mul(S other); // - multiplies the vector.
@CanIgnoreReturnValue S scale(double scalar); // - multiplies a vector by a scalar
```
```java
@CanIgnoreReturnValue //Invert vector
default S inverse() {
    return this.scale(-1.0F);
}
```

```java
@CanIgnoreReturnValue //Equates a vector to its zero value
default S destroy() {
    return this.set(this.zero());
}
```

```java
default double set(int index, double value) {
    return this.values().set(index, value); // set value of 'index' dimension.
} 
``` 

```java
@CanIgnoreReturnValue S min(S other); //Math.min()

@CanIgnoreReturnValue S max(S other); //Math.max()

@CanIgnoreReturnValue S abs(); //Math.abs()
```

**Misc:**

```java
S zero(); // zero value of this vector

default double get(int index) {
    return this.values().getDouble(index); // get vector value by index(if index = 0, value = x)
}
```

`DoubleList values();` - all values of vector (For Vec3d it is `DoubleList.of(x, y, z)`)

There are also methods to convert vectors from ToadLib to joml or vanilla vectors.

Vec3d:
```java 
public Vector3d joml() {
     return new Vector3d(this.x(), this.y(), this.z());
}

public Vec3 minecraft() {
     return new Vec3(this.x(), this.y(), this.z());
}
```

Vec3i:
```java
public Vector3i joml() {
     return new Vector3i(this.x(), this.y(), this.z());
}

public net.minecraft.core.Vec3i minecraft() {
     return new net.minecraft.core.Vec3i(this.x(), this.y(), this.z());
}

public BlockPos blockPos() {
     return new BlockPos(this.minecraft());
}
```

**Calculations:**

```java
double length(); //Length of vector

double lengthSqr(); //Length² of vector

double dist(S other); //Distance between two vectors

double distSqr(S other); //Distance² between two vectors
```
## Interpolations (BETA):

Interpolations - allow for smoother and/or more natural animations.
> [!NOTE]
> Most of the formulas taken from [easings.net](https://easings.net)

Types of interpolations:
- Constant
- Linear
- Inverted linear
- Quad(In/Out/InOut)
- Cubic(In/Out/InOut)
- Quart(In/Out/InOut)
- Quint(In/Out/InOut)
- Exp(In/Out/InOut)
- Back(In/Out/InOut)
- Elastic(In/Out/InOut)
- Bounce(In/Out/InOut)
- Circle(In/Out/InOut)
- Sine
- Cubic spline
- Hermite
- Catmullrom(From vanilla)

There is also an InterpolationTypeWidget which, depending on the type of interpolation, will show the name and description of that interpolation, as well as take a unique texture.

In the future there will be keyframes with the help of which and will be animated with interpolations.

### Custom interpolations
You can create your own interpolation, and register it to the original registry.

```java
    public static final ValueHolder<Interpolation> Custom = Interpolations.INTERPOLATIONS.register(Interpolation.of("custom_name", ctx -> 1 /*Put formula*/));
```
> [!NOTE]
> Registration will be used for codecs.
> <br/>
> Codec will store id from register into itself, and then load it and get desired interpolation.
> <br/>
> For more information about ToadLib registries see the special sidebar.

## MtMath:

**Advanced mathematical calculations with float/int/byte and more**
<br/>
Exapmles:
- `bfloor(byte value)` - byte 'floor' method.
- `isNaN(BigDecimal value)` - check NaN for BigDecimal
- `hypot(value)` - hypot for int. 

**VectorUtils:**

Vec2f/Vec3f getCenter - Gets the center of a certain vector

Rounding vectors - ceil, round, floor. For example:
```java
public static<V extends FloatVec<V>> V floor(V vec) {
     return mapValuesVec(vec, Mth::floor);
}

public static<V extends DoubleVec<V>> V ceil(V vec) {
      return mapValuesVec(vec, Math::ceil);
}
```

