# OWASP Top 10 2025: IAAA Failures

**Room:** [TryHackMe - OWASP Top 10 2025: IAAA Failures](https://tryhackme.com/room/owasptopten2025one)  
**Status:** Completed

## Overview
An introductory web security room covering vulnerabilities tied to failures in the **IAAA** model (Identity, Authentication, Authorisation, and Accountability), mapped to three core OWASP Top 10 (2025) categories: Broken Access Control, Authentication Failures, and Logging & Alerting Failures.

## Learning Objectives
- Understand the four pillars of the IAAA security model (Identity, Authentication, Authorisation, Accountability).
- Identify and exploit Broken Access Control (A01), including Insecure Direct Object References (IDOR) and horizontal vs. vertical privilege escalation.
- Recognize common Authentication Failures (A07), such as registration/login logic flaws and improper username canonicalisation.
- Analyze application logs to investigate attacks and understand the impact of Logging & Alerting Failures (A09).

## Concepts Covered
- IAAA Model (Identity, Authentication, Authorisation, Accountability)
- A01: Broken Access Control & IDOR
- Horizontal vs. Vertical Privilege Escalation
- A07: Authentication Failures (Username Enumeration, Canonicalisation Flaws, Weak Session Handling)
- A09: Logging & Alerting Failures (Audit Trails, Brute-Force Detection)

## Tools Used
- Web Browser / Developer Tools (URL parameter manipulation & log inspection)

## Key Takeaways
- Understood how the **IAAA** model governs web security: **Identity** defines who a user is, **Authentication** proves it, **Authorisation** enforces permissions, and **Accountability** records actions.
- Learned that **Broken Access Control (A01)** occurs when servers trust client-supplied identifiers (such as changing an `accountID` query parameter in an IDOR attack) without verifying server-side authorization.
- Saw how **Authentication Failures (A07)** arise from subtle logic flaws—such as inconsistent case handling during account registration allowing account confusion and unauthorized access to privileged accounts.
- Learned that **Logging & Alerting Failures (A09)** blind defenders during incidents; complete logs recording timestamps, source IPs, usernames, and accessed endpoints are essential for tracing brute-force attacks and post-compromise activity.