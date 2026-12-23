# Room 02 – Cryptography Concepts

## Room Overview

This room introduces the fundamentals of cryptography and explains how it protects information during digital communication.

It covers plaintext, ciphertext, encryption algorithms, keys, symmetric encryption, asymmetric encryption, and how HTTPS combines encryption methods.

## 1. Introduction to Cryptography

Cryptography is the practice of protecting information by transforming it into a form that unauthorized people cannot easily understand.

### Key Terms

- **Plaintext:** Original, readable information.
- **Ciphertext:** Encrypted information that is not directly readable.
- **Algorithm:** A defined method used to encrypt or decrypt information.
- **Key:** A value used by an algorithm to control encryption or decryption.

### Why Cryptography Matters
- Protects sensitive information.
- Supports secure communication.
- Helps protect data from unauthorized access and modification.

## 2. Symmetric Encryption

Symmetric encryption uses the **same key** for both encryption and decryption.

### How It Works
1. The sender uses a secret key to encrypt plaintext.
2. The plaintext is converted into ciphertext.
3. The receiver uses the same key to decrypt the ciphertext.
4. The original information becomes readable again.

### Practical Experience – Caesar Cipher

I used the room's **Secret Message Rescue** game to practise a Caesar cipher.

- Explored letter shifting using different key values.
- Encoded and decoded messages.
- Observed how changing the key changes the encrypted text.

**Key Learning:** A Caesar cipher demonstrates the basic idea of encryption, but it is too simple to protect real sensitive information.

## 3. Asymmetric Encryption

Asymmetric encryption uses a pair of mathematically related keys:

- **Public Key:** Can be shared with others.
- **Private Key:** Must be kept secret by its owner.

### How It Works
1. The public key is shared with others.
2. Information can be encrypted using the recipient's public key.
3. The corresponding private key is used to decrypt it.

### Practical Experience – HTTPS Certificate Inspection

I opened the HTTPS website provided in the room and inspected its security certificate through the browser.

I explored:
- The identity the certificate was issued to.
- The certificate issuer.
- Certificate validity dates.

**Key Learning:** Digital certificates help browsers verify a website's identity and associate it with its public key.

## 4. How HTTPS Uses Both Encryption Methods

HTTPS combines asymmetric and symmetric cryptography to establish and protect secure communication.

### Basic Working
1. The browser connects to the website and checks its certificate.
2. The connection setup uses asymmetric cryptography to establish or protect key agreement.
3. Both sides establish shared session keys.
4. Symmetric encryption protects the actual communication efficiently.

**Key Learning:** Asymmetric cryptography helps establish trust and secure key agreement, while symmetric encryption efficiently protects data during communication.

## 5. Key Learning Outcomes

After completing this room, I learned:

- The difference between plaintext and ciphertext.
- The role of encryption algorithms and keys.
- How symmetric encryption works.
- How asymmetric encryption uses public and private keys.
- How to perform a basic Caesar cipher exercise.
- How to inspect important HTTPS certificate details.
- Why HTTPS combines symmetric and asymmetric cryptography.

## 6. Conclusion

Cryptography is an important part of modern cybersecurity. It helps protect information and supports secure online communication.

Understanding symmetric encryption, asymmetric encryption, and digital certificates provides a strong foundation for learning how secure connections such as HTTPS work.

---

**Platform:** TryHackMe  
**Path:** Pre Security  
**Module:** 07 – Attacks and Defenses  
**Room:** Cryptography Concepts
