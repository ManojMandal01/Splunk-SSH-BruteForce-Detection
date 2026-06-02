# Incident Report

## Incident Type
SSH Brute Force Attack

## Severity
Medium-High

## Summary
A large number of failed SSH authentication attempts were observed against multiple user accounts. Analysis identified several external IP addresses conducting password-spraying and brute-force activity.

## Findings

### Top Targeted Accounts
- root (1493 attempts)
- administrator (1020 attempts)
- admin (938 attempts)
- operator (923 attempts)

### Top Attacker IPs
- 87.194.216.51 (948 failed attempts)
- 211.166.11.101 (743 failed attempts)
- 128.241.220.82 (622 failed attempts)

### Attack Pattern
- Multiple attacker IPs targeted over 100 unique accounts.
- Authentication failures occurred repeatedly across multiple days.
- Activity is consistent with SSH brute-force and password-spraying attacks.

## MITRE ATT&CK Mapping

| Technique ID | Technique |
|-------------|-----------|
| T1110 | Brute Force |
| T1078 | Valid Accounts |
| T1021.004 | SSH Remote Services |

## Recommendations

1. Enforce SSH key-based authentication.
2. Disable direct root login.
3. Implement account lockout policies.
4. Restrict SSH access using firewall rules.
5. Monitor failed authentication events continuously.
6. Enable multi-factor authentication where possible.

## Conclusion

Investigation confirmed sustained SSH brute-force activity originating from multiple external IP addresses. Continuous monitoring and hardening of authentication controls are recommended to reduce the risk of unauthorized access.