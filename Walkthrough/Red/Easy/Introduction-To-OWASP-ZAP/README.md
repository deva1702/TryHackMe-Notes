# Introduction to OWASP ZAP

**Room:** [TryHackMe - Introduction to OWASP ZAP](https://tryhackme.com/room/learnowaspzap)  
**Status:** Completed

## Overview
An introductory web application security room covering how to set up, configure, and use OWASP ZAP (Zed Attack Proxy) as an intercepting proxy, spider, active/passive scanner, directory brute-forcer, and fuzzer to test web applications.

## Learning Objectives
- Understand what OWASP ZAP is and how it compares to other web security testing tools.
- Configure ZAP as a local proxy and import SSL certificates to inspect HTTPS traffic.
- Map a target application using spidering/crawling and automated passive or active scans.
- Test authenticated sessions and use brute-forcing/fuzzing features against directories and login forms.

## Concepts Covered
- Zed Attack Proxy (ZAP) & Intercepting Proxies
- Dynamic SSL Certificates & Browser Proxy Configuration
- Passive vs. Active Scanning & Site Mapping
- Traditional Spider & Ajax Spider
- Authenticated Scanning & Session Handling
- Directory Brute-Forcing & Login Fuzzing
- ZAP Extensions / Add-ons

## Tools Used
- OWASP ZAP
- Web Browser (e.g., Firefox)

## Key Takeaways
- Understood how OWASP ZAP acts as an open-source web testing proxy to intercept, inspect, and modify HTTP/HTTPS traffic between a browser and target application.
- Learned that importing ZAP's dynamic SSL certificate into the browser is necessary to intercept encrypted traffic smoothly.
- Saw how passive observation and spidering build a site map quietly, while active scanning, forced browsing (directory brute-forcing), and fuzzing probe deeper endpoints and input fields.
- Gained practical awareness of passing active session tokens into ZAP to test pages behind authentication rather than only unauthenticated public views.