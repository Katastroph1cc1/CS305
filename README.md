# CS 305: Software Security Portfolio

## Included Artifacts
- **Artemis Financial Vulnerability Assessment Report** 
- **Artemis Financial Practices for Secure Software Report** 


## Portfolio Reflection

### 1. Client Summary and Software Requirements
My client was **Artemis Financial**, a financial services company in a consulting scenario with **Global Rain**. Because Artemis handles sensitive PII and financial records (account numbers, balances, retirement, investments, and insurance), it needed strong protection for data in transit and at rest while meeting regulations like GLBA, state breach notification laws, GDPR, and U.S. encryption export rules. Project One assessed `rest-service` for design, code, and dependency vulnerabilities, while Project Two secured `ssl-server` using HTTPS/TLS and SHA-256 integrity checks.

### 2. Vulnerability Identification and the Value of Secure Coding
What went well was combining manual review with automated scanning. In Project One, I audited **six security areas**—**Input Validation, APIs, Cryptography, Client/Server, Code Error, and Encapsulation**—and caught issues including hardcoded MySQL `root`/`root` credentials without SSL/TLS, `e.printStackTrace()` stack trace exposure, an unclosed database connection, an unrestricted `/read` endpoint without authentication, `doc.toString()` leaking object internals, reflected XSS risk in `/greeting`, and weak encapsulation in domain classes. OWASP Dependency-Check (`13.0.0`) scanned 38 dependencies (20 unique) and flagged **252 vulnerabilities across 11 dependencies** (`0` suppressed). Coding securely prevents interception, tampering, injection, RCE, and DoS attacks—protecting customer trust, reputation, regulatory compliance, and the bottom line.

### 3. Challenges and Helpful Parts of the Assessment
The hardest part was getting OWASP Dependency-Check working reliably in Eclipse and Maven. Project One's starter `pom.xml` pinned outdated versions (`spring-boot-starter-parent` `2.2.4.RELEASE`, Java `1.8`, and plugin `5.3.0`), and the `13.0.0` scan still hit an NVD update exception. In Project Two, upgrading to `10.0.4` meant fixing a Java 8 update error, resolving OSS Index auth errors, and passing my NVD API key via the command line to avoid hardcoding secrets. Once running, the HTML reports were hugely helpful for turning abstract supply-chain risk into concrete CVE severities and priorities.

### 4. Increasing Layers of Security and Future Assessment Approach
Project One outlined a prioritized mitigation plan: upgrading `spring-boot-starter-parent` and Java `1.8` to `17`/`21` (resolving **248 of 252** static vulnerabilities), replacing or removing `bcprov-jdk15on` `1.46`, adding `spring-boot-starter-security`, externalizing SSL/TLS database credentials, and enforcing `PreparedStatement`, `try-with-resources`, proper logging, input validation, and encapsulation.

In Project Two (`ssl-server`), I layered transport and integrity defenses:
- Generated a **2048-bit RSA self-signed certificate** (`SHA256withRSA`, PKCS12 keystore) with JDK `keytool` and exported `server.cer` to inspect it.
- Configured **HTTPS/TLS on port 8443** in `application.properties` to replace unencrypted HTTP.
- Added a **SHA-256 `/hash` endpoint** in `SslServerApplication.java` to verify data integrity (contrasting one-way hashing with encryption ciphers and modern standards over legacy DES/MD5/SHA-1).

For production, I recommended a trusted CA certificate, expiration tracking, externalized secrets management, TLS 1.2/1.3, dependency upgrades, and peer code reviews. In future projects, I'll pair automated SCA tools with manual reviews and OWASP Top 10 standards to prioritize mitigations by risk.

### 5. Verifying Functionality, Security, and Avoiding Regressions
After fixing a Tomcat keystore startup error in Project Two, I verified functionality with a clean Maven build (`BUILD SUCCESS` in `4.506 s`), Spring Boot/Tomcat startup on port `8443 (https)` in `1.915 s`, and a browser check at `https://localhost:8443/hash` confirming the expected SHA-256 checksum and certificate details (noting the expected untrusted-CA warning for a self-signed cert). To check for new or remaining dependency vulnerabilities, I ran `dependency-check-maven` `10.0.4`, which scanned 49 dependencies (31 unique) and flagged **295 vulnerabilities across 16 legacy dependencies** (`0` suppressed)—reinforcing why upgrading third-party frameworks remains a top follow-up item.

### 6. Tools, Resources, and Practices for Future Work
- **Maven & OWASP Dependency-Check (`10.0.4` / `13.0.0`)** with command-line NVD API keys and CVE/CPE triage.
- **JDK `keytool`** (JDK 27) for RSA certificates and PKCS12 keystores.
- **Spring Boot HTTPS/TLS & Java `MessageDigest` (SHA-256)** alongside modern vs. deprecated crypto standards (AES/RSA/ECC/SHA-2/SHA-3 and NIST post-quantum work).
- **Defensive habits** including `PreparedStatement`, `try-with-resources`, logging, input validation, encapsulation, secrets management, and peer reviews.

### 7. What to Showcase to Future Employers
Together, these reports serve as an end-to-end security case study: Project One shows I can translate compliance needs into an architecture audit across six security areas and analyze 252 CVEs into a concrete mitigation plan, while Project Two proves I can implement HTTPS/TLS and SHA-256 verification, troubleshoot build and scanner issues, validate functionality, and document production hardening steps clearly.
