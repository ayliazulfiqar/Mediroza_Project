# Mediroza General Hospital – Penetration Testing Project

## Project Overview

Mediroza General Hospital is an educational web application penetration testing project developed as part of the Networkwalks cybersecurity training program.

The project focuses on identifying security vulnerabilities in a hospital website, understanding how these vulnerabilities can be chained together, and documenting their potential impact.

The assessment covers website reconnaissance, authentication security, SQL injection, PDF password security, metadata analysis, directory listing, and database backup exposure.

**Project Information**
- Project Name: Mediroza General Hospital Pentest
- Organization: Networkwalks
- Project Type: Web Application Penetration Testing
- Target: `https://medirozahospital.com`
- Assessment Status: Educational security assessment

## Objectives

The main objectives of this project are:

1. Perform reconnaissance to identify publicly accessible website directories.
2. Identify weaknesses in the website authentication system.
3. Understand and assess SQL injection vulnerabilities.
4. Evaluate the password security of encrypted PDF documents.
5. Analyze document metadata to identify information disclosure.
6. Investigate directory listing and exposed database backups.
7. Document security findings and recommend appropriate remediation.

## Project Milestones

### Milestone 1: Initial Access

This milestone focuses on website reconnaissance and authentication security.

Activities:
- Examine the website's robots.txt file.
  
  ![robots.txt](screenshots/01-robots-txt-recon.png)
  
- Identify publicly discoverable directories.
- Locate the patient login page.

  ![patient-login](screenshots/02-patient-login.png)

- Assess username enumeration.
  
  ![Username enumeration vulnerability](screenshots/03-username-enumeration.png)
  
- Test for SQL injection vulnerabilities in an authorised environment.

  ![SQL injection vulnerability](screenshots/04-sql-injection-error.png)
  
- Evaluate the security of patient report access.

  ![security-access](screenshots/05-authentication-bypass.png)

Key Findings:
- Username enumeration vulnerability.  
- SQL injection vulnerability.
- Insufficient protection of patient reports.

### Milestone 2: PDF Encryption Analysis

This milestone evaluates the password security of three PDF documents.

Activities:
- Extract password-verification hashes from PDF files.
- Assess password strength using authorized password-auditing tools.
- Compare results using different wordlists.
- Examine the security implications of weak document passwords.
- Prepare an unlocked working copy for metadata analysis.

Tools:
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- qpdf

Key Findings:
- Weak passwords protecting PDF documents.
- All three document passwords were recovered in the educational exercise.

### Milestone 3: Deep Reconnaissance

This milestone focuses on document metadata and exposed backup files.

Activities:
- Examine PDF metadata using ExifTool.
- Identify author and comment fields.
- Correlate metadata clues with previously discovered directories.
- Investigate directory listing exposure.
- Identify the publicly exposed SQL database backup.
- Examine the relationship between staff records and metadata clues.

Tools:
- ExifTool
- Text editor
- SQL database backup analysis

Key Findings:
- Sensitive information exposed through PDF metadata.
- Directory listing enabled on an old server directory.
- Database backup accessible from a public directory.
- Confidential staff and shareholder information exposed.

### Milestone 4: Penetration Testing Report

The final milestone consolidates the findings and provides security recommendations.

Activities:
- Document identified vulnerabilities.
- Assign risk levels.
- Evaluate potential business impact.
- Recommend remediation measures.
- Prepare the final penetration testing report.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Web Browser | Website reconnaissance and assessment |
| cURL | HTTP requests and resource inspection |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | PDF password auditing |
| qpdf | PDF decryption and document processing |
| ExifTool | Metadata analysis |
| Text Editor | SQL backup inspection |
| ChatGPT | Organizing SQL records into readable tables |

## Vulnerability Summary

The assessment identified seven major security findings.

| No. | Vulnerability | Risk Level |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Login Bypass | Critical |
| 3 | Inadequate Patient PDF Access Control | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Directory Listing and Backup Exposure | Critical |
| 7 | Confidential Database Information Exposure | Critical |

## Security Recommendations

### 1. Username Enumeration
Use generic authentication error messages so attackers cannot determine whether an account exists.

### 2. SQL Injection
Implement prepared statements and parameterized queries. Never directly concatenate untrusted user input into SQL queries.

### 3. Patient Document Security
Store confidential patient documents outside publicly accessible directories and enforce proper authentication and authorization.

### 4. PDF Password Security
Use strong, unique passwords and appropriate encryption. Avoid common or easily guessed passwords.

### 5. PDF Metadata Protection
Remove unnecessary metadata and internal comments before distributing documents externally.

### 6. Directory Listing
Disable directory indexing on web servers and restrict access to sensitive directories.

### 7. Database Backup Protection
Never store database backups inside publicly accessible web directories. Keep backups in secure storage with restricted access.

## Key Learning Outcomes

Through this project, the following cybersecurity concepts were explored:

- Web application reconnaissance
- Authentication security
- Username enumeration
- SQL injection
- Access control weaknesses
- PDF encryption and password security
- Wordlist-based password auditing
- Digital forensics and metadata analysis
- Directory listing misconfiguration
- Database backup exposure
- Vulnerability assessment and risk classification
- Security reporting and remediation

## Conclusion

The Mediroza General Hospital penetration testing project demonstrates how multiple security vulnerabilities can be interconnected.

An information disclosure issue may reveal internal directories, weak authentication may expose confidential documents, and poor server configuration may result in sensitive database backups becoming publicly accessible.

The assessment highlights the importance of secure authentication, proper access control, secure document handling, and server configuration.

The ultimate goal of penetration testing is not only to identify vulnerabilities but also to help organizations understand their security risks and implement effective remediation.

## Disclaimer

This project is intended strictly for educational purposes and authorized security testing.

All testing activities must be conducted within an explicitly authorized environment and approved scope.

Do not attempt to access, download, modify, or disclose confidential information belonging to systems without written permission from the owner.

The target and activities described in this document are based on the supplied educational project material.
