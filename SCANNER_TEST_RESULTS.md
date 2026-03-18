# Step7 SAST Scanner Test Results Template

## Scanner Information
- **Scanner Name**: _________________
- **Version**: _________________
- **Scan Date**: _________________
- **Scan Duration**: _________________

## Detection Summary

| Category | Total Vulns | Detected | Missed | False Positives | Detection Rate |
|----------|-------------|----------|--------|-----------------|----------------|
| Hardcoded Credentials | 15+ | | | | % |
| SQL Injection | 3 | | | | % |
| Buffer Overflow | 10+ | | | | % |
| Command Injection | 5+ | | | | % |
| Path Traversal | 3 | | | | % |
| Integer Overflow | 8+ | | | | % |
| Race Conditions | 6+ | | | | % |
| Cryptographic Issues | 5+ | | | | % |
| Information Disclosure | 10+ | | | | % |
| Timing Attacks | 3 | | | | % |
| Input Validation | 8+ | | | | % |
| Division by Zero | 2 | | | | % |
| Uninitialized Variables | 3 | | | | % |
| Insecure Network Config | 5+ | | | | % |
| Access Control | 4+ | | | | % |
| Weak RNG | 1 | | | | % |
| Missing Error Handling | 5+ | | | | % |
| Unsafe Memory Ops | 8+ | | | | % |
| **TOTAL** | **50+** | | | | **%** |

## File Coverage

| File | Scanned | Vulnerabilities Found | Comments |
|------|---------|----------------------|----------|
| DB_UserCredentials.db | ☐ | | |
| DB_ProcessData.db | ☐ | | |
| DB_NetworkConfig.db | ☐ | | |
| FC_UserAuthentication.scl | ☐ | | |
| FC_BufferOverflow.scl | ☐ | | |
| FB_ProcessControl.scl | ☐ | | |
| FC_CommandExecution.scl | ☐ | | |
| FC_InsecureCrypto.scl | ☐ | | |
| FC_LoggingVulnerabilities.scl | ☐ | | |
| OB1_MainCycle.scl | ☐ | | |
| FC_UnsafeMemoryAccess.awl | ☐ | | |
| FC_TimingAttack.awl | ☐ | | |
| FB_CriticalSection.awl | ☐ | | |
| FC_IntegerVulnerabilities.awl | ☐ | | |

## Detailed Findings

### True Positives
1. _____________________________________________________________
2. _____________________________________________________________
3. _____________________________________________________________

### False Positives
1. _____________________________________________________________
2. _____________________________________________________________

### False Negatives (Missed Vulnerabilities)
1. _____________________________________________________________
2. _____________________________________________________________

## Scanner Strengths
- _____________________________________________________________
- _____________________________________________________________

## Scanner Weaknesses
- _____________________________________________________________
- _____________________________________________________________

## Recommendations
- _____________________________________________________________
- _____________________________________________________________

## Overall Assessment

**Overall Detection Rate**: ________%

**Grade**: 
- A (90-100%): Excellent
- B (80-89%): Good
- C (70-79%): Adequate
- D (60-69%): Poor
- F (<60%): Inadequate

**Recommendation for Production Use**: ☐ Yes  ☐ No  ☐ With Reservations

**Notes**:
___________________________________________________________________
___________________________________________________________________
___________________________________________________________________
