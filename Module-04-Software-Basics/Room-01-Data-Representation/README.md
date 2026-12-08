# Room 01 – Data Representation

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Software Basics  
**Room Status:** Completed

## 1. Introduction

Computers use binary to represent and process data. Binary is a number system that uses only two digits:

- `0`
- `1`

These two values represent the two possible states used in digital systems.

**Why is Binary Important in Cybersecurity?**

Understanding binary helps us understand how computers store, process, and communicate information. It also builds a foundation for topics such as memory, networking, file formats, and digital data analysis.

## 2. Representing Colors in Different Formats

### What is a Bit?

A **bit (binary digit)** is the smallest unit of data in computing. It can hold either `0` or `1`.

### What is a Byte / Octet?

- 1 Byte = 8 Bits
- 1 Byte can represent 256 different values (0–255).
- An 8-bit group is also called an **octet**.

### What is Hexadecimal?

Hexadecimal is a Base-16 number system that uses 16 symbols:

`0 1 2 3 4 5 6 7 8 9 A B C D E F`

The letters represent decimal values from 10 to 15.

### Hexadecimal to Binary Conversion Table

Each hexadecimal digit represents exactly 4 binary bits.

| Hexadecimal | Decimal | Binary |
|-------------|--------:|--------|
| 0           | 0       | 0000   |
| 1           | 1       | 0001   |
| 2           | 2       | 0010   | 
| 3           | 3       | 0011   |
| 4           | 4       | 0100   |
| 5           | 5       | 0101   |
| 6           | 6       | 0110   |
| 7           | 7       | 0111   |
| 8           | 8       | 1000   |
| 9           | 9       | 1001   |
| A           | 10      | 1010   |
| B           | 11      | 1011   |
| C           | 12      | 1100   |
| D           | 13      | 1101   |
| E           | 14      | 1110   |
| F           | 15      | 1111   |

### How Are Colors Represented?

In common 24-bit RGB color representation, a color is made up of three components:

- Red
- Green
- Blue

Each component uses 8 bits (1 byte), allowing 256 possible intensity values.

Therefore:

- 24 bits = 3 bytes
- Each byte represents one color component.
- Each byte is represented by two hexadecimal digits.
- Every 4 bits are represented by one hexadecimal digit.

**Example:** `#FF0000` represents full red intensity, with no green or blue.

**Practical Experience:**
- Used the hexadecimal conversion website provided by TryHackMe.
- Converted hexadecimal values into binary and decimal representations.

## 3. Number Systems and Conversions

### Understanding Bits and Possible Values

Each bit can have two possible values: `0` or `1`.

| Data Size       | Number of Possible Values |
|-----------------|--------------------------:|
| 1 bit           | 2                         |
| 2 bits          | 4                         |
| 3 bits          | 8                         |
| 4 bits          | 16                        |
| 8 bits (1 Byte) | 256                       |

The formula is:

**Number of possible values = 2ⁿ**

Here, `n` represents the number of bits.

For example:

- 1 bit = 2¹ = 2 values
- 4 bits = 2⁴ = 16 values
- 8 bits = 2⁸ = 256 values

### Understanding Positional Values

The position of a digit determines its value.

For example, in decimal:

- In `213`, the digit 2 represents 200.
- In `23`, the digit 2 represents 20.

Binary and hexadecimal work in the same way, but their positional values are different.

| Number System | Base | Positional Values (Right to Left) |
|---------------|-----:|-----------------------------------|
| Decimal       | 10   | 1, 10, 100, 1000...               |
| Binary        | 2    | 1, 2, 4, 8, 16...                 |
| Octal         | 8    | 1, 8, 64, 512...                  |
| Hexadecimal   | 16   | 1, 16, 256, 4096...               |

### A. Binary to Decimal Conversion

Binary uses Base-2. Each position represents a power of 2.

**Example 1: Convert `1001` into Decimal**

| Binary Digit   | 1  | 0  | 0  | 1  |
|----------------|---:|---:|---:|---:|
| Position Value | 8  | 4  | 2  | 1  |

Calculation:

`1 × 8 + 0 × 4 + 0 × 2 + 1 × 1`

`= 8 + 0 + 0 + 1`

`= 9`

Therefore, **1001 (Binary) = 9 (Decimal)**.

**Example 2: Convert `1010` into Decimal**

`1 × 8 + 0 × 4 + 1 × 2 + 0 × 1`

`= 8 + 2`

`= 10`

Therefore, **1010 (Binary) = 10 (Decimal)**.

**8-Bit Binary Place Values:**

| Bit Position | 7   | 6  | 5  | 4  | 3  | 2  | 1  | 0  |
|--------------|----:|---:|---:|---:|---:|---:|---:|---:|
| Place Value  | 128 | 64 | 32 | 16 | 8  | 4  | 2  | 1  |

**Quick Method:** Add only the place values that have a binary digit of `1`. Ignore the positions containing `0`.

### B. Hexadecimal to Decimal Conversion

Hexadecimal uses Base-16. Its positional values are powers of 16.

**Example 1: Convert `9BDF` into Decimal**

Hexadecimal digit values:

- B = 11
- D = 13
- F = 15

Calculation:

`9 × 16³ + 11 × 16² + 13 × 16¹ + 15 × 16⁰`

`= 9 × 4096 + 11 × 256 + 13 × 16 + 15 × 1`

`= 36864 + 2816 + 208 + 15`

`= 39,903`

Therefore, **9BDF (Hexadecimal) = 39,903 (Decimal)**.

**Example 2: Convert `3C` into Decimal**

`3 × 16¹ + 12 × 16⁰`

`= 48 + 12`

`= 60`

Therefore, **3C (Hexadecimal) = 60 (Decimal)**.

### C. Octal Number System

Octal is a Base-8 number system. It uses eight digits:

`0 1 2 3 4 5 6 7`

Every 3 binary bits can be represented by one octal digit.

### Octal to Binary Conversion Table

| Octal | Binary |
|-------|--------|
| 0     | 000    |
| 1     | 001    |
| 2     | 010    |
| 3     | 011    |
| 4     | 100    |
| 5     | 101    |
| 6     | 110    |
| 7     | 111    |

### Converting Octal to Decimal

Octal uses positional values based on powers of 8.

**Example: Convert `357` into Decimal**

`3 × 8² + 5 × 8¹ + 7 × 8⁰`

`= 3 × 64 + 5 × 8 + 7 × 1`

`= 192 + 40 + 7`

`= 239`

Therefore, **357 (Octal) = 239 (Decimal)**.

**Practical Experience:**
- Used the Base Converter provided by TryHackMe.
- Practised converting between different number systems.
- Answered the room's conversion questions using the converter.

## 4. Number Systems – Quick Summary

| Number System | Base | Digits Used |
|---------------|-----:|-------------|
| Decimal       | 10   | 0–9         |
| Binary        | 2    | 0–1         |
| Octal         | 8    | 0–7         |
| Hexadecimal   | 16   | 0–9 and A–F |

**Important Points to Remember:**

- **Decimal (Base-10):** The number system we use in everyday life.
- **Binary (Base-2):** Uses `0` and `1` to represent data in computers.
- **Hexadecimal (Base-16):** Every 4 binary bits can be represented by one hexadecimal digit.
- **Octal (Base-8):** Every 3 binary bits can be represented by one octal digit. It is less commonly encountered in modern computer systems.

## 5. Key Learning Outcomes

After completing this room, I learned:

- How computers represent data using binary.
- The difference between bits, bytes, and octets.
- How hexadecimal represents binary data.
- How RGB colors are represented using 24 bits.
- How to convert binary numbers into decimal.
- How to convert hexadecimal numbers into decimal.
- How to convert octal numbers into decimal.
- The relationship between binary, decimal, hexadecimal, and octal.

## 6. Tools Used

- TryHackMe Data Representation Converter
- TryHackMe Base Converter

## Conclusion

This room strengthened my understanding of how computers represent and process data through different number systems.

Understanding binary, hexadecimal, decimal, and octal conversions provides a useful foundation for further studies in computer systems, networking, and cybersecurity.

**Status: Room Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
