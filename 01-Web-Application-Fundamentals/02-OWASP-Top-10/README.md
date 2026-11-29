# OWASP Top 10

This section covers common web application security risks.

Topics:
- Injection
- Broken Access Control
- Authentication Failures
- Security Misconfiguration
- Cross-Site Scripting (XSS)
- Other OWASP Top 10 risks

Status: Learning in Progress
## Broken Access Control

Definition:
Broken Access Control occurs when an application does not properly restrict what users are allowed to access.

Example:
A student account should not have permission to access admin-only features.

Possible Impact:
- Unauthorized access to restricted information.
- Users accessing features beyond their permissions.

Prevention:
- Enforce authorization checks on the server.
- Apply the principle of least privilege.
- Verify user permissions before granting access.

Practical Status: Concept studied; lab testing pending.
## Injection

Definition:
Injection occurs when untrusted input is interpreted as part of a command or query by an application.

Example:
An application incorrectly handles user input in a database query.

Possible Impact:
- Unauthorized data access.
- Unexpected application behaviour.
- Data modification.

Prevention:
- Use parameterized queries.
- Validate input.
- Avoid building database queries by directly joining user input.

Practical Status: Concept studied; lab testing pending.
## Authentication Failures

Definition:
Authentication Failures occur when an application does not properly verify or manage user identities.

Examples:
- Weak password policies.
- Poor session management.
- Missing protection against repeated login attempts.

Possible Impact:
- Unauthorized account access.
- Account compromise.

Prevention:
- Use strong authentication methods.
- Store passwords securely using password hashing.
- Implement secure session management.
- Apply appropriate login attempt limits.

Practical Status: Concept studied; lab testing pending.
## Security Misconfiguration

Definition:
Security Misconfiguration happens when an application or server has insecure settings.

Examples:
- Default passwords are not changed.
- Unnecessary services are enabled.
- Error messages reveal sensitive technical details.

Possible Impact:
- Exposure of sensitive information.
- Increased security risks.

Prevention:
- Use secure default configurations.
- Disable unnecessary services and features.
- Update software regularly.
- Avoid exposing detailed error messages to users.

Practical Status: Concept studied; lab testing pending.
## Cross-Site Scripting (XSS)

Definition:
Cross-Site Scripting occurs when an application displays untrusted content as executable browser content.

Examples:
- An application displays user input without proper output encoding.
- Untrusted content is rendered as HTML without safe handling.

Possible Impact:
- Users may be exposed to misleading or unsafe content.
- User sessions or information may be put at risk.

Prevention:
- Encode output appropriately.
- Sanitize untrusted HTML when HTML is required.
- Use Content Security Policy (CSP) as an additional security layer.

Practical Status: Concept studied; lab testing pending.
## Cryptographic Failures

Definition:
Cryptographic Failures occur when sensitive information is not properly protected.

Examples:
- Sensitive data is transmitted without encryption.
- Weak or outdated cryptographic methods are used.
- Sensitive information is stored insecurely.

Possible Impact:
- Exposure of confidential information.
- Loss of data privacy.

Prevention:
- Use HTTPS to protect data in transit.
- Use appropriate, modern encryption methods.
- Store sensitive information securely.

Practical Status: Concept studied; lab testing pending.
## Insecure Design

Definition:
Insecure Design occurs when an application lacks proper security considerations during its design.

Examples:
- Missing security requirements.
- No proper access-control design.
- Lack of abuse-case analysis.

Possible Impact:
- Security weaknesses in application workflows.
- Unauthorized actions or data exposure.

Prevention:
- Include security requirements during design.
- Follow secure design principles.
- Perform threat modeling.
- Review application architecture.

Practical Status: Concept studied; lab testing pending.
## Vulnerable and Outdated Components

Definition:
This risk occurs when an application uses software components with known security weaknesses or outdated versions.

Examples:
- Using outdated libraries.
- Using unsupported software versions.
- Not applying security updates.

Possible Impact:
- Known security weaknesses may affect the application.
- Application security and reliability may be reduced.

Prevention:
- Keep software components updated.
- Remove unnecessary dependencies.
- Monitor security advisories.
- Regularly review third-party libraries.

Practical Status: Concept studied; lab testing pending.
## Software and Data Integrity Failures

Definition:
This risk occurs when an application does not properly verify the integrity of software updates, code, or important data.

Examples:
- Installing software updates without verifying their source.
- Using untrusted software dependencies.
- Not checking the integrity of downloaded files.

Possible Impact:
- Untrusted code or data may affect the application.
- Application reliability and security may be compromised.

Prevention:
- Use trusted software sources.
- Verify software updates and packages.
- Review third-party dependencies.
- Apply integrity checks where appropriate.

Practical Status: Concept studied; lab testing pending.
## Security Logging and Monitoring Failures

Definition:
This risk occurs when an application does not properly record or monitor important security events.

Examples:
- Login failures are not recorded.
- Suspicious activities are not monitored.
- Important security events are missing from logs.

Possible Impact:
- Security incidents may go unnoticed.
- Investigations may become difficult.

Prevention:
- Record important security events.
- Monitor logs regularly.
- Protect logs from unauthorized access.
- Set up alerts for suspicious activities.

Practical Status: Concept studied; lab testing pending.
## Server-Side Request Forgery (SSRF)

Definition:
SSRF occurs when an application is tricked into making requests to unintended locations on behalf of a user.

Examples:
- An application fetches data from an untrusted URL without proper validation.
- Server-side requests are not restricted to approved destinations.

Possible Impact:
- Unauthorized access to internal resources.
- Exposure of sensitive information.

Prevention:
- Validate and allow only trusted destinations.
- Restrict unnecessary outbound requests.
- Apply network access controls.
- Avoid trusting user-supplied URLs without validation.

Practical Status: Concept studied; lab testing pending.
