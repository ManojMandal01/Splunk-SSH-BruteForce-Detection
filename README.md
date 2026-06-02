# Splunk SSH Brute Force Detection

## Overview

This project demonstrates the detection and investigation of SSH brute-force attacks using Splunk Enterprise and Linux authentication logs.

The objective was to identify malicious login attempts, analyze attacker behavior, detect brute-force activity, investigate successful authentication events, and generate actionable security findings aligned with SOC analyst workflows.

---

## Environment

* Splunk Enterprise 10.2.3
* Kali Linux
* Linux Authentication Logs (`secure-2`)
* Search Processing Language (SPL)

---

## Project Objectives

* Monitor SSH authentication activity
* Detect brute-force attacks
* Identify attacker infrastructure
* Analyze targeted accounts
* Investigate successful logins
* Visualize attack patterns
* Produce an incident investigation report

---

## Detection Use Cases

### 1. Top Targeted Accounts

Identified usernames most frequently targeted during SSH authentication attacks.

**Query:**

```spl
index=* sourcetype=secure-2 "Failed password"
| rex "for (?:invalid user )?(?<user>\S+)"
| stats count by user
| sort -count
```

---

### 2. Top Attacker IPs

Identified source IP addresses responsible for the highest number of failed login attempts.

**Query:**

```spl
index=* sourcetype=secure-2 "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```

---

### 3. SSH Brute Force Detection

Detected IP addresses exceeding authentication failure thresholds.

**Query:**

```spl
index=* sourcetype=secure-2 "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 10
| sort -count
```

---

### 4. Authentication Failure Timeline

Visualized failed authentication attempts to identify attack campaigns and patterns.

**Query:**

```spl
index=* sourcetype=secure-2 "Failed password"
| timechart span=1h count
```

---

### 5. Successful Login Investigation

Investigated successful authentication events and session creation activity.

**Query:**

```spl
index=* sourcetype=secure-2 ("Accepted password" OR "session opened")
```

---

### 6. Attacker IP vs Targeted Accounts Correlation

Correlated attacker infrastructure with targeted accounts.

**Query:**

```spl
index=* sourcetype=secure-2 "Failed password"
| rex "for (?:invalid user )?(?<user>\S+)"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count as Failed_Attempts dc(user) as Unique_Targeted_Users by src_ip
| sort -Failed_Attempts
| head 10
```

---

## Dashboard Components

* Top Targeted Accounts
* Top Attacker IPs
* SSH Brute Force Detection
* Authentication Failure Timeline
* Successful Login Investigation
* IP vs Unique Targeted Users

---

## Screenshots

### Top Targeted Accounts

![Top Targeted Accounts](screenshots/top_targeted_accounts.png)

### Top Attacker IPs

![Top Attacker IPs](screenshots/attacker_ips.png)

### Brute Force Detection

![Brute Force Detection](screenshots/brute_force_detection.png)

### Attack Timeline

![Attack Timeline](screenshots/attack_timeline_2.png)

### Successful Login Investigation

![Successful Logins](screenshots/successful_logins.png)

### IP vs Unique Targeted Users

![IP vs Unique Targeted Users](screenshots/ip_vs_targeted_users.png)

---

## Key Findings

* More than 33,000 failed SSH authentication events were analyzed.
* Root account was the most targeted account.
* Multiple attacker IPs generated hundreds of failed authentication attempts.
* Several source IPs targeted over 100 unique user accounts.
* Authentication failures occurred repeatedly across multiple days.
* Successful login events were identified and investigated.
* Attack behavior was consistent with SSH brute-force and password-spraying activity.

---

## MITRE ATT&CK Mapping

| Technique ID | Technique           |
| ------------ | ------------------- |
| T1110        | Brute Force         |
| T1078        | Valid Accounts      |
| T1021.004    | SSH Remote Services |

---

## Skills Demonstrated

* Splunk Enterprise
* SPL Query Development
* Log Analysis
* Threat Hunting
* Incident Investigation
* Detection Engineering
* Linux Authentication Monitoring
* MITRE ATT&CK Mapping
* Security Reporting

---

## Repository Structure

```text
Splunk-SSH-BruteForce-Detection/
│
├── README.md
├── screenshots/
├── spl_queries/
│   └── detections.txt
└── incident_report/
    └── report.md
```

---

## Outcome

- Analyzed 33,000+ Linux authentication events using Splunk SPL.
- Detected and investigated SSH brute-force activity.
- Correlated attacker IPs with targeted user accounts.
- Investigated successful authentication events.
- Mapped findings to MITRE ATT&CK T1110 (Brute Force).
- Produced dashboards and incident reports for SOC-style investigations.
