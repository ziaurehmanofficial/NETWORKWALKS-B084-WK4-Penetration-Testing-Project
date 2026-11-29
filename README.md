# 🏥 Mediroza General Hospital – Penetration Testing & Vulnerability Assessment

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-Nmap-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-DNSRecon-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-WhatWeb-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Tool-Burp%20Suite-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-WAFW00F-557C94?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-cURL-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Tool-WHOIS-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Penetration%20Testing-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Focus-Vulnerability%20Assessment-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Web%20Application%20Security-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-SQL%20Injection-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
</p>

## 📌 Project Overview

This project was completed as part of the Cybersecurity program at Networkwalks (Batch B084).

The Week 4 project focused on penetration testing and vulnerability assessment of a simulated hospital environment, **Mediroza Hospital**. The practical activities involved reconnaissance, patient portal security review, PDF password security testing, directory listing inspection, and investigation of an exposed database backup.

The project was carried out in an authorized educational training environment using Kali Linux and supporting security tools.

**Important:** Mediroza Hospital and all patient, staff, and shareholder information discussed in this project are simulated training data. This repository does not report a real hospital breach or real patient-data exposure.

## 🎯 Project Objectives

- Perform reconnaissance and information gathering.
- Identify publicly exposed website information.
- Review patient portal security.
- Understand SQL injection and access-control weaknesses.
- Test password protection on supplied PDF documents.
- Inspect `robots.txt` and website directories.
- Investigate publicly exposed database backup files.
- Assess potential security risks.
- Provide practical security recommendations.
- Document findings with screenshots and a final report.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity testing environment |
| WHOIS | Domain registration information |
| WhatWeb | Website technology identification |
| Nslookup | DNS information lookup |
| cURL | HTTP requests and response-header inspection |
| WAFW00F | Web Application Firewall detection |
| DNSRecon | DNS information gathering |
| Nmap | Network and service discovery |
| Firefox | Website and patient portal inspection |
| Burp Suite | Web application traffic inspection |
| Wireshark | Network traffic analysis |
| Python 3 | Supporting scripting and calculations |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | PDF password recovery testing |

*Note: Burp Suite, Wireshark, and Python 3 were included in the project toolset, but the report does not attribute specific findings to these tools.*

## 🔍 Milestone 1: Reconnaissance & Information Gathering

The first milestone focused on collecting information about the simulated Mediroza Hospital environment.

### Activities Performed

- Collected domain registration information using WHOIS.
- Identified website technologies using WhatWeb.
- Performed DNS lookups using Nslookup.
- Enumerated DNS records using DNSRecon.
- Inspected HTTP responses and server headers using cURL.
- Checked for Web Application Firewall protection using WAFW00F.
- Performed network and service discovery using Nmap.
- Inspected the website's `robots.txt` file.
- Identified the paths listed in `robots.txt`:
  - Patient
  - Staff
  - Old

### Key Observation

The reconnaissance phase identified publicly visible website information and paths that required further investigation, particularly the `/old/` directory.

## 🔐 Milestone 2: Patient Portal & PDF Document Security

The second milestone focused on reviewing the simulated patient portal and testing the password protection of supplied PDF documents.

### Patient Portal Security Review

- Inspected the simulated patient portal.
- Reviewed reported SQL injection behavior.
- Observed a reported database-related syntax warning.
- Investigated reported authentication and access-control weaknesses.
- Reviewed the potential risk of unauthorized access to restricted PDF documents.

### PDF Password Security Testing

- Examined three supplied PDF training documents.
- Used the Networkwalks Hash Calculator to extract PDF hashes.
- Used the Networkwalks Password Cracker for password recovery testing.
- Successfully recovered the passwords of the supplied training PDFs.

### Key Observation

The reported portal weaknesses highlighted the importance of secure input handling, server-side authorization, and proper session management. The PDF exercises demonstrated the risks of using weak or predictable document passwords.

## 📂 Milestone 3: Directory Listing & Exposed Database Backup

The third milestone investigated the directories identified during reconnaissance, particularly the `/old/` directory.

### Activities Performed

- Reviewed the paths identified in `robots.txt`.
- Investigated the `/old/` directory.
- Identified directory listing exposure.
- Observed a publicly listed legacy SQL database backup.

### Key Finding

**Exposed Database Backup**

| Detail | Finding |
|---|---|
| Directory | `/old/` |
| File | `mediroza_db_backup_2019.sql` |
| Reported Size | Approximately 7 KB |
| Staff Table | 30 records |
| Shareholders Table | 10 records |

According to the supplied project notes, the simulated backup contained staff information such as names, departments, job titles, salaries, and contact details. It also contained shareholder information, including ownership percentages, shares held, and share classes.

Individual records and sensitive values are intentionally not reproduced in this README.

### Security Impact

If similar exposure occurred in a real environment, it could result in:

- Unauthorized access to confidential information.
- Privacy violations and identity misuse.
- Targeted phishing and social engineering.
- Exposure of employee salary information.
- Disclosure of internal ownership and business information.

## ⚠️ Security Findings & Risk Assessment

The following table summarizes the findings documented in the final project report.

| Security Finding | Risk Level |
|---|---|
| Reconnaissance Information Disclosure | Low |
| SQL Injection & Access-Control Weaknesses | Critical |
| Weak PDF Document Passwords | High |
| Exposed Legacy Database Backup | Critical |
| Missing Modern HTTP Security Headers | Low |
| **Overall Assessment** | **Critical** |

*Risk levels represent the simulated educational assessment. Some findings are reported from supplied project notes and have not been independently verified as production-system vulnerabilities.*

## 🛡️ Security Recommendations

Based on the findings, the following security improvements were recommended:

1. **Prevent SQL Injection**
   - Use parameterized queries and prepared statements.
   - Validate user input on the server.
   - Avoid exposing detailed database error messages.

2. **Improve Authentication & Access Control**
   - Implement server-side authorization checks.
   - Apply role-based access control.
   - Use secure session management.

3. **Secure Database Backups**
   - Store backups outside publicly accessible web directories.
   - Encrypt database backups.
   - Restrict access to authorized administrators.

4. **Disable Directory Listing**
   - Disable directory indexing on the web server.
   - Review publicly accessible directories.
   - Remove exposed backup files and old documents.

5. **Strengthen PDF Security**
   - Use long, random, and unique passwords.
   - Avoid predictable passwords.
   - Deliver passwords through a separate secure channel.

6. **Improve HTTP Security Headers**
   - Configure HSTS.
   - Implement Content-Security-Policy (CSP).
   - Review X-Frame-Options.
   - Configure X-Content-Type-Options.

7. **Improve Email Domain Security**
   - Configure SPF, DKIM, and DMARC.
   - Monitor suspicious email activity.

8. **Monitoring & Retesting**
   - Monitor unusual login attempts.
   - Enable security logging.
   - Review web-server access logs.
   - Perform authorized security retesting after remediation.

## 💡 Key Learnings

- Gained practical experience in website reconnaissance.
- Improved understanding of web application security.
- Learned about SQL injection and access-control weaknesses.
- Practiced PDF hash extraction and password recovery.
- Understood the security risks of weak document passwords.
- Investigated directory listing and exposed database backups.
- Learned how sensitive staff and shareholder information can be exposed.
- Developed skills in security risk assessment and remediation reporting.
- Understood the importance of protecting sensitive healthcare information.

## ⚖️ Ethical Considerations

This project was conducted as a simulated educational cybersecurity exercise as part of the Networkwalks training program.

All hospital information, patient records, staff records, and shareholder records referenced in this project are simulated training data. No real hospital breach or real patient-data exposure is being reported.

Security testing should only be performed on systems for which proper authorization has been granted.

## 👨‍💻 Author

**Zia Ur Rehman**

Computer Science Graduate | Cybersecurity Learner

- **Program:** Cybersecurity Program at Networkwalks
- **Batch:** B084
- **Project:** Mediroza General Hospital – Penetration Testing & Vulnerability Assessment


[LinkedIn Profile](https://www.linkedin.com/in/ziaurrehmanr05/)

---

