# Penetration Testing Report

## Student Information

| Field | Details |
|---|---|
| Student Name | Abdurrahmon Idris |
| Course | Cybersecurity |
| Project Title | Penetration Testing Basics |
| Tool Used | Nessus Essentials |
| Operating System | Kali Linux |
| Virtualization Platform | VMware |
| Date | may 24, 2026 |

---

# 1. Executive Summary

This project focused on performing a vulnerability assessment using Nessus Essentials on Kali Linux. The purpose of the assessment was to identify vulnerabilities, security weaknesses, and misconfigurations present on the target system.

A Basic Network Scan was performed against the localhost address (127.0.0.1). The scan successfully identified multiple vulnerabilities, including high-risk findings related to outdated software packages and server configurations.

The assessment demonstrates the importance of vulnerability scanning and regular security monitoring in maintaining a secure computing environment.

---

# 2. Objectives

The objectives of this project were:

- Install and configure Nessus Essentials
- Perform a vulnerability assessment
- Identify system vulnerabilities
- Analyze scan findings
- Recommend security improvements
- Document the assessment process

---

# 3. Scope of Assessment

| Item | Description |
|---|---|
| Target | 127.0.0.1 |
| Environment | Kali Linux Virtual Machine |
| Scan Type | Basic Network Scan |
| Scanner | Nessus Essentials |
| Assessment Type | Vulnerability Assessment |

---

# 4. Methodology

The following methodology was used during the assessment:

1. Installation of Nessus Essentials on Kali Linux
2. Plugin update and scanner initialization
3. Configuration of a Basic Network Scan
4. Scanning localhost (127.0.0.1)
5. Reviewing vulnerabilities and remediation suggestions
6. Documentation of findings and recommendations

---

# 5. Tools Used

## Kali Linux
Kali Linux is a cybersecurity-focused Linux distribution used for penetration testing and security analysis.

## Nessus Essentials
Nessus Essentials is a vulnerability scanner developed by Tenable that identifies vulnerabilities, outdated software, and security weaknesses.

## VMware
VMware was used to run the Kali Linux virtual machine environment.

---

# 6. Scan Configuration

| Setting | Value |
|---|---|
| Scan Name | local host scan |
| Scan Type | Basic Network Scan |
| Target Address | 127.0.0.1 |
| Credentials | None |
| Status | Completed |

---

# 7. Vulnerability Findings

The scan detected a total of 66 vulnerabilities on the target system.

## High Severity Vulnerabilities

### 1. Python Library Brotli <= 1.1.0 DoS

| Item | Details |
|---|---|
| Severity | High |
| CVSS Score | 7.8 |
| Family | Miscellaneous |

### Description
The installed Python Brotli library version is vulnerable to denial-of-service attacks.

### Impact
Attackers may exploit the vulnerability to cause service disruption or resource exhaustion.

### Recommendation
Upgrade Brotli to version 1.2.0 or later.

---

### 2. nginx SSL Upstream Injection Vulnerability

| Item | Details |
|---|---|
| Severity | High |
| CVSS Score | 7.1 |
| Family | Web Servers |

### Description
The installed nginx version contains an SSL upstream injection vulnerability.

### Impact
Attackers may exploit the vulnerability to manipulate SSL upstream communications.

### Recommendation
Upgrade nginx to version 1.28.2 / 1.29.5 or later.

---

# 8. Informational Findings

The scan also detected several informational findings related to:

- SSH configuration issues
- Apache HTTP Server information disclosure
- SSL/TLS configuration issues
- HTTP server details
- ImageMagick vulnerabilities

These findings may not immediately compromise the system but could assist attackers during reconnaissance activities.

---

# 9. Remediation Summary

The following remediation actions were recommended by Nessus:

| Vulnerability | Recommended Action |
|---|---|
| ImageMagick Multiple Vulnerabilities | Upgrade ImageMagick to latest secure version |
| nginx SSL Upstream Injection | Upgrade nginx |
| Python Library Brotli DoS | Upgrade Brotli library |

---

# 10. Risk Analysis

| Severity Level | Description |
|---|---|
| High | Significant security risk requiring immediate attention |
| Medium | Moderate security concern |
| Low | Minor security weakness |
| Informational | Security information and configuration details |

The scan identified multiple high-severity vulnerabilities that should be patched to improve system security.

---

# 11. Recommendations

The following recommendations are provided to improve system security:

- Keep software and libraries updated
- Apply security patches regularly
- Remove unnecessary services
- Perform routine vulnerability assessments
- Harden web server configurations
- Monitor systems for suspicious activity

---

# 12. Conclusion

The penetration testing exercise successfully demonstrated the use of Nessus Essentials for vulnerability assessment on Kali Linux.

The scan identified several vulnerabilities, including high-severity issues related to outdated software components and server configurations. Proper patch management and regular security assessments are necessary to reduce security risks and strengthen the overall system security posture.

The project also demonstrated practical skills in vulnerability scanning, analysis, and cybersecurity reporting.

---

# 13. Screenshots

The following screenshots were included as evidence of the completed assessment:

1. Nessus scan configuration
2. Completed vulnerability scan
3. Vulnerability findings
4. Remediation recommendations
5. Scan summary dashboard

Due to limitations in the Nessus Essentials edition, direct PDF/HTML report export functionality was unavailable. Screenshots of scan findings and vulnerability details were included as evidence of the completed assessment.

---

# 14. References

- Nessus Essentials Documentation
- Kali Linux Documentation
- Tenable Security Documentation
- Cybersecurity Best Practices
