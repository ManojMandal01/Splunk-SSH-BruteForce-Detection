# Splunk SSH Brute Force Detection

## Overview

This project demonstrates the detection and investigation of SSH brute-force attacks using Splunk Enterprise and Linux authentication logs.

The objective was to identify malicious login attempts, analyze attacker behavior, detect brute-force activity, and investigate successful authentication events.

## Environment

* Splunk Enterprise 10.2.3
* Kali Linux
* Linux Authentication Logs
* SPL (Search Processing Language)

## Detection Use Cases

### 1. Top Targeted Accounts

Identified usernames most frequently targeted during SSH authentication attacks.

### 2. Top Attacker IPs

Identified source IP addresses responsible for the highest number of failed login attempts.

### 3. Brute Force Detection

Detected IP addresses exceeding authentication failure thresholds.

### 4. Attack Timeline Analysis

Visualized authentication failures over time to identify attack patterns.

### 5. Successful Login Investigation

Investigated accepted authentication events and session creation activity.

### 6. Attacker IP vs Targeted Users Correlation

Mapped attacker IP addresses to the number of unique user accounts targeted.

## MITRE ATT&CK Mapping

| Technique ID | Technique           |
| ------------ | ------------------- |
| T1110        | Brute Force         |
| T1078        | Valid Accounts      |
| T1021.004    | SSH Remote Services |

## Key Findings

* Root account was the most targeted account.
* Multiple attacker IPs generated hundreds of authentication failures.
* Several brute-force campaigns were observed.
* Successful SSH logins were identified and investigated.
* Attack patterns were consistent with password spraying and credential guessing.

## Skills Demonstrated

* Splunk Enterprise
* SPL Query Development
* Log Analysis
* Incident Investigation
* Threat Hunting
* MITRE ATT&CK Mapping
* Linux Authentication Monitoring

## Repository Structure

```text
Splunk-SSH-BruteForce-Detection/
│
├── README.md
├── screenshots/
├── spl_queries/
└── incident_report/
```
