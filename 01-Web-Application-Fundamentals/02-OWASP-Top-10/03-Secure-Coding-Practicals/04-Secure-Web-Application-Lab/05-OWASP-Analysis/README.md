# OWASP Top 10 – Security Analysis

## 1. Broken Access Control
**Description:** Occurs when users can access resources or perform actions beyond their permissions.

**Possible Impact:** Unauthorized access to sensitive information or functions.

**Prevention:**
- Enforce server-side access checks.
- Apply least privilege.
- Verify permissions for every protected request.

## 2. Cryptographic Failures
**Description:** Sensitive information is not properly protected using cryptography.

**Possible Impact:** Exposure of confidential information.

**Prevention:**
- Use HTTPS.
- Apply strong, modern encryption.
- Store passwords using secure password-hashing methods.

## 3. Injection
**Description:** Untrusted input is interpreted as part of a command or query.

**Possible Impact:** Unauthorized data access or application behaviour.

**Prevention:**
- Use parameterized queries.
- Validate input.
- Avoid unsafe command construction.

## 4. Insecure Design
**Description:** Security weaknesses arise from missing or ineffective security controls in the design.

**Possible Impact:** Application features may be abused.

**Prevention:**
- Include security requirements during design.
- Perform threat modelling.
- Apply secure design principles.

## 5. Security Misconfiguration
**Description:** Security settings are missing, incorrect or unnecessarily exposed.

**Possible Impact:** Sensitive information or application functions may become exposed.

**Prevention:**
- Use secure default configurations.
- Disable unnecessary services and features.
- Review configuration regularly.

## 6. Vulnerable and Outdated Components
**Description:** Applications use components with known security weaknesses or unsupported versions.

**Possible Impact:** Attackers may exploit known vulnerabilities.

**Prevention:**
- Update dependencies.
- Remove unused components.
- Monitor security advisories.

## 7. Identification and Authentication Failures
**Description:** Weak authentication or session-management controls allow account security to be compromised.

**Possible Impact:** Unauthorized account access.

**Prevention:**
- Use strong authentication.
- Apply multi-factor authentication where appropriate.
- Protect session cookies.

## 8. Software and Data Integrity Failures
**Description:** Software updates or critical data are not adequately verified for integrity.

**Possible Impact:** Untrusted code or data may affect the application.

**Prevention:**
- Verify software updates.
- Use trusted dependencies.
- Protect build and deployment processes.

## 9. Security Logging and Monitoring Failures
**Description:** Important security events are not properly recorded or monitored.

**Possible Impact:** Security incidents may go undetected.

**Prevention:**
- Record relevant security events.
- Protect log data.
- Monitor suspicious activity.

## 10. Server-Side Request Forgery (SSRF)
**Description:** A server can be tricked into making unintended requests to other resources.

**Possible Impact:** Access to resources that should not be reachable by the application.

**Prevention:**
- Validate destination URLs.
- Restrict outbound network access.
- Use allowlists for trusted destinations.

## Conclusion
Understanding common web application security risks helps developers design, build and maintain safer applications.

Note: This is a conceptual analysis, not a report of vulnerabilities discovered through practical testing.
