
# Malware Analysis Report

## 1. Basic File Information
- **File Name(s)**: infected.zip, malware_sample.zip, infected(1).zip, infected (1).zip, Unconfirmed 571578.crdownload, Unconfirmed 476898.crdownload
- **File Type**: ZIP archive (AES Encrypted, at least v5.1 to extract)
- **Compression Method**: AES Encrypted ZIP
- **File Size**: 763.40 KB (781,725 bytes)
- **Uncompressed Size**: 902.00 KB
- **Contained Files**: 1 (EXE)
- **MD5**: 548ca0ad45bfe4628a64ae4c77aaa67b
- **SHA-1**: 7a39d22de41cdd04b2cd8bc08444af731e96ec56
- **SHA-256**: f630d61a35d98b69b7d9e22200030dcf4752932860872142dfac8acda031bdc7
- **Vhash**: 676529943961de1158d5e2ee5a67b08f
- **SSDEEP**: 12288:D5kUAcNYU4gH9aGoQzi6DYEQpzlhTmdzggICyzFebMtMYC+BoMOWWIGDMJV6cMw+:DKUr4gdj5z3UEQpJ8dzUCy36+BaWWxDv
- **TLSH**: T172F43396532066338012CBD9642ABC3A73E477A573700EB95E9F60974BD2C17D39ABF0

## 2. Detection Summary
- **Overall Detection Rate**: 56/72 engines detected malicious content (EXE payload).
- **Password Protected**: Yes (prevents static inspection without password)
- **Vendors Marking as Malicious**: Majority of 56 vendors.
- **Notable Vendors Reporting as Clean**: Microsoft, Kaspersky, Avast, AVG, BitDefender, Symantec (No detection on encrypted archive).

## 3. Timeline
- **Earliest Contents Modification**: 2025-08-01 02:28:56
- **Latest Contents Modification**: 2025-08-01 02:28:56
- **First Submission to VT**: 2025-08-12 10:15:02 UTC
- **Last Analysis Date**: 2025-08-14 09:44:51 UTC

## 4. Bundled / Contained Files
| Hash (SHA-256) | Detection | File Type | Name |
| --- | --- | --- | --- |
| ae2a513b61febc225d5e374ab22dba754a3d38e49b7bbd442fe3f9bab16b8fb1 | 56/72 | Win32 EXE | Primary payload inside ZIP |

## 5. Dropped Files
| Hash (SHA-256) | Detection | File Type / Notes |
| --- | --- | --- |
| ae2a513b61febc225d5e374ab22dba754a3d38e49b7bbd442fe3f9bab16b8fb1 | 56/72 | Win32 EXE |
| 2688f9123aaeff31be4e73a7557c395146ce76ffecbdcabb9cbb6ba7c61d8e55 | 0/62 | Unknown file |
| afa4699480d8c923c3bc93ebdc7712f1e8d982ab4628f80e39e75de1de6df90f | N/A | Likely temporary file |
| ea7565cdac4ea0fe956efe5751ebe3f28e3f68d86a7f7091f7912e5898cf9c05 | N/A | Likely configuration or data |
| __PSScriptPolicyTest_xozjv04u.rlq.psm1 | 0/62 | PowerShell module file |

## 6. Network Indicators
### Contacted Domains
| Domain | Detection Count | First Seen | Registrar |
| --- | --- | --- | --- |
| api.telegram.org | 3/94 | 2003-12-15 | GoDaddy.com, LLC |
| checkip.dyndns.org | 0/94 | 1998-11-22 | MarkMonitor Inc. |
| mail.gaziotomasyon.com.tr | 0/94 | - | - |
| reallyfreegeoip.org | 1/94 | 2018-10-20 | Cloudflare, Inc. |

## 7. Risk Assessment
- **Risk Level**: **High**
- **Reason**: Contains AES-encrypted EXE with 56/72 detection rate. Contact with external domains (including Telegram API) suggests potential C2 communication.
- **Observed Capabilities**:
  - Encrypted payload delivery
  - Possible data exfiltration
  - Remote command execution via network channels
  - PowerShell-based persistence or execution

## 8. Recommendations
- Do **NOT** extract or execute the file without a secure sandbox environment.
- Block all associated domains and monitor for related traffic.
- Search for IOCs in your environment (hashes, domains, dropped files).
- Implement stricter email and download filters to block AES-encrypted malicious archives.

---
**Prepared by:** Automated Malware Analysis System  
**Date:** 2025-08-14
