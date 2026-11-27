# Overheard at Breakfast

**Room:** [TryHackMe - Overheard at Breakfast](https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c)  
**Status:** Completed

## Overview
An OSINT challenge from Hacker Holidays centered on carefully reading a captured conversation to spot subtle clues, pivot from a leaked email address to an associated public profile via email hashing, and decode exposed data.

## Learning Objectives
- Analyze text and screenshots closely for subtle identifying clues and offhand details.
- Understand how normalized email addresses can be hashed (such as MD5 or SHA-256) to look up linked public profiles.
- Distinguish between cryptographic hashing and encoding schemes like Base64 during OSINT analysis.

## Concepts Covered
- Open-Source Intelligence (OSINT)
- Social Media & Profile Pivoting
- Email Normalization & Hashing (MD5 / SHA-256)
- Encoding vs. Hashing (Base64)

## Tools Used
- Hashing Utilities (`md5sum` / `sha256sum` or scripting)
- Base64 Decoder / CyberChef
- Web Browser

## Key Takeaways
- Understood that casual messages often leak high-value OSINT pivots—even when someone avoids sharing a social media handle, sharing an email address and service hint can expose linked profiles.
- Learned that hashing an email address is a lookup mechanism rather than secret protection when the input space (email addresses) is predictable and low-entropy.
- Reinforced checking whether a string is a one-way hash or reversible encoding (such as Base64) before attempting analysis or decoding.