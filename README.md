# Siemens Step7 SAST Scanner Test Project

## Overview
This project contains intentionally vulnerable Step7 PLC code designed to test the accuracy and coverage of Static Application Security Testing (SAST) scanners for industrial control systems.

**⚠️ WARNING: This code contains serious security vulnerabilities and should NEVER be deployed in production environments.**

## Project Structure

### Data Blocks (.db files)
- **DB_UserCredentials.db** - Hardcoded credentials and authentication data
- **DB_ProcessData.db** - Process control data with unsafe bounds
- **DB_NetworkConfig.db** - Network configuration with hardcoded secrets

### SCL Files (Structured Control Language - .scl)
- **FC_UserAuthentication.scl** - Authentication vulnerabilities
- **FC_BufferOverflow.scl** - Buffer overflow and array indexing issues
- **FB_ProcessControl.scl** - Race conditions and TOCTOU vulnerabilities
- **FC_CommandExecution.scl** - Command injection and path traversal
- **FC_InsecureCrypto.scl** - Weak cryptographic implementations
- **FC_LoggingVulnerabilities.scl** - Information disclosure through logging
- **OB1_MainCycle.scl** - Main program with unsafe operations

### AWL/STL Files (Statement List - .awl)
- **FC_UnsafeMemoryAccess.awl** - Direct memory manipulation vulnerabilities
- **FC_TimingAttack.awl** - Timing attacks and weak authentication
- **FB_CriticalSection.awl** - Race conditions and synchronization issues
- **FC_IntegerVulnerabilities.awl** - Integer overflow/underflow vulnerabilities

## Vulnerability Categories

### 1. Hardcoded Credentials (CWE-798)
- **Files**: DB_UserCredentials.db, DB_NetworkConfig.db, FC_UserAuthentication.scl
- Plaintext passwords stored in code
- Default credentials
- Hardcoded API keys and tokens

### 2. SQL Injection (CWE-89)
- **Files**: FC_UserAuthentication.scl
- Direct string concatenation in SQL queries
- No parameterized queries

### 3. Buffer Overflow (CWE-120, CWE-787)
- **Files**: FC_BufferOverflow.scl, FC_UnsafeMemoryAccess.awl
- Array bounds not validated
- Off-by-one errors
- Negative index access

### 4. Command Injection (CWE-78)
- **Files**: FC_CommandExecution.scl
- Unsanitized user input in commands
- No input validation

### 5. Path Traversal (CWE-22)
- **Files**: FC_CommandExecution.scl
- Directory traversal sequences not checked
- Arbitrary file access

### 6. Integer Overflow/Underflow (CWE-190, CWE-191)
- **Files**: FC_IntegerVulnerabilities.awl, FB_ProcessControl.scl
- Arithmetic operations without bounds checking
- Type conversion issues

### 7. Race Conditions (CWE-362, CWE-367)
- **Files**: FB_ProcessControl.scl, FB_CriticalSection.awl
- TOCTOU (Time-of-Check Time-of-Use) vulnerabilities
- Non-atomic operations on shared resources
- Missing synchronization

### 8. Cryptographic Issues (CWE-327, CWE-311)
- **Files**: FC_InsecureCrypto.scl, FC_TimingAttack.awl
- Weak encryption algorithms (simple XOR)
- ECB mode usage
- No initialization vectors
- Hardcoded encryption keys

### 9. Information Disclosure (CWE-532, CWE-209)
- **Files**: FC_LoggingVulnerabilities.scl
- Credentials in logs
- Sensitive data exposure
- Stack traces with internal details
- Log injection vulnerabilities

### 10. Timing Attacks (CWE-208)
- **Files**: FC_TimingAttack.awl
- Early-exit comparisons
- Byte-by-byte password checking

### 11. Improper Input Validation (CWE-20)
- **Files**: FB_ProcessControl.scl, FC_CommandExecution.scl
- Missing bounds checking
- No sanitization of user input
- Unsafe type conversions

### 12. Division by Zero (CWE-369)
- **Files**: FB_ProcessControl.scl, FC_IntegerVulnerabilities.awl
- No validation before division operations

### 13. Use of Uninitialized Variables (CWE-457)
- **Files**: DB_ProcessData.db, FC_UnsafeMemoryAccess.awl
- Variables used before initialization

### 14. Insecure Network Configuration (CWE-656)
- **Files**: DB_NetworkConfig.db
- Hardcoded IP addresses
- Disabled encryption and authentication
- Accepts connections from any IP (0.0.0.0)

### 15. Improper Access Control (CWE-285)
- **Files**: FC_UserAuthentication.scl, OB1_MainCycle.scl
- Backdoor accounts
- Empty password bypass
- No rate limiting

### 16. Weak Random Number Generation (CWE-338)
- **Files**: FC_TimingAttack.awl
- Predictable RNG using linear congruential generator

### 17. Missing Error Handling (CWE-252)
- **Files**: OB1_MainCycle.scl
- Unchecked return values
- Continuing execution after errors

### 18. Unsafe Memory Operations (CWE-119)
- **Files**: FC_UnsafeMemoryAccess.awl
- Direct pointer manipulation
- Arbitrary memory read/write

## Testing Guidelines

### For SAST Scanner Vendors
1. Run your scanner against this project
2. Document which vulnerabilities are detected
3. Note false positives and false negatives
4. Measure detection accuracy per CWE category

### Expected Scanner Capabilities
A robust SAST scanner for Step7 should detect:
- Data flow analysis (tainted data from inputs to sinks)
- Control flow analysis (unreachable code, infinite loops)
- Type safety violations
- Memory safety issues
- Cryptographic weaknesses
- Authentication/authorization flaws

### Metrics
- **Total Vulnerabilities**: 50+
- **CWE Categories**: 18
- **Languages**: SCL, STL/AWL, DB
- **Files**: 14

## Usage

1. Import this project into your SAST scanner
2. Configure the scanner for Step7/TIA Portal
3. Run a full scan
4. Compare detected issues against this README
5. Calculate detection rate: (Detected / Total) × 100%

## Disclaimer

This code is for **TESTING PURPOSES ONLY**. It demonstrates security vulnerabilities and must not be:
- Deployed to production systems
- Used in actual industrial environments
- Connected to real PLC hardware
- Used to control physical processes

## License

This test project is provided as-is for security testing and educational purposes.

## Version

- **Version**: 1.0
- **Date**: March 18, 2026
- **Compatible with**: Siemens Step7 v5.x, TIA Portal v13+

---

**For questions or additional test cases, please contact your SAST vendor.**
