# SQL Injection Vulnerability Assessment Lab

## Overview
This lab demonstrates a hands-on exploration of SQL injection vulnerabilities using the Damn Vulnerable Web Application (DVWA). The assessment reveals how attackers can exploit poor input validation to compromise databases and extract sensitive information.

## Objective
To identify, exploit, and analyze SQL injection vulnerabilities in a controlled environment, demonstrating the potential impact of such security flaws on web applications.

## Tools Used
- **DVWA (Damn Vulnerable Web Application)** - Target application
- **Web Browser** - Manual testing interface
- **Manual SQL Injection Techniques** - Step-by-step exploitation
- **CrackStation.net** - Hash cracking service

## Key Findings

### 🚨 Critical Vulnerabilities Discovered:
1. **SQL Injection Confirmed** - Input field accepts and executes raw SQL commands
2. **Complete Database Enumeration** - Successfully extracted:
   - Database version: MySQL 5.5.58
   - Database name: `dvwa`
   - Tables: `users` and `guestbook`
   - All user credentials (including admin)
3. **Weak Security Controls**:
   - No input sanitization
   - No parameterized queries
   - MD5 password hashing (easily crackable)
   - Default/weak passwords in use

### 📊 Extracted Data:
| Username | Password Hash | Cracked Password |
|----------|--------------|------------------|
| admin | 5f4dcc3b5aa765d61d8327deb882cf99 | password |
| gordonb | e99a18c428cb38d5f260853678922e03 | Not cracked |
| 1337 | 8d3533d75ae2c3966d7e0d4fcc69216b | Not cracked |
| pablo | 0d107d09f5bbe40cade3de5c71e9e9b7 | Not cracked |
| smithy | 5f4dcc3b5aa765d61d8327deb882cf99 | Same as admin |

### 🔍 Attack Methodology:
1. **Initial Testing**: `' OR 1=1 #` payload confirmed vulnerability
2. **Enumeration**: Determined 2 columns using `ORDER BY` technique
3. **Information Gathering**: Extracted database version and name
4. **Structure Discovery**: Enumerated tables and columns via `information_schema`
5. **Data Extraction**: Retrieved all user credentials using UNION queries
6. **Password Cracking**: Successfully cracked admin password hash

## Risk Assessment
- **CVSS Score**: 9.0 (Critical)
- **Impact Level**: Complete database compromise
- **Exploit Difficulty**: Low (requires minimal technical skill)

## Key Takeaways
1. SQL injection remains a critical threat to web applications
2. The `information_schema` database provides attackers with a complete roadmap
3. Weak password hashing (MD5) enables easy credential compromise
4. Proper input validation and parameterized queries are essential defenses

## Recommendations
### Immediate Actions:
1. Implement parameterized queries/prepared statements
2. Upgrade password hashing to bcrypt or Argon2
3. Enforce strong password policies

### Long-term Security:
1. Regular security testing and code reviews
2. Web Application Firewall (WAF) implementation
3. Security awareness training for developers
4. Principle of least privilege for database access

## Lab Setup Notes
- DVWA security level set to "Low" for demonstration
- Environment: Local/test setup only
- All testing conducted in controlled, authorized environment
This assessment was conducted in a controlled lab environment for educational purposes only. Never test for vulnerabilities on systems you don't own or have explicit permission to test.

