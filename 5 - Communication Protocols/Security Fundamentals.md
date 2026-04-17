---
title: "Security Fundamentals"
aliases:
  - "IoT Security"
tags:
  - security
  - iot
  - crypto
created: 2026-04-17
---

# Security Fundamentals for IoT

Protecting data and devices in a connected environment.

## The CIA Triad

1. **Confidentiality**: Ensuring only authorized parties can read data (Encryption).
2. **Integrity**: Ensuring data has not been tampered with (Hashing/Signatures).
3. **Availability**: Ensuring systems and data are accessible (DDoS protection).

## Key Concepts

- **TLS (Transport Layer Security)**: Standard for encrypting communication (HTTPS, MQTTS).
- **Mutual TLS (mTLS)**: Both client and server present certificates to each other. Best practice for IoT.
- **Hardware Security Module (HSM) / Secure Element**: Dedicated hardware (e.g., ATECC608) to store private keys and perform crypto operations.
- **Root of Trust (RoT)**: A secure foundation (often in hardware) that ensures firmware is authentic.
- **Secure Boot**: Verifying firmware signature before execution.
- **Over-the-Air (OTA) Updates**: Must be signed and encrypted to prevent malicious firmware injection.

## Common Attacks

- **Man-in-the-Middle (MitM)**: Intercepting communication.
- **Replay Attack**: Capturing and re-sending a valid message.
- **Brute Force**: Attempting all possible keys/passwords.

---
## See Also
- [[HTTP-HTTPS]]
- [[Cloud Integration and Visualization]]
- [[Version Control]]
