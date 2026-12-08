# Room 02 – Data Encoding

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Software Basics  
**Room Status:** Completed

## 1. Introduction

### What is Data Encoding?

Data encoding is the process of converting information into a specific format so that computers can store, process, transmit, and interpret it.

### Data Representation vs Data Encoding

| Data Representation                                 | Data Encoding                                                                        |
|-----------------------------------------------------|--------------------------------------------------------------------------------------|
| Explains how data is represented inside a computer. | Explains how information is converted into a format for processing or communication. |
| Examples: Binary, Decimal, Hexadecimal.             | Examples: ASCII, Unicode, UTF-8.                                                     |

### Why Does It Matter in Cybersecurity?

Understanding data encoding helps security professionals interpret data correctly, inspect files and network traffic, and recognize how information is stored or transmitted.

## 2. ASCII

### What is ASCII?

**ASCII (American Standard Code for Information Interchange)** is a character encoding standard that assigns numerical values to letters, numbers, symbols, and control characters.

It allows computers to represent text using numeric values.

### Why Do We Need ASCII?

Computers work with binary data, but humans communicate using letters, numbers, and symbols.

ASCII provides a standard mapping between characters and numerical values, allowing computers to store and interpret text.

### ASCII Control Characters

Control characters are non-printable characters used to control text processing and communication.

Examples:

| Character | Meaning              | Decimal Code | Hexadecimal |
|-----------|----------------------|-------------:|-------------|
| NUL       | Null                 | 0            | 00          |
| TAB       | Horizontal Tab       | 9            | 09          |
| LF        | Line Feed / New Line | 10           | 0A          |
| CR        | Carriage Return      | 13           | 0D          |
| ESC       | Escape               | 27           | 1B          |
| DEL       | Delete               | 127          | 7F          |

### Example: "TryHackMe" in ASCII

When we save the text `TryHackMe` in a file using ASCII, each character is represented by its corresponding numerical value.

**Binary Representation:**

```text
01010100 01110010 01111001 01001000 01100001
01100011 01101011 01001101 01100101 00001010
```

The final byte, `00001010`, represents a Line Feed (LF), which creates a new line.

**Hexadecimal Representation:**

```text
54 72 79 48 61 63 6b 4d 65 0a
```

**Octal Representation:**

```text
124 162 171 110 141 143 153 115 145 012
```

**Decimal Representation:**

```text
84 114 121 72 97 99 107 77 101 10
```

These are different representations of the same encoded text.

Hexadecimal is commonly preferred when displaying raw byte values because it is more compact and easier to read than binary.

### ASCII and European Languages

ASCII was designed primarily for English characters. It cannot represent many accented letters and other characters used in European languages.

To support additional characters, different encoding standards were introduced.

**Examples:**

| Encoding Standard    | Language Support                       |
|----------------------|----------------------------------------|
| ISO-8859-1 (Latin-1) | Western European languages             |
| ISO-8859-2 (Latin-2) | Central and Eastern European languages |

Different encoding standards can create compatibility problems when people use different systems to store or exchange text.

## 3. Unicode

### What is Unicode?

Unicode is a universal character standard designed to represent characters from languages and writing systems around the world.

It provides a common system for assigning a unique code point to each character.

### Why is Unicode Important?

Imagine two people communicating from different countries:

- One system uses an encoding designed for Western European languages.
- Another system uses an encoding designed for a different language.

If both systems interpret the same bytes differently, the text may appear incorrectly.

Unicode helps solve this problem by providing a shared character standard, allowing different languages and symbols to be represented consistently.

### UTF-8, UTF-16, and UTF-32

UTF stands for **Unicode Transformation Format**.

These are different methods of encoding Unicode characters into bytes.

#### A. UTF-8

- Uses a variable number of bytes depending on the character.
- Uses between 1 and 4 bytes per character.
- More common for web content and data exchange.
- Compatible with ASCII for the standard English character range.

#### B. UTF-16

- Uses either 2 or 4 bytes to encode a Unicode character.
- Uses one 16-bit code unit for many characters.
- Uses two 16-bit code units for characters outside the Basic Multilingual Plane.

#### C. UTF-32

- Uses exactly 4 bytes per Unicode code point.
- Simple and consistent in its storage size.
- Can consume more storage space compared to UTF-8 and UTF-16.

### Quick Comparison

| Encoding | Storage Size    |
|----------|-----------------|
| UTF-8    | 1–4 bytes       |
| UTF-16   | 2 or 4 bytes    |
| UTF-32   | Exactly 4 bytes |

## 4. Key Learning Outcomes

After completing this room, I learned:

- What data encoding means.
- The difference between data representation and data encoding.
- How ASCII represents characters using numerical values.
- The purpose of ASCII control characters.
- How text can be represented in binary, hexadecimal, octal, and decimal.
- Why traditional ASCII is insufficient for many languages.
- The purpose of ISO-8859-1 and ISO-8859-2.
- How Unicode provides a universal character standard.
- The differences between UTF-8, UTF-16, and UTF-32.

## 5. Conclusion

This room helped me understand how computers encode and interpret text using different character encoding standards.

Learning ASCII, Unicode, and UTF formats provides a useful foundation for understanding file contents, data transmission, and text interpretation in cybersecurity.

**Status: Room Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
