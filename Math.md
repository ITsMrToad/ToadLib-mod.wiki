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

There are also methods to convert vectors from ToadLib to joml or vanilla vectors.

Vec3d:
``` 
public Vector3d joml() {
     return new Vector3d(this.x(), this.y(), this.z());
}

public Vec3 minecraft() {
     return new Vec3(this.x(), this.y(), this.z());
}
```

Vec3i:
```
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

```
    double length(); //Length of vector

    double lengthSqr(); //Length² of vector

    double dist(S other); //Distance between two vectors

    double distSqr(S other); //Distance² between two vectors
```
## Interpolations (BETA):
Interpolations - allow for smoother and/or more natural animations.
All formulas for the interpolations were taken from [easings.net](https://easings.net)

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
- Catmullrom(From vanilla)

There is also an InterpolationTypeWidget which, depending on the type of interpolation, will show the name and description of that interpolation, as well as take a unique texture.

Texture examples (20x20):
![catmullrom](https://github.com/user-attachments/assets/26d3959b-0290-42f7-af3e-b35b0d4430fd)
![back_in](https://github.com/user-attachments/assets/2579baae-7ae7-47c2-a79d-4160c7bc6ca2)
![back_inout](https://github.com/user-attachments/assets/6c8699ef-cfd7-4526-b8f9-8d77a105792b)
![back_out](https://github.com/user-attachments/assets/b9d602ef-cc23-4339-96a9-2282cc304f4c)
![bounce_in](https://github.com/user-attachments/assets/4f8a8765-3f11-41f9-be0d-a1cc5641ffba)
![bounce_inout](https://github.com/user-attachments/assets/7a1d2e01-67b8-4108-8b2b-64475f408f7d)
![bounce_out](https://github.com/user-attachments/assets/6aee626b-e042-493c-813b-4b84a2fd5785)
<br/>
_I don't know how to increase the size without turning the image into a soapy mess, but in the game they are the right size and look kinda normal .-._

In the future there will be keyframes with the help of which and will be animated with interpolations.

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
```
public static<V extends FloatVec<V>> V floor(V vec) {
     return mapValuesVec(vec, Mth::floor);
}
public static<V extends DoubleVec<V>> V ceil(V vec) {
      return mapValuesVec(vec, Math::ceil);
}
```

