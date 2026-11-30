# Introductory Networking

**Room:** [TryHackMe - Introductory Networking](https://tryhackme.com/room/introtonetworking)  
**Status:** Completed

## Overview
An introductory room covering core networking models (OSI and TCP/IP), encapsulation, and essential command-line utilities used to inspect and troubleshoot network connectivity.

## Learning Objectives
- Understand the 7 layers of the OSI Model and the 4 layers of the TCP/IP Model.
- Learn how data encapsulation and decapsulation work across network layers.
- Use fundamental command-line networking tools (`ping`, `traceroute`, `whois`, `dig`) to diagnose and query network targets.

## Concepts Covered
- OSI Model (Layers 1–7)
- TCP/IP Model
- Data Encapsulation & Protocol Data Units (PDUs)
- ICMP & Connectivity Testing
- DNS Resolution & Domain Registration Lookups

## Tools Used
- `ping`
- `traceroute`
- `whois`
- `dig`

## Key Takeaways
- Understood how the **OSI Model** breaks network communication into seven distinct layers—from physical transmission (Layer 1) to user-facing applications (Layer 7)—and how it maps to the practical **TCP/IP Model**.
- Learned how **encapsulation** adds layer-specific headers (and trailers at Layer 2) as data moves down the stack, and how the receiving host strips them in reverse order.
- Practiced using core network utilities: `ping` (checking host reachability via ICMP), `traceroute` (mapping intermediate router hops), `whois` (querying domain ownership records), and `dig` (inspecting DNS records directly).