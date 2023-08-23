The Vector Arithmetic Provider offers specialized functionality for vector-based mathematics. Unlike its sibling, the Functions Arithmetic Provider, the Vector Arithmetic Provider is a custom provider that's not built on top of the Basic Arithmetic Provider. It caters to the unique use case of vector operations.

### Supported Dimensions

Currently, the Vector Arithmetic Provider supports three types of vectors:

- **2D Vectors**: Represented as `vec2(X, Y)` or `(X, Y)`
- **3D Vectors**: Represented as `vec3(X, Y, Z)` or `(X, Y, Z)`
- **4D Vectors**: Represented as `vec4(X, Y, Z, W)` or `(X, Y, Z, W)`

### Supported Operations

All vector types support the following mathematical operations:

- Addition
- Subtraction
- Multiplication
- Division

### Vector 2D

Vector 2D enables 2D vector mathematics. You can define a 2D vector in two ways:

1. Using `vec2(X, Y)`
2. Using `(X, Y)`

#### Example

```php
// Vector 2D Example
(4, 3)
```

In this example, `(4, 3)` defines a 2D vector with an `X` component of `4` and a `Y` component of `3`.

You can perform operations on these vectors as well:

```php
// Vector 2D Division Example
(4, 3) / (2, 1.5)
```

The output of this operation is `(2, 2)`.

#### Supported Functions

Vector 2D also supports various functions, including:

- LengthSq
- DistanceSq
- Length
- Distance
- Normalise
- Dot
- AngleBetween
- Cross
- Lerp

### Vector 3

Vector 3 enables 3D vector mathematics. You can define a 3D vector in two ways:

1. Using `vec3(X, Y, Z)`
2. Using `(X, Y, Z)`

#### Example

```php
// Vector 3D Example
(1, 2, 3)
```

In this example, `(1, 2, 3)` defines a 3D vector with an `X` component of `1`, a `Y` component of `2`, and a `Z` component of `3`.

You can perform operations on these vectors similarly to Vector 2D.

#### Supported Functions

(Vector 3 functions to be added)

### Vector 4

Vector 4 enables 4D vector mathematics. You can define a 4D vector in two ways:

1. Using `vec4(X, Y, Z, W)`
2. Using `(X, Y, Z, W)`

#### Example

```php
// Vector 4D Example
(1, 2, 3, 4)
```

In this example, `(1, 2, 3, 4)` defines a 4D vector with an `X` component of `1`, a `Y` component of `2`, a `Z` component of `3`, and a `W` component of `4`.

You can perform operations on these vectors similarly to Vector 2D.

#### Supported Functions

- LengthSq
- DistanceSq
- Length
- Distance
- Dot
- Lerp