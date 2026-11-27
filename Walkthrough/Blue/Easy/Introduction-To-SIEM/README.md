# Introduction to SIEM

**Room:** [TryHackMe - Introduction to SIEM](https://tryhackme.com/room/introtosiem)  
**Status:** Completed

## Overview
An introductory room covering how Security Information and Event Management (SIEM) systems centralize logs from across a network, normalize data formats, correlate events to detect threats, and support alert triage and incident response.

## Learning Objectives
- Understand what a SIEM is and why centralized log management is essential.
- Differentiate between host-centric and network-centric log sources.
- Learn how logs are ingested, parsed, and normalized into a consistent format.
- Explore SIEM capabilities such as correlation rules, dashboards, and threat hunting.
- Practice investigating triggered alerts and distinguishing false positives from true positives.

## Concepts Covered
- Security Information and Event Management (SIEM)
- Host-Centric vs. Network-Centric Logs
- Log Ingestion, Parsing & Normalization
- Event Correlation & Detection Rules
- SIEM Dashboards & Alert Triage
- True Positives vs. False Positives & Rule Tuning

## Tools Used
- TryHackMe Simulated SIEM Dashboard

## Key Takeaways
- Understood why reviewing raw logs on individual machines is impractical at scale—SIEMs centralize logs so analysts can spot patterns across the environment.
- Learned the difference between **host-centric logs** (e.g., Windows Event Logs, Sysmon, PowerShell execution) and **network-centric logs** (e.g., VPN logins, SSH sessions, web and firewall traffic).
- Gained clarity on **parsing** (breaking logs into structured fields) and **normalization** (standardizing formats across different sources) as prerequisites for effective correlation.
- Practiced triaging alerts by checking rule conditions, identifying false positives that need rule tuning, and responding to true positives through deeper investigation, host isolation, or IP blocking.