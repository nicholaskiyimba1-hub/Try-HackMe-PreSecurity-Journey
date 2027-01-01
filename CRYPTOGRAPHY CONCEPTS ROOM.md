# TryHackMe Pre Security: Cryptography Concepts

## Introduction

This room introduced me to the basic concepts of cryptography and how cryptographic techniques protect information. I had already learned about the CIA Triad, particularly confidentiality and integrity. This room helped me connect those security objectives to techniques used to protect information while it is stored or transmitted.

The topics covered included plaintext and ciphertext, keys and algorithms, symmetric encryption, asymmetric cryptography, the key-distribution problem, digital certificates, Certificate Authorities, and the way HTTPS combines different cryptographic techniques. The room also included a practical Caesar cipher exercise.

## 1. Why Cryptography Is Needed

Cryptography uses mathematical techniques to protect information. Data travelling across a network may be observed or intercepted. If sensitive information such as login credentials or banking details is transmitted without suitable protection, an unauthorised party may be able to read or modify it.

Cryptography supports confidentiality by helping prevent unauthorised parties from reading information. Cryptographic mechanisms such as message authentication codes and digital signatures can also support integrity by helping detect unauthorised changes. Cryptography is therefore broader than simply hiding the contents of a message.

The room used the example of a medical clinic sending patient information over the Internet. Without appropriate protection, the information could potentially be read or modified while travelling between systems.

## 2. Plaintext, Ciphertext, Keys and Algorithms

**Plaintext** is the original information before encryption. It may be ordinary readable text such as `HELLO` or a larger set of data.

**Ciphertext** is the output produced when plaintext is encrypted. It is intended to be unintelligible to someone who does not have the required key and suitable decryption method.

A **cryptographic key** is a value used by a cryptographic algorithm. Depending on the algorithm, a key may be secret or public. An **algorithm** is the defined mathematical procedure used to perform an operation such as encryption, decryption, signing, or verification.

A simplified encryption process is:

```text
Plaintext + Encryption algorithm + Key
                    |
                    v
                Ciphertext
```

Decryption uses the appropriate decryption algorithm and key to recover the plaintext where the cryptographic system is designed to support decryption.

An important principle is that the algorithm does not necessarily have to be secret. Modern cryptographic security should depend on the security of the key and the strength of the cryptographic design, not on hiding the algorithm.

## 3. Caesar Cipher and Symmetric Encryption

The room used the Caesar cipher to demonstrate the relationship between plaintext, ciphertext, an algorithm, and a key. The Caesar cipher shifts letters by a fixed number of positions in the alphabet.

With a shift of three, A becomes D, B becomes E, and C becomes F. Using this key, `HELLO` becomes `KHOOR`. Decryption reverses the shift by moving each letter backwards by the same number of positions.

The algorithm is the rule that shifts the letters, while the key is the number of positions used for the shift. This distinction helped me understand the relationship between an algorithm and its key.

The Caesar cipher is not suitable for protecting real information because its key space is very small and the possible shifts can be tested easily. It is useful as a teaching example because the encryption and decryption process is easy to see.

The Caesar cipher is an example of **symmetric encryption**. Symmetric encryption uses the same secret key, or a directly related shared secret, for encryption and decryption. Both parties therefore need access to the shared secret.

Symmetric encryption is generally efficient and suitable for protecting large amounts of data. Its major challenge is key distribution. If two parties have never communicated before, they need a secure way to establish or exchange the secret key. Sending the key over an unprotected channel could allow an attacker to obtain it.

## 4. The Caesar Cipher Exercise

The room included a practical Caesar cipher activity called the Secret Message Rescue game. The exercise involved decrypting intercepted messages and encrypting new messages using different Caesar cipher keys. This gave me an opportunity to apply the cipher rather than only read about it.

For one exercise, the word `CYBER` was encrypted using a shift of five:

```text
CYBER
  |
  v
HDGJW
```

The result follows the Caesar shift, with letters wrapping around to the beginning of the alphabet when necessary. The room also contained a flag associated with the activity. I have not recorded the actual flag value in these notes, so I am leaving it unspecified rather than inventing it.

## 5. Asymmetric Cryptography

The key-distribution problem is one reason public-key cryptography is important. Asymmetric cryptography uses a mathematically related key pair consisting of a public key and a private key.

A public key can be shared with others. It does not need to be kept secret, but its authenticity must be established when it is used to identify a person or service. The private key must remain secret and should be accessible only to its legitimate owner.

In a public-key encryption example, Alice can use Bob's public key to encrypt information intended for Bob. Bob can then use the corresponding private key to decrypt it. This allows Alice to encrypt a message for Bob without first sharing a symmetric encryption key with him.

The mailbox analogy helped me understand this relationship. The public key is like an opening through which someone can place a message, while the private key is like the key needed to access the protected contents.

Public-key cryptography also supports digital signatures and key-agreement protocols. These are important capabilities, but they are not identical to public-key encryption. In particular, modern secure connections often use public-key cryptography to authenticate parties and establish shared secrets rather than simply encrypting all data with a public key.

## 6. How HTTPS Uses Hybrid Cryptography

One of the most useful concepts from this room was understanding that HTTPS does not use asymmetric encryption to protect every part of the communication. It combines public-key cryptography with symmetric authenticated encryption.

The exact handshake depends on the TLS version and cipher suite. In modern TLS, ephemeral Diffie-Hellman key agreement, commonly ECDHE, is used to establish shared session secrets. The server's certificate and digital signature help the client authenticate the server and verify the handshake. The client and server then derive symmetric traffic keys that are used to protect application data.

A simplified modern TLS model is:

```text
Certificate and signature verification
                 |
                 v
       Authenticated key agreement
                 |
                 v
      Derive symmetric traffic keys
                 |
                 v
   Symmetric authenticated encryption
                 |
                 v
       Protected application data
```

This is a hybrid approach. Public-key cryptography supports authentication and key agreement, while symmetric cryptography is much more efficient for protecting large amounts of application data.

## 7. Digital Certificates and Certificate Authorities

A further question is how a browser knows that a public key actually belongs to the website being visited. Digital certificates and Certificate Authorities help establish this association.

A digital certificate contains information such as the subject identity, the public key, the certificate issuer, and validity information. A Certificate Authority signs the certificate as part of a certificate chain.

When I visit an HTTPS website, my browser validates the certificate chain, checks that the certificate is valid for the requested hostname, and checks relevant validity and trust requirements. A valid certificate helps authenticate the server's identity. It does not by itself guarantee that the website or its content is safe.

This is part of what happens behind the browser's security indicator when a website uses HTTPS.

## 8. Symmetric and Asymmetric Cryptography Compared

Symmetric encryption uses a shared secret key and is generally efficient for bulk data protection. The challenge is securely establishing the shared secret between the parties.

Asymmetric cryptography uses a public and private key pair. The public key can be distributed, while the private key must remain protected. Public-key techniques can support encryption, digital signatures, and key agreement, depending on the algorithm and protocol. These operations are generally more computationally expensive than symmetric encryption.

These approaches are not competitors where one completely replaces the other. Real systems commonly combine them, using public-key cryptography for authentication and key establishment and symmetric cryptography for protecting the actual data.

## 9. Room Questions and Recorded Answers

The room asked which key must remain secret in asymmetric cryptography. The answer is the **private key**.

The room asked whether a message encrypted with Bob's public key can be decrypted by Bob's corresponding private key. The answer is **yes**, assuming a public-key encryption scheme is being used correctly.

The room asked what problem asymmetric cryptography helps address. The answer is the **key-distribution problem**, although modern protocols often solve this through authenticated key agreement rather than by directly encrypting a shared key.

The room asked which encryption type protects bulk data after the initial asymmetric cryptographic operations in HTTPS. The answer is **symmetric authenticated encryption**.

## 10. What I Learned

This room gave me a foundation in how cryptography protects information. I learned the difference between plaintext and ciphertext, the role of keys and algorithms, and why symmetric encryption creates a key-distribution challenge.

The Caesar cipher exercise helped me understand encryption and decryption through a simple shift algorithm. I also learned that asymmetric cryptography uses a public and private key pair, and that certificates and Certificate Authorities help establish trust in the identity associated with a public key.

The most important improvement in my understanding was learning that HTTPS is not simply asymmetric encryption. Modern TLS uses certificates and public-key cryptography for authentication and key agreement, then uses symmetric authenticated encryption to protect application data.

These notes record the concepts I studied in the TryHackMe room and are intended to support my later revision.

**Platform:** TryHackMe

**Path:** Pre Security

**Room:** Cryptography Concepts
