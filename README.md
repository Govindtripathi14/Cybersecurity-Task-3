# Task 3: Basic Vulnerability Scanning on My PC

## 1. Objective

To perform a basic vulnerability assessment of my local Windows PC using a free vulnerability scanning tool, identify security weaknesses, understand their severity, and document recommended solutions.

## 2. Tool Used

- **Tool:** Nessus Essentials
- **Developer:** Tenable
- **Operating System:** Windows
- **Scan Type:** Basic Network Scan
- **Target IP Address:** `127.0.0.1` (Localhost)

## 3. Scan Details

| Parameter | Details |
|---|---|
| Tool | Nessus Essentials |
| Scan Name | My PC Vulnerability Scan |
| Scan Type | Basic Network Scan |
| Target | 127.0.0.1 |
| Hosts Scanned | 1 |
| Total Vulnerabilities | 30 |
| Scan Status | Completed |

### Nessus Dashboard

![Nessus Dashboard](screenshots/01-nessus-dashboard.png)

### Completed Scan Summary

![Scan Summary](screenshots/02-scan-summary.png)

## 4. Vulnerability Summary

The scan identified 30 findings on the local machine.

| Severity | Count |
|---|---:|
| Critical | 1 |
| High | 1 |
| Medium | 1 |
| Informational | 27 |
| **Total** | **30** |

## 5. Major Vulnerabilities Identified

### 5.1 Critical – Unsupported Oracle Database Version Detection

**Affected Host:** 127.0.0.1  
**Port:** 1521/TCP  
**Detected Version:** Oracle Database 10.2.0.1.0

**Description:**

Nessus detected an unsupported Oracle Database version running on the local machine. Unsupported versions no longer receive regular security updates and patches, potentially leaving the system exposed to known vulnerabilities.

**Potential Risk:**
- Exposure to known security vulnerabilities.
- Lack of new security patches.
- Increased risk of database compromise.

**Recommended Solution:**
- Upgrade to a currently supported Oracle Database version.
- Check application compatibility before upgrading.
- Apply the latest available security patches.

**Screenshot:**

![Critical Vulnerability](screenshots/03-critical.png)

### 5.2 High – Oracle TNS Listener Remote Poisoning

**Affected Host:** 127.0.0.1  
**Port:** 1521/TCP

**Description:**

The Oracle TNS Listener was detected as allowing service registration requests from remote hosts. This could potentially allow an attacker to redirect database traffic or interfere with database communication.

**Potential Risks:**
- Man-in-the-middle attacks.
- Session hijacking.
- Denial-of-service attacks.

**Recommended Solution:**
- Apply the recommended Oracle security advisory workaround.
- Restrict listener registration to trusted hosts.
- Review Oracle Listener security configuration.

**Screenshot:**

![High Vulnerability](screenshots/04-high.png)

### 5.3 Medium – SSL Certificate Cannot Be Trusted

**Affected Host:** 127.0.0.1  
**Port:** 8834/TCP

**Description:**

Nessus detected that the SSL certificate used by the local Nessus web interface was signed by an unknown Certificate Authority. This makes it difficult to verify the server's identity.

**Potential Risk:**

An untrusted certificate can make secure server identification difficult and may increase the risk of man-in-the-middle attacks in an exposed environment.

**Recommended Solution:**
- Configure a certificate issued by a trusted Certificate Authority where appropriate.
- Ensure the certificate is valid and properly configured.

**Screenshot:**

![Medium Vulnerability](screenshots/05-medium.png)

## 6. Conclusion

The vulnerability assessment was successfully completed using Nessus Essentials. A total of 30 findings were identified on the local machine, including 1 Critical, 1 High, 1 Medium, and 27 Informational findings.

The scan helped identify potential security weaknesses related to outdated database software, Oracle Listener configuration, and SSL certificate trust. This task provided practical experience in vulnerability scanning, severity assessment, and understanding security remediation.

## 7. Interview Questions and Answers

### Q1. What is vulnerability scanning?

Vulnerability scanning is the process of identifying security weaknesses in computers, networks, and applications using automated tools.

### Q2. What is the difference between vulnerability scanning and penetration testing?

Vulnerability scanning identifies potential security weaknesses, whereas penetration testing involves safely testing those weaknesses to determine whether they can be exploited.

### Q3. What are some common vulnerabilities found on PCs?

Common vulnerabilities include outdated software, weak passwords, misconfigured services, open ports, unpatched operating systems, and invalid SSL certificates.

### Q4. How do vulnerability scanners detect vulnerabilities?

They examine systems, services, software versions, configurations, and network ports, then compare the collected information against known vulnerability databases and security checks.

### Q5. What is CVSS?

CVSS stands for Common Vulnerability Scoring System. It is a standard framework used to measure and communicate the severity of security vulnerabilities.

### Q6. How often should vulnerability scanning be performed?

Vulnerability scanning should be performed regularly, such as monthly or quarterly, and after major system changes or security updates.

### Q7. What is a false positive in vulnerability scanning?

A false positive occurs when a vulnerability scanner reports a security issue that does not actually exist on the target system.

### Q8. How should vulnerabilities be prioritized?

Vulnerabilities should be prioritized based on severity, exploitability, potential impact, exposure, and the importance of the affected system. Critical and High vulnerabilities should generally receive immediate attention.

---

**Task:** Cybersecurity Internship – Task 3  
**Tool:** Nessus Essentials  
**Target:** Local Windows PC (`127.0.0.1`)
