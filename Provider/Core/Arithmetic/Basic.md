The basic arithmetic provider is your entry point into Solve's world of calculations. This foundational provider deals with basic math equations and operates based on the PEMDAS order of precedence. If you're new to this, start by exploring the supported operations and recognized keywords. You have the flexibility to combine symbols and words for your convenience.

## Supported Primitives
Before we dive into the realm of arithmetic operations, let's explore the fundamental building blocks, or "primitives," that form the foundation of your calculations:

1. **Positive Number:** Represented as a regular number without a sign, e.g., 123.

2. **Negative Number:** Indicated by a minus sign before the number, e.g., -45.

3. **Math Constants:** Includes the well-known constants E (Euler's number) and Pi (π). These constants hold special significance in mathematical calculations.

4. **Hex Numbers:** Utilizes the 0x prefix followed by hexadecimal digits, e.g., 0x2A.

5. **Number:** Encompasses both fractional and whole numbers, providing flexibility for diverse calculations.

## Supported Math Constants

| Description | Value         |
| ----------- | ------------- |
| Pi          | 3.1415926536  |
| E           | 2.7182818285  |


## Supported Operations

Explore the realm of arithmetic through our user-friendly table. The chart not only showcases operation symbols but also highlights the words you can use for each operation. The table follows a logical order, allowing you to understand calculations step by step.

| Operation      | Symbol/Word                                   |
| -------------- | --------------------------------------------- |
| Left Shift     | <<                                            |
| Right Shift    | >>                                            |
| Addition       | +, plus, add, and                             |
| Subtraction    | -, minus, remove, subtract                    |
| Multiplication | \*, times by, times, multiply by, multiply    |
| Division       | /, divide by, divide                          |
| Modulo         | %, modulo, mod                                |
| Exponent       | ^, to the power of, power of, exponent, prime | 

### **Left Shift Operation**

The Left Shift operation, represented by `<<`, allows you to shift the bits of a number to the left by a specified number of positions. This operation is commonly used in binary arithmetic.

```php
// Example
2 << 1
```

In this example, the binary representation of `2` is `10`. Shifting the bits to the left by `1` position results in `100`, which is `4` in decimal notation.

---

### **Right Shift Operation**

The Right Shift operation, represented by `>>`, is similar to the Left Shift but shifts the bits to the right. It's used to divide a number by powers of two.

```php
// Example
16 >> 2
```

In this example, the binary representation of `16` is `10000`. Shifting the bits to the right by `2` positions results in `100`, which is `4` in decimal notation.

---

### **Addition Operation**

The Addition operation, represented by `+`, `plus`, `add`, or `and`, allows you to sum two or more numbers.

```php
// Example
5 + 3
```

In this example, `5 + 3` equals `8`.

---

### **Subtraction Operation**

The Subtraction operation, represented by `-`, `minus`, `remove`, or `subtract`, lets you subtract one number from another.

```php
// Example
10 - 7
```

In this example, `10 - 7` equals `3`.

---

### **Multiplication Operation**

The Multiplication operation, represented by `*`, `times by`, `times`, `multiply by`, or `multiply`, allows you to multiply two or more numbers.

```php
// Example
4 * 6
```

In this example, `4 * 6` equals `24`.

---

### **Division Operation**

The Division operation, represented by `/`, `divide by`, or `divide`, enables you to divide one number by another.

```php
// Example
12 / 3
```

In this example, `12 / 3` equals `4`.

---

### **Modulo Operation**

The Modulo operation, represented by `%`, `modulo`, or `mod`, returns the remainder when one number is divided by another.

```php
// Example
17 % 5
```

In this example, `17 % 5` equals `2` since the remainder of `17` divided by `5` is `2`.

---

### **Exponent Operation**

The Exponent operation, represented by `^`, `to the power of`, `power of`, `exponent`, or `prime`, raises a number to a certain power.

```php
// Example
2 ^ 3
```

In this example, `2 ^ 3` equals `8` as `2` raised to the power of `3` is `8`.
