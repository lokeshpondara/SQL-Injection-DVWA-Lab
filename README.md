# SQL Injection Exploitation - DVWA Lab

## Overview
This project demonstrates identification and exploitation of a SQL Injection vulnerability in DVWA (Damn Vulnerable Web Application) using Kali Linux and SQLMap.

## Environment
- Kali Linux (VirtualBox)
- DVWA (Security Level: Low)
- MySQL / MariaDB
- SQLMap

## Vulnerability Identified
- GET parameter: `id`
- Injection Type: Time-based Blind + UNION-based SQL Injection

## Exploitation Steps
1. Manual injection testing (`1' OR '1'='1`)
2. SQLMap detection
3. Database enumeration
4. Table enumeration
5. Users table dump
6. Password hash cracking

## Databases Found
- dvwa
- information_schema

## Tables Extracted
- access_log
- guestbook
- security_log
- users

## Impact
- Credential extraction
- Password cracking
- Full database compromise
- Authentication bypass

## Remediation
- Use prepared statements
- Parameterized queries
- Input validation
- Least privilege database access

## Report
Full PDF report available in this repository.
