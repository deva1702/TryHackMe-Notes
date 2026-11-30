# Cryptography Concepts

**Room:** [TryHackMe - Cryptography Concepts](https://tryhackme.com/room/cryptographyconcepts)  
**Status:** Completed

## Overview
An introductory room covering core cryptographic terms, symmetric and asymmetric encryption, the Caesar cipher, the key distribution problem, and how HTTPS combines encryption methods to protect data in transit.

## Learning Objectives
- Explain what cryptography is and why it matters for protecting confidentiality and integrity.
- Describe the difference between plaintext and ciphertext with concrete examples.
- Explain what keys and algorithms are, and why keeping keys secret is critical.
- Explain the difference between symmetric and asymmetric encryption using everyday analogies (lockboxes vs. mailboxes).
- Describe how symmetric and asymmetric encryption work together to secure web browsing.

## Concepts Covered
- Plaintext vs. Ciphertext
- Cryptographic Algorithms & Secret Keys (Kerckhoffs's Principle in practice)
- Symmetric Encryption & The Lockbox Analogy
- Caesar Cipher (Fixed Letter Shifts & Brute-Force Weakness)
- The Key Distribution Problem
- Asymmetric Encryption (Public & Private Keys) & The Mailbox Analogy
- Hybrid Encryption in HTTPS & Digital Certificates

## Tools Used
- Web Browser (Certificate Inspector)

## Key Takeaways
- Learned that security relies on keeping the **key** secret rather than hiding the **algorithm**, and that plaintext becomes scrambled ciphertext only when paired with a key.
- Understood that **symmetric encryption** uses one shared key for both encryption and decryption—making it fast and efficient for bulk data, but vulnerable to the **key distribution problem** if parties lack a safe way to exchange the key first.
- Practiced encoding and decoding shift ciphers in the **Secret Message Rescue** lab while seeing why a 25-shift Caesar cipher is trivial to break and unsuitable for real security.
- Learned how **asymmetric encryption** uses public/private key pairs to solve key distribution, and how **HTTPS** pairs asymmetric key exchange with fast symmetric encryption and CA-signed certificates.