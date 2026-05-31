# CodeAlpha Secure Coding Review

## Overview

This project was developed as part of the CodeAlpha Cyber Security Internship. The objective is to perform a security review of a simple Python application, identify vulnerabilities, assess potential risks, and provide recommendations for secure coding practices.

## Project Objectives

* Review source code for security weaknesses
* Identify common coding vulnerabilities
* Understand secure authentication practices
* Document security findings
* Recommend remediation techniques

## Files Included

CodeAlpha_SecureCodingReview

├── vulnerable_app.py

├── security_review.txt

├── README.md

└── requirements.txt

## Vulnerabilities Identified

### 1. Hardcoded Credentials

The application stores login credentials directly in the source code.

Risk:

* Credentials can be exposed if the source code is accessed.

Recommendation:

* Store credentials securely using hashed passwords and protected storage mechanisms.

### 2. Plain Text Password Verification

Passwords are compared directly as plain text.

Risk:

* Passwords can be exposed or compromised.

Recommendation:

* Use password hashing algorithms such as bcrypt.

### 3. Lack of Input Validation

User input is accepted without validation.

Risk:

* May lead to security issues in larger applications.

Recommendation:

* Validate and sanitize all user inputs.

## Learning Outcomes

* Secure coding principles
* Authentication security
* Vulnerability assessment
* Security documentation
* Risk analysis

## Internship Information

Domain: Cyber Security

Organization: CodeAlpha

Task: Secure Coding Review

## Author

PATTEPU TEJA RAHUL